## Goal
Now that the [results of executing the forward propagation on CPU](https://github.com/cyberbotics/optima/wiki/Forward-Propagation-on-CPU:-Tests-and-Results) for a simple net are known, the forward propagation is implemented on Maxeler DFEs to compare the execution time.

This page explains the basic elements of the FPGA application. To understand further optimization steps and the final architecture, head to [Forward Propagation on DFE: Results and Optimization](https://github.com/cyberbotics/optima/wiki/Forward-Propagation-on-DFE:-Results-and-Optimization).

## Kernels
As seen in the [Basics of DFE Applications](https://github.com/cyberbotics/optima/wiki/Basics-of-DFE-Applications#programming-a-dfe-application) chapter, a Maxeler FPGA application is made of kernel blocks. In the case of deep learning inference, one block can represent one layer of the network. 

### Operations to perform
Each kernel should apply the following operations: take inputs of dimension equal to the layer input size, perform a dot product between each input and all weights of the layer, sum the bias values and apply the activation function. Outputs are the synaptic weights and the activations with a dimension equal to the output size of the layer.

<div align=center>
 <img src="https://github.com/cyberbotics/optima/blob/main/docs/images/SchemaKernelBasic.png" alt="Kernel operations" width="400"/><br>
Basic schema of operations that need to be performed in the kernel of a specific layer.

</div>
<br>

Here IN dimension is equal to the input size of 1 image at a particular layer and OUT the output size of this image after the layer. In practice a batch of multiple images can be streamed to the DFE. The weights and biases still keep their original INxOUT dimension, because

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

DFEVar> input = io.input(IN_NAME, dfeFloat(8,24), outCounter.eq(0));
```
By releasing the input only when outCounter is equal to zero, every input values are released during the first inputDim ticks. Each input value can therefore be multiplied by a weight at each clock cycle and summed up with the previous multiplication. This sum value must be carried along inputDim ticks before being reset to zero (when inCounter is set back to zero). 

```
DFEVar mul = input * weight;
	    	
DFEVar carriedSum = fixedPtType.newInstance(this);
DFEVar sum = (inCounter.eq(0)) ? constant.var(0).cast(fixedPtType) : carriedSum;
newSum = sum + mul;	
carriedSum.connect(stream.offset(newSum, -loopLatency));
```

The code above shows how to reuse a sum which is carried along multiple ticks. We can observe that it is reset when inCounter is equal to zero, which means the dot product for the next output should be computed. We can also see the stream.offset() function allowing to get the value of a variable from a certain number of ticks before the current one. 
The particularity here is the loopLatency variable. The naive implementation would be to use `carriedSum.connect(stream.offset(newSum, -1));` because we want the value of the previous tick. In fact the multiplication of two floating point values is not taking only one tick but 12. But this value may vary between implementation. Hopefully MaxCompiler provides a tool called AutoLoop Offset, allowing to automatically calculate the lowest valid offset fora cycle in the graph. It is declared the following way:
```
OffsetExpr loopLatency = stream.makeOffsetAutoLoop("loop_offset_name");
DFEVar loopLatencyVal = loopLatency.getDFEVar(getKernel(), dfeUInt(32));
```
In addition a latency counter must be added to the chain counter:
```
DFEVar latCounter = chain.addCounter(loopLatencyVal, 1);
```


The name of the kernel is FLinearLayerKernel.maxj and can be found [here](). ADD LINK !!!

## Manager

## CPU