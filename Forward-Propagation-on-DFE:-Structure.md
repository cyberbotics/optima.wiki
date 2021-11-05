## Goal
Now that the [results of executing the forward propagation on CPU](https://github.com/cyberbotics/optima/wiki/Forward-Propagation-on-CPU:-Tests-and-Results) for a simple net are known, the forward propagation is implemented on Maxeler DFEs to compare the execution time.

This page explains the basic elements of the FPGA application. To understand further optimization steps and the final architecture, head to [Forward Propagation on DFE: Results and Optimization](https://github.com/cyberbotics/optima/wiki/Forward-Propagation-on-DFE:-Results-and-Optimization).

## Kernel
As seen in the [Basics of DFE Applications](https://github.com/cyberbotics/optima/wiki/Basics-of-DFE-Applications#programming-a-dfe-application) chapter, a Maxeler FPGA application is made of kernel blocks. In the case of deep learning inference, one block can represent one layer of the network.

The following sections explain how the .maxj file of a kernel is constructed and how it works. It may be complicated to understand some concepts with words and code only. You can always refer to the detailed schema below which shows the complete process of the kernel in an illustrative way: [Kernel structure schema](https://github.com/cyberbotics/optima/wiki/Forward-Propagation-on-DFE:-Structure#kernel-structure-schema).

### Operations to perform
Each kernel should apply the following operations: take inputs of dimension equal to the layer input size, perform a dot product between each input and all weights of the layer, sum the bias values and apply the activation function. Outputs are the synaptic weights and the activations with a dimension equal to the output size of the layer.

<div align=center>
 <img src="https://github.com/cyberbotics/optima/blob/main/docs/images/SchemaKernelBasic.png" alt="Kernel operations" width="400"/><br>
Basic schema of operations that need to be performed in the kernel of a specific layer.

</div>
<br>

Here IN dimension is equal to the input size of 1 image at a particular layer and OUT the output size of this image after the layer. In practice a batch of batch_size images can be streamed to the DFE, making the output and input dimension batch_size times larger. The weights and biases still keep their original INxOUT dimension, because they are the same for all images in the batch.

### Counters and controlled streams
A basic Maxcompiler kernel takes an input stream of a given dimension and lets one value flow after another each clock cycle (called ticks) through the pipeline of operations. The output is generally of the same size as the input, with each input value mapped to an output.

In the case of this forward propagation application, the input is not of the same size as the output. MaxCompiler allows to control at which clock cycles an input or an output must be released using a boolean value. 

Another useful tool for our application is the chain counter. The value of a counter is incremented each clock cycle, allowing to keep track of where we are in the computation. Chain counters allow to create nested loops to count multiple times over a defined maximal number of ticks. Once the counter has reached the maximum, it begins again at zero. Chain counters are defined the following way:
```
CounterChain chain = control.count.makeCounterChain();
DFEVar outter = chain.addCounter(outter-max, incremental-value1);
DFEVar inner = chain.addCounter(inner-max, incremental-value2);
```
For each value of outter, inner is incremented by incremental-value1 until inner-max is reached and then outter is incremented by incremental-value2. When outter reaches outter-max it also starts again at zero.
With the help of these chain counters and controlled inputs/outputs, we can loop over the output and input sizes and choose when to release an input or an output into or out of the pipeline. For more information about these 2 topics, the MaxCompiler documentation provides complementary explanations: [Controlled Inputs and Outputs](http://home.etf.rs/~vm/os/vlsi/razno/maxcompiler-tutorial%20(3).pdf#page=143) and [Nested loops](http://home.etf.rs/~vm/os/vlsi/razno/maxcompiler-tutorial%20(3).pdf#page=113).

The following chain counter allows to loop over outputs and inputs and release inputs at the correct moment.
```
CounterChain chain = control.count.makeCounterChain();
DFEVar outCounter = chain.addCounter(outputDim, 1);
DFEVar inCounter = chain.addCounter(inputDim, 1);

DFEVar input = io.input(IN_NAME, dfeFloat(8,24), outCounter.eq(0));
```
outputDim and inputDim are scalar input values which can be passed from the manager. They are declared the following way:
```
DFEVar inputDim = io.scalarInput(INSIZE_NAME, dfeUInt(MathUtils.bitsToAddress(inputSize+1))); 
DFEVar outputDim = io.scalarInput(OUTSIZE_NAME, dfeUInt(MathUtils.bitsToAddress(outputSize+1))); 
```
`MathUtils.bitsToAddress()` is a method which return the number of bits needed to store the value passed as argument (here inputSize and outputSize). These two arguments are java integers passed to the kernel at their initialization in the manager. For more information, head to this section: [Manager: Custom Manager](https://github.com/cyberbotics/optima/wiki/Forward-Propagation-on-DFE:-Structure#custom-manager).

### Dot product computation
The next step consists in computing the dot product between these input values and weights.

By releasing the input only when outCounter is equal to zero, every input values are released during the first inputDim ticks. Each input value can therefore be multiplied by a weight at each clock cycle and summed up with the previous multiplication. This sum value must be carried along inputDim ticks before being reset to zero (when inCounter is set back to zero). 

```
DFEVar mul = input * weight;
	    	
DFEVar carriedSum = dfeFloat(8,24).newInstance(this);
DFEVar sum = (inCounter.eq(0)) ? constant.var(0).cast(dfeFloat(8,24)) : carriedSum;
newSum = sum + mul;	
carriedSum.connect(stream.offset(newSum, -loopLatency));
```

The code above shows how to reuse a sum which is carried along multiple ticks. We can observe that it is reset when inCounter is equal to zero, which means the dot product for the next output should be computed. We can also see the stream.offset() function allowing to get the value of a variable from a certain number of ticks before the current one.<br> 
The particularity here is the loopLatency variable. The naive implementation would be to use `carriedSum.connect(stream.offset(newSum, -1));` because we want the value of the previous tick. In fact the multiplication of two floating point values is not taking only one tick but 12. But this value may vary between implementations. Hopefully MaxCompiler provides a tool called AutoLoop Offset, allowing to automatically calculate the lowest valid offset for a cycle in the graph. It is declared the following way:

```
OffsetExpr loopLatency = stream.makeOffsetAutoLoop("loop_offset_name");
DFEVar loopLatencyVal = loopLatency.getDFEVar(getKernel(), dfeUInt(32));
```
In addition a latency counter must be added to our previous chain counter:
```
CounterChain chain = control.count.makeCounterChain();
DFEVar outCounter = chain.addCounter(outputDim, 1);
DFEVar inCounter = chain.addCounter(inputDim, 1);
DFEVar latCounter = chain.addCounter(loopLatencyVal, 1);
```
Additional information about loops and automatic offsets can be found in the MaxCompiler documentation: [Multi-tick Implementation](https://www3.diism.unisi.it/~giorgi/teaching/esercitazioni/esercitazioni221/maxcompiler-loops.pdf#page=21) and [Autoloop Offsets](https://www3.diism.unisi.it/~giorgi/teaching/esercitazioni/esercitazioni221/maxcompiler-loops.pdf#page=19)

### FMEM for multiple dot products
By analyzing the implementation so far, an important part allowing to compute the dot products of the next outputs is missing. The input values used so far are consumed for the first dot product but they are also needed to compute the dot product with the next weights.

To reuse these values, they must be stored in the memory. DFEs provide a type of memory called FMEM, for Fast Memory, which allows to store variables at a given memory address. The size of memory needed must be specified at allocation. Then we can use a port on the memory to specify that we want to write first and read the memory at the same clock cycle. A boolean also allows to control at which ticks the memory is written.
```
Memory<DFEVar> ibuf = mem.alloc(dfeFloat(8,24), inputDim);
DFEVar port = ibuf.port(inCounter, input, outCounter.eq(0), RamWriteMode.WRITE_FIRST);
```
With the code above, the input is now being written to the RAM each time it is released from the CPU. The port variable contains the input at address inCounter. This way, the values can be reused multiple times for the next dot products.

### Bias and activation function
Once a dot product is calculated, its value can be propagated further to the two last operations: addition with the bias and application of the activation function. The following code shows that the bias must only be released at each new output (inCounter equals zero). The variable s is the synaptic weight and x the activation of the layer.

```
DFEVar biases = io.input(B_NAME, dfeFloat(8,24), inCounter.eq(0) & latCounter.eq(0));
DFEVar s = newSum + biases;
DFEVar x = tanh(s); 
```
The activation function is the hyperbolic tangent. MaxCompiler provides a kernel named KernelMath that allows to perform math operations. Tanh can be approximated using exponentials:

```
public DFEVar tanh(DFEVar input) {
    DFEVar x = input;
    DFEVar Exp2xPlus1 = KernelMath.exp(2*x, dfeFloat(8,24)) + 1.0;
    DFEVar DivResult = 2.0 / Exp2xPlus1;
    DFEVar Result = 1.0 - DivResult.cast(dfeFloat(8,24));
    return Result;
}
```
### Output
The values s and x are defined as output from the kernel. We must be careful to output the values only when all their respective operations have been performed. That is, when inCounter reaches its last value, just before incrementing outCounter.

```
DFEVar outEnable = inCounter.eq(inputDim - 1) & l.eq(loopLatencyVal - 1);	
io.output(S_NAME, s, dfeFloat(8,24), outEnable);
io.output(X_NAME, x, dfeFloat(8,24), outEnable);
```

### Store the weights
The sections above explain the flow for all the streams except one: the weights. The goal is to input a batch of multiple images in the kernel. Once a series of inputs corresponding to one single image have been processed by the operations described above, the next one must be able to follow the same procedure but the weights remain the same.

To do this, even before the first image is released, the weights are all written to RAM first. 

```
Params wCounterParams = control.count.makeParams (MathUtils.bitsToAddress(nbWeight) + 1).withMax(nbWeight).withWrapMode(WrapMode.STOP_AT_MAX);
Counter wCounter = control.count.makeCounter(wCounterParams);
DFEVar readingW = wCounter.getCount() < nbWeight ? constant.var(true) : constant.var(false);

DFEVector<DFEVar> weights = io.input(W_NAME, dfeFloat(8,24), readingW);

Memory<DFEVar> wMem = mem.alloc(dfeFloat(8,24), nbWeights);
wMem.write(wCounter.getCount().cast(dfeUInt(MathUtils.bitsToAddress(nbWeight))), weights, readingW);
```
First, we create a counter that will count during a number of ticks equivalent to the number of weights. A boolean checks if the number of elapsed ticks is smaller than the number of weights. Weights are controlled in input to only be released when this condition is true. Finally, the weights are written in the memory at the address corresponding to the value of the counter.

Some of our previous implementations must be adapted to only begin once the weights have been written to memory using the ~readingW condition:
```
CounterChain chain = control.count.makeCounterChain(~readingW);
DFEVector<DFEVar> input = io.input(IN_NAME, dfeFloat(8,24), ~readingW & h.eq(0) & l.eq(0));
DFEVector<DFEVar> biases = io.input(B_NAME, outVec, ~readingW & w.eq(0) & l.eq(0));
```

Each time a multiplication has to be performed between a weight and an input, the memory containing the weights is read at the corresponding address. The address depends on the input number and which output's dot product is being computed:
```
DFEVar wcount = outCounter * inputDim + inCounter;
DFEVar weight = wMem.read(wcount.cast(dfeUInt(MathUtils.bitsToAddress(nbWeight))));
```

### Kernel structure schema
The following schema summarizes all the details described above. It allows to have a global view of what is going on in the .maxj kernel file.
<div align=center>
 <img src="https://github.com/cyberbotics/optima/blob/main/docs/images/SchemaKernelMAXJ.png" alt="Kernel Schema MAXJ" width="800"/><br>
Structure and computations of the kernel MAXJ file.

</div>
<br>
The name of the kernel is FLinearLayerBasicKernel.maxj and can be found [here](). ADD LINK !!!

## Manager
As seen in the [Basics of DFE Applications](https://github.com/cyberbotics/optima/wiki/Basics-of-DFE-Applications#programming-a-dfe-application) chapter, a manager allows to define kernel blocks and to define input and output streams from and to the CPU. The manager is responsible for defining all the interactions between the resulting .max file of the application and the CPU code. It also allows to set the structure of the application by defining all needed kernels and their properties.

### Custom manager
Because our desired application architecture involves multiple kernels and complex structure of input and output streams, we need to declare a custom manager in the main() function, named ForwardPropBasicMAX5CManager:
```
EngineParameters params = new EngineParameters(args);
ForwardPropBasicMAX5CManager mgr = new ForwardPropBasicMAX5CManager(params);
```
This manager object allows to define the structure and connections between all the kernel blocks.

The first step to perform in the custom manager is to define the kernels for our network. In our case we want two layers, therefore two kernels are declared. Integer values are passed as arguments to the kernels. These java variables allow to set the size of the scalar inputs and the size of the memories on the kernel side. They can be find in the Kernel sections above on this page.  

```
private final String KERNEL_NAME1 = "FHIDDENLAYER_KERNEL";
private final String KERNEL_NAME2 = "FOUTPUTLAYER_KERNEL";

Kernel kernel1 = new FLinearLayerBasicKernel(makeKernelParameters(KERNEL_NAME1), nbWeights1, inputSize1, outputSize1);
Kernel kernel2 = new FLinearLayerBasicKernel(makeKernelParameters(KERNEL_NAME2), nbWeights2, inputSize2, outputSize2);
KernelBlock kernelBlock1 = addKernel(kernel1);
KernelBlock kernelBlock2 = addKernel(kernel2);
```

Then we need to set the input streams for the first kernel. As seen in the description of the kernel, the inputs are the weights, biases and input images. The following piece of code allows to get stream from the CPU and head them to the first kernel:
```
kernelBlock1.getInput(FLinearLayerBasicKernel.IN_NAME) <== addStreamFromCPU("input");
kernelBlock1.getInput(FLinearLayerBasicKernel.W_NAME) <== addStreamFromCPU("weights1");
kernelBlock1.getInput(FLinearLayerBasicKernel.B_NAME) <== addStreamFromCPU("biases1");
```

Then we need to get the synaptic weight s output of the first kernel and connect it to the CPU:
```
addStreamToCPU("s1") <== kernelBlock1.getOutput(FLinearLayerBasicKernel.S_NAME);
```

There is a particularity for the activation x output. It needs to be connected to two different streams: one to the CPU and the other one to the second layer as input. To perform this, Maxcompiler provides the Fanout block. It allows to create two connections from one output.
```
// Create Fanout and get the output of the first layer
Fanout x1Fanout = fanout("x1Fanout"); 
x1Fanout.getInput() <== kernelBlock1.getOutput(FLinearLayerBasicKernel.X_NAME);

// Connect to the CPU and second kernel
addStreamToCPU("x1") <== x1Fanout.addOutput("x11");
kernelBlock2.getInput(FLinearLayerBasicKernel.IN_NAME) <== x1Fanout.addOutput("x12"); 
```

Finally, we connect the two other inputs and the outputs of the second kernel to the CPU:
```
kernelBlock2.getInput(FLinearLayerBasicKernel.W_NAME) <== addStreamFromCPU("weights2");
kernelBlock2.getInput(FLinearLayerBasicKernel.B_NAME) <== addStreamFromCPU("biases2");
		
addStreamToCPU("s2") <== kernelBlock2.getOutput(FLinearLayerBasicKernel.S_NAME);
addStreamToCPU("x2") <== kernelBlock2.getOutput(FLinearLayerBasicKernel.X_NAME);
```

### Engine interface
The next step is to define the engine interface. This SLiC (Simple Live CPU) interface object defines all interactions with the CPU, the sizes of each kernel, allows to define scalar inputs to pass from the CPU to each kernel and to set the number of ticks for each kernel to run.

The first task is to define the parameters that need to be given from the CPU code. In this case, the batch size (number of images in the input stream) needs to be passed as parameter. This parameter can then be used by the engine interface to set stream sizes and number of ticks (see below).

```
InterfaceParam BS = ei.addParam("BS", CPUTypes.INT64);  // batch size
```
The values of the Autoloop offset (see  must also be known to set the number of ticks. To get them from the kernel


## CPU