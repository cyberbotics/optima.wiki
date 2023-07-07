## Goal
[Convolutional neural network inference on CPU](https://github.com/cyberbotics/optima/wiki/Convolutional-Neural-Network-Inference-On-CPU) shows the optimization and results of the controller code for the self-driving car presented in [Autonomous car simulation](https://github.com/cyberbotics/optima/wiki/Autonomous-Car-Simulation). This page exposes the implementation and detailed architecture of the CNN inference part executed on a Jumax FPGA.

## Structure
### Manager

<img align="right" src="https://github.com/cyberbotics/optima/blob/main/docs/images/cnn_manager_diagram.png" alt="CNN manager structure" width="350">

[MLP Forward Propagation on DFE: Structure - Manager](https://github.com/cyberbotics/optima/wiki/MLP-Forward-Propagation-on-DFE:-Structure#manager) explains how to create a manager containing multiple kernels and how to create the stream links with the CPU. In addition to these components, Large Memory (LMEM) must be used for the CNN application, because parameters of the network must be kept on the DFE between inference computations. In other words, they need to be loaded in the LMEM before starting the car so that they can be used at each step of the simulation directly on the chip. A dedicated engine interface allows the creation of a SLiC function accessible from the CPU code just for writing the LMEM. The size of the data stream and the address where to write the first element must be specified.

```java
private static EngineInterface interfaceWrite(String name) {
  InterfaceParam sizeInBytes = size * FIXEDPT_TYPE.sizeInBytes();
  ei.setLMemLinear("cpu2lmem", start * FIXEDPT_TYPE.sizeInBytes(), sizeInBytes);
  return ei;}
``` 

The figure on the right shows the disposition of the kernels with their respective output stream dimensions. This corresponds to the architecture of the neural network presented in [Autonomous Car Simulation - Neural network architecture](https://github.com/cyberbotics/optima/wiki/Autonomous-Car-Simulation#neural-network-architecture-and-training). The input stream is the image from the front camera of the car. The output stream has two values: the steering and the speed to apply to the car.

One particularity is the Transpose kernel. Convolution kernels (described in the next section) are parallelized on output channels, meaning that their output and the ones from the Max-Pooling kernels are vectors containing data from each output channel. To be correctly processed by the following Convolutional kernel the stream must be transposed to the initial disposition between them.

The complete manager code is located in the [source files of the shared library](/cyberbotics/optima/blob/main/CNN-autonomous-car/libraries/cnn_dfe/src/convnetwork/ConvNetworkMAX5CManager.maxj).

### Convolution kernel
<img align="right" src="https://github.com/cyberbotics/optima/blob/main/docs/images/conv_kernel_diagram.png" alt="Convolution order" width="500">

The convolution kernels are responsible to perform a dot product between filters (also called kernels) and the channels of the input. There are multiple ways and orders in which the computations can be done. The diagram on the right shows the order of operations in the convolution kernel. Multiple different filters must be applied to the same input to produce multiple output channels. Here, we perform the dot products in the numerical order shown on the figure instead of the more "classic" way (1->5->9->2->6->10->...). The weights vector is transposed accordingly on the CPU before loading into the LMEM. 

This choice is motivated by the parallelization possibilities. It is clear that the input stream must be stored in the fast memory (FMEM), as it must be multiplied by several different weights from the LMEM (see the same green input in the diagram). By applying this specific order of convolutions, the same input can be multiplied by different weights at the same clock cycle without having to read the FMEM multiple times. This is very important because a large number of reading ports on a memory duplicates it and would use too many resources on the chip.

<img align="left" src="https://github.com/cyberbotics/optima/blob/main/docs/images/conv_kernel_schema.png" alt="Convolution order" width="500">

The kernel is relatively simple. There are two input streams: the input from the previous layer and the weights from the LMEM. To apply a 2D convolution to a linear stream, the [MaxCompiler documentation](http://home.etf.rs/~vm/os/vlsi/razno/maxcompiler-tutorial%20(3).pdf#page=98) suggests using offsets to navigate in the past and future values of the stream.

```java
DFEVector<DFEVar> inputWindow = windowVec.newInstance(this);
int i = 0;
for ( int x = -1; x <= 1; x++) {
  for ( int y = -1; y <= 1; y++) {
    inputWindow[i++] <== stream.offset(inPort, x * width + y);
  }
}
```

The current channel is stored in the FMEM until all filters have been convolved with it. Once this is the case, the next channel enters the pipeline and is, in turn, saved in memory. The results of the convolutions made on each pixel are stored in the memory with another stream offset to be added for each input channel. Once all operations have been performed for a given pixel, the bias value is also added and the output is activated, letting the value continue to the next layer of the network.

### Max-pooling kernel

<img align="right" src="https://github.com/cyberbotics/optima/blob/main/docs/images/pool_kernel_diagram.png" alt="Pooling kernel diagram" width="200">

The max-pooling kernels all have a filter of size 2×2, which must be applied to all channels of the input. The filter allows the input to be down-sampled, keeping only the maximum value pixel contained in the filter. As with convolutions, an offset is used to recover the future values of the stream and obtain the 2 by 2 window. Using java conditions, the maximum value can be sent to the output. With the help of a chain counter and controlled outputs, the values are only passed to the next layer when the filter is applied to the correct pixel locations. The layer is also responsible to apply the activation function elu.

### Linear layer kernel
A very detailed design of a linear layer kernel is presented in [MLP Forward Propagation on DFE: Structure](https://github.com/cyberbotics/optima/wiki/MLP-Forward-Propagation-on-DFE:-Structure). For this application, the kernel can be significantly simplified. The weights are only applied to a single image, so they don't need to be stored in memory. The latency between 2 dot products is only 1. And finally, only the activation is set as an output stream.

<div align=center>

<img src="https://github.com/cyberbotics/optima/blob/main/docs/images/linear_kernel_diagram.png" alt="linear layer diagram" width="500">

</div>

### Large Memory (LMEM)
As mentioned above, weights must be kept on the FPGA between runs to avoid the loading time offset at each simulation step. The large memory is kept on the chip between pipeline runs. Weights are written sequentially to the LMEM once at the start of the simulation. The following diagram shows the linear mapping of the weights to the LMEM addresses.

<div align=center>

<img src="https://github.com/cyberbotics/optima/blob/main/docs/images/lmem_disposition.png" alt="lmem linear mapping" width="600">

</div>

In the engine interface of the manager, the different streams from the LMEM to the different kernels are defined. To set a stream, two parameters are necessary: the address of the first value and the length of the stream.
```java
ei.setLMemLinear("weightsConv1", zero, size1);
ei.setLMemLinear("weightsConv2", size1, size2);
ei.setLMemLinear("weightsConv3", size1 + size2, size3);
ei.setLMemLinear("weightsLinear1", size1 + size2 + size3, size4);
ei.setLMemLinear("weightsLinear2", size1 + size2 + size3 + size4, size5);
```
### CPU code
<img align="right" src="https://github.com/cyberbotics/optima/blob/main/docs/images/cpu_code_diagram.png" alt="CPU code diagram" width="200">

The CPU code is complementary to the DFE part. It is responsible for executing the car controller code as well as calling SLiC functions to execute FPGA computation.

At the start of the simulation, the camera is enabled and a driver object, useful to apply speed and steering values to the car, is initialized. Then, the parameters of the CNN are loaded from the corresponding text files. Weights for convolution layers are transposed to fit the order of operation of the FPGA design. Parameters are written to the LMEM using the SLiC interface created in the manager.

```cpp
ConvNetwork_writeLMem_actions_t memoryActions;
memoryActions.param_start = 0;
memoryActions.param_size = fWeights.size();
memoryActions.instream_fromcpu = fWeights.data();

ConvNetwork_writeLMem_run(max_engine, &memoryActions);
```

At each simulation step, a new image is retrieved from the front camera and normalized using the mean and standard deviation values taken from the training part. The image, as well as the bias values, are set as new SLiC actions. These actions are transferred to the DFE for computation and the output value of the network is retrieved in a vector of size 2. Both values are scaled back to normal and applied to the car for driving. 

## Optimization
### Convolution kernel
<img align="right" src="https://github.com/cyberbotics/optima/blob/main/docs/images/conv_kernel_opti.png" alt="Convolution parallelization illustration" width="500">

To reduce the number of ticks during which the convolution kernels run, operations must be parallelized. As described in the [convolution layer structure](#convolution-kernel), operations are performed overall dimensions in the following order: 

1. width
2. height
3. output channels
4. input channels

This structure allows using the same input pixel for multiple dot products over different output channels during one clock cycle. In the example on the right, the number of output channels is equal to 4 and the parallelization factor is 2. The order of the calculations is as follows.

* Tick n: both red pixels are virtually the same because grey input channels are the same for all filters. It enters the pipeline and is written to the FMEM. The 3x3 region around the red pixel is multiplied by filters 1 and 2 at the **same** clock cycle.
* Tick n + 1: purple pixels correspond to the next pixel on the input channel. It enters the pipeline and is also written to the FMEM. The 3x3 region around the purple pixel is multiplied by filters 1 and 2 at the **same** clock cycle.
* Tick n + width*height: Once the two filters have passed over the complete input channel, the same process is applied for the next two filters. Yellow pixels are the same as the red ones. It is read at the memory address where the red pixel was written. The 3x3 region around the yellow pixel is multiplied by filters 3 and 4 at the same tick.
* Tick n + width*height + 1: green pixels are the same as the purple ones. It is read at the memory address where the purple pixel was written. The 3x3 region around the green pixel is multiplied by filters 3 and 4 at the same tick.

This acceleration divides the execution time by the number of filters applied at the same time at each clock cycle. In this example, the number of ticks is therefore divided by two.

The fully-optimized convolution kernel code is located in the [source files of the shared library](/cyberbotics/optima/blob/main/CNN-autonomous-car/libraries/cnn_dfe/src/convnetwork/ConvolutionKernel.maxj).

### Max-pooling kernel
After the convolution layers have been optimized, the max-pooling kernels must be slightly adapted to the new input stream structure. Indeed, without convolution optimization, each output channel is fully computed and output before moving to the next channel. When the parallelization coefficient is greater than 1 for convolutions, the output is made of vectors that each contain several output channels equal to this coefficient.

<img align="left" src="https://github.com/cyberbotics/optima/blob/main/docs/images/pool_kernel_opti.png" alt="Max-pooling parallelization illustration" width="200">

The input stream can be visualized in the figure on the left. Each color panel represents a vector containing the parallelized output channels of the previous convolutional layer. The numbers indicate the index of the individual output channels. The corresponding data stream and order are shown above the three-dimensional representation. In this example, the previous convolution kernel has a parallelization coefficient of 4.

Knowing the new structure of the input stream, the windowing process using stream offsets must be adapted to take into account the vector size to compare the correct values for the maximum calculation.

In addition to these modifications to the kernel, the pooling operation can also be accelerated. At each clock cycle, multiple inputs enter the pipeline and their corresponding window and maximal value are computed and released to the next layer.

The fully-optimized max-pooling kernel code is located in the [source files of the shared library](/cyberbotics/optima/blob/main/CNN-autonomous-car/libraries/cnn_dfe/src/convnetwork/MaxPoolKernel.maxj).

### Transpose kernel
<img align="right" src="https://github.com/cyberbotics/optima/blob/main/docs/images/trans_kernel_diag.png" alt="Max-pooling parallelization illustration" width="300">

Convolution layers take streams containing all input channels consecutively as input. Therefore, the stream exiting the max-pooling layer must be transposed to match the correct order. As seen in the last section, the stream has an order that depends on the convolution parallelization factor. With the help of this coefficient, the transpose kernel writes all the input streams to memory during the first few ticks. Once all the data is written, the memory is read using an address counter with correct offsets to recreate the transposed stream.

These operations and visualization of input and output streams are shown in the diagram on the right.

The usage of these kernels is not very dramatic regarding the performance. Their execution can mostly be done in parallel with the previous pooling layer and with the next convolution layer. This asynchronous behavior reduces a lot of their impact on the final execution time.

The transpose kernel code is located in the [source files of the shared library](/cyberbotics/optima/blob/main/CNN-autonomous-car/libraries/cnn_dfe/src/utils/TransposeKernel.maxj).

### Linear layer kernel
Linear layers are simply parallelized with input vectors. Instead of performing only one multiplication every tick, a vector of inputs and weights is propagated into the pipeline and the dot product between both vectors is performed at each tick.

The fully-optimized linear layer kernel code is located in the [source files of the shared library](/cyberbotics/optima/blob/main/CNN-autonomous-car/libraries/cnn_dfe/src/convnetwork/LinearLayerKernel.maxj).

### CPU code
There are three ways to accelerate one loop of the simulation, shown in the table below.
First, the image processing, as well as the CNN evaluation, can be parallelized with the simulation step. This is achieved by splitting the Webots robot step function into two parts to execute both image normalization and CNN execution sequentially while Webots performs a step update (see [this PR](https://github.com/cyberbotics/webots/pull/4107) for more information).

<div align=center>

Simulation step parallelization |  Image normalization parallelization | CNN inference parallelization
:-------------------------:|:-------------------------:|:-------------------------:
<img src="https://github.com/cyberbotics/optima/blob/main/docs/images/parallelization_sim1.png" alt="step parallelization" width="270">  |  <img src="https://github.com/cyberbotics/optima/blob/main/docs/images/parallelization_sim2.png" alt="normalization parallelization" width="297"> | <img src="https://github.com/cyberbotics/optima/blob/main/docs/images/parallelization_sim3.png" alt="CNN inference parallelization" width="280">

</div>

In addition to this type of parallelization, the SLiC API allows another way of optimization. The CNN evaluation can be executed in non-blocking mode. This means that once the FPGA process is started, the CPU continues to execute code while the
DFE is running the set of actions. A _wait_ function can be placed anywhere in the code to re-synchronize the CPU and DFE when the latter process is terminated. Using this non-blocking mode, the normalization of the image can be performed in parallel with the sequential execution of the simulation step and the CNN evaluation. 

Moreover, the non-blocking mode also allows a third parallelization mode. indeed, the CNN inference can be performed in parallel with the sequential execution of the simulation step and the image normalization.

Unfortunately, it is impossible to execute the three processes at the same time, because the steering and speed values resulting from a given camera image would be applied 2 simulation steps later. This would introduce too much latency for the car to drive accurately on the road. The optimal strategy is to run the slower process alone in parallel with the two others to obtain the best performance possible.

The FPGA car controller code is located in the [controller folder](/cyberbotics/optima/blob/main/CNN-autonomous-car/controllers/CNN_autonomous_car_fpga/CNN_autonomous_car_fpga.cpp). The parallelization mode can be defined using an input argument.

### Optimal parameters
Optimal parameters englobe parallelism inside kernels but also clock frequency. A good trade-off between both must be found. Sometimes reducing parallelism inside kernels implies lower congestion and allows a higher frequency. In other cases, increasing parallelism can be better than using some additional MHz of frequency. 

Compared to the (MLP example)[https://github.com/cyberbotics/optima/wiki/MLP-Forward-Propagation-on-DFE:-Results-and-Optimization], this application uses LMEM which also has its own clock. Its default frequency is 272.5 MHz. Convolutional kernels are requesting a considerable amount of weights per tick and take a large amount of on-chip logic when parallelized. Consequently, the LMEM controller may fail to meet timing at high parallelism. The LMEM frequency can be adjusted in consequence.

The following table shows the optimal choice of parallelism for each kernel, as well as the selected clock frequencies.

<div align="center">

<table>
    <thead>
        <tr>
            <th>Parameter</th>            
            <th>Value</th>
            <th>SLR</th>
        </tr>
    </thead>
    <tbody>      
        <tr>
            <td>CONV1</td>
            <td>16</td>
            <td>A</td>
        </tr>
        <tr>
            <td>POOL1</td>
            <td>4</td>
            <td>A</td>
        </tr>
        <tr>
            <td>CONV2</td>
            <td>16</td>
            <td>B</td>
        </tr>
        <tr>
            <td>POOL2</td>
            <td>4</td>
            <td>B</td>
        </tr>
        <tr>
            <td>CONV3</td>
            <td>16</td>
            <td>C</td>
        </tr>
        <tr>
            <td>POOL3</td>
            <td>4</td>
            <td>C</td>
        </tr>
        <tr>
            <td>LINEAR1</td>
            <td>64</td>
            <td>C</td>
        </tr>
        <tr>
            <td>LINEAR2</td>
            <td>1</td>
            <td>C</td>
        </tr>
        <tr>
            <td>Stream Frequency</td>
            <td>230 MHz</td>
            <td></td>
        </tr>
        <tr>
            <td>LMEM Frequency</td>
            <td>240 MHz</td>
            <td></td>
        </tr>
    </tbody>
</table>

</div>

Using a higher parallelization factor on each type of layer results in very high congestion, implying timing failures at low frequency already. LMEM frequency is taken down to 240 MHz to meet timing, while the stream frequency can be set up to 230 MHz to still meet timing and obtain the fastest execution time.

At high stream frequencies (above 200MHz), the compilation process ends successfully, indicating that timing was met, but may still output wrong results at runtime. The Xilinx FPGA in a Jumax DFE is made of three Super Logic Regions (SLRs). These regions are like three FPGAs "glued" together. The crossing connections are still very fast but not as much as the routing connections within an SLR. This is why, by default, the compiler assigns all kernels to an SLR region before using the two others. Unfortunately, this leads to high congestion of some regions on the chip that fails to meet timing at runtime, which is not caught by the compiler. To counter this problem, the kernels can be forced to be assigned to specific regions. The table above lists the respective SLR for each kernel.

## Results (Deliverable 1)
The following table shows the results of the FPGA design for 3 different optimization stages. The first one, called _No parallelism_, has parallelization coefficients set to 1 and a clock frequency of 100MHz. The second, _Full parallelism_, corresponds to the optimal parallelization parameters described in the previous section. The clock frequency is still kept at the default value (100 MHz). Finally, the last optimization consists in applying the highest achievable frequency, namely 230 MHz.

<div align="center">

<table>
    <thead>
        <tr>
            <th></th>            
            <th>CNN DFE</th>
            <th>Sim rendering</th>
            <th>Image normalization</th>
            <th>Loop optimization 1</th>
            <th>Loop optimization 2</th>
            <th>Loop optimization 3</th>
            <th>Best performance GPU</th>
            <th>Sim speed (GPU)</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>No parallelism</td>            
            <td>176ms</td>
            <td>22ms</td>
            <td>1.7ms</td>
            <td>177.7ms</td>
            <td>198ms</td>
            <td>176ms</td>
            <td>176ms</td>
            <td>0.17x</td>
        </tr>        
        <tr>
            <td>Full parallelism</td>
            <td>9.7ms</td>
            <td>22ms</td>
            <td>1.7ms</td>
            <td>22ms</td>
            <td>31.7ms</td>
            <td>23.7ms</td>
            <td>9.7ms</td>
            <td>3.09x</td>
        </tr>
        <tr>
            <td>Parallelism + 230 MHz</td>
            <td>5.5ms</td>
            <td>22ms</td>
            <td>1.7ms</td>
            <td>22ms</td>
            <td>27.5ms</td>
            <td>23.7ms</td>
            <td>5.5ms</td>
            <td>5.45x</td>
        </tr>
    </tbody>
</table>

</div>

As highlighted in [Convolutional Neural Network Inference On CPU - Results](https://github.com/cyberbotics/optima/wiki/Convolutional-Neural-Network-Inference-On-CPU#results), no GPU is available on Jumax which means that the rendering is very slow. The improvement on the CNN inference, given by the FPGA, has practically no impact because the controller waits for the Webots rendering to be finished.

From this observation, the results obtained and observed on Jumax are first listed in the _Loop optimization_ columns. Modes 1 to 3 refer to the different ways to parallelize the controller loop, described in [Optimization - CPU code](#cpu-code-1). The listed times are measured on Jumax and correspond to the average real time to execute one loop of the controller.

_Best performance GPU_ shows the execution time of one step if a standard GPU was available. In this case, the rendering time is predicted to take around 1ms, which is equivalent to the result obtained on the local machine with GPU in [Convolutional Neural Network Inference On CPU - Results](https://github.com/cyberbotics/optima/wiki/Convolutional-Neural-Network-Inference-On-CPU#results). In this scenario, the CNN inference takes more time than the sequential execution of image normalization and simulation rendering. Therefore, the CNN computation becomes the only bottleneck, and control loop parallelization mode 3 is the most efficient strategy.

Finally, the corresponding simulation speed (ratio between simulated time and real time) is listed. The timestep of the simulation is set to 30ms, as for the CPU performance evaluation. The ratio can be estimated by dividing the timestep by the execution time of the controller loop.

