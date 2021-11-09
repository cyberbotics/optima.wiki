## Goal
The structure of the DFE implementation of the deep learning inference is detailed on the following page: [Forward Propagation on DFE: Structure](https://github.com/cyberbotics/optima/wiki/Forward-Propagation-on-DFE:-Structure). This design is not optimized and has very large execution time, far away from the CPU and from the best reachable FPGA performance. These results are shown in the next section named "Basic design".

This page shows the different approaches and solutions to optimize the application and improve the execution time. Each section explains the new approach used and the new intermediate results obtained.

## Basic design
The table below shows the time in seconds to execute the forward propagation using the basic adaptation. It shows the results for different number of images. 

The times can be predicted very accurately. The number of ticks is known and has to be set in the manager (see [Engine Interface](https://github.com/cyberbotics/optima/wiki/Forward-Propagation-on-DFE:-Structure#engine-interface)). The FPGAs on Jumax are running at the frequency of 100 MHz by default. This means that the time to execute a program is simply equal to nbTicks / 100 MHz. The theoretical time for the maximal number of images (60'000) is shown in the result tables.

<div align="center">

<table>
    <thead>
        <tr>
            <th>10'000 images</th>
            <th>30'000 images</th>
            <th>60'000 images</th>
            <th>Theoretical time</th>
        </tr>
    </thead>
    <tbody>      
        <tr>
            <td>60.28s</td>
            <td>179.31s</td>
            <td>364.64s</td>
            <td>365.87s</td>
        </tr>
    </tbody>
</table>

</div>

We can observe that the value obtained in practice is very close to the theoretical one. In fact, it is even a bit smaller. This is because the theoretical calculation is naive and is the sum of each layer times. In reality the blocks in the manager work asynchronously. This means that output values from the first kernel are buffered inside FIFO memory blocks until it can be used by the second one. Once a complete vector is available the second kernel computes the first dot product. This means that in reality the time is a bit lower than the one computed in the table.

The table below shows the percentage of logic used out of the total available on the engine.

<div align="center">

<table>
    <thead>
        <tr>
            <th>LookUp Tables (LUTs)</th> 
            <th>FlipFlops (FFs)</th>     
            <th>Digital Signal Processors (DSPs)</th>
            <th>Block memory (BRAM)</th>
        </tr>
    </thead>
    <tbody>      
        <tr>
            <td>1.9%</td>
            <td>1.8%</td>
            <td>0.58%</td>
            <td>4.14%</td>
        </tr>
    </tbody>
</table>
</div>

The logic usage is one of the key point when optimizing a DFE application, because it is a limiting factor with the I/O transfer speed. Once the FPGA is fully used, it means that our design cannot be optimized further or that the parallelization should be done in lighter way (by using different optimization techniques for example).

Here the logic used is very low. The LookUp tables (LUTs) are used for logic operations like OR, XOR and equal but also for additions. 1 LUT is required to operate on 1 bit. This means that adding 2 fixed point numbers represented by 32 bits is taking 32 LUTs. 

FlipFlops (FFs) are used to form registers to store a value in the pipeline. This is useful if a value must be used after some delay because it waits for another operation to complete. To store a 32 bits value, 32 FFs are required, i.e. 1 FF per bit.

Digital Signal Processors (DSPs) are microprocessor units used to perform multiplications. To multiply two 32 bits fixed point numbers, 4 DSP are used.

The Block memory (BRAM) are units of 36KBits memory on the FPGA. They are used for the Fast Memory (FMEM) declared in the kernels and for FIFO blocks in the manager to buffer data. Each memory declared in the kernel has two read and two write ports. If more ports are needed than available at a given clock cycle, the memory is duplicated.

For the basic implementation, the logic usage is very low, which means that there is room for parallelization.

## Input vectors
A first very intuitive possible parallelization is using vector type as input. MaxCompiler provides multiple composite types like vectors or complex numbers. Vectors are wrapper around data which allow to release multiple inputs at each clock cycle.

The original multiplication between one input and one weight becomes now a dot product between two vectors. The dot product is simply the multiplication of both vectors and then using a recursive sum over the elements of the vector to add them together. This operation can be performed during one single tick, at the cost of more logic usage. The global product detailed in the basic application is now grouped into multiple dot product parts which are computed in one single tick.

The inputs are now of a vector type defined with the following piece of code. Vector size must be a divider of the input size of one sample.
```
DFEVectorType<DFEVar> parallelVec = new DFEVectorType<DFEVar>(dfeFloat(8,24), vecSize);
```

The dot product is achieved using an external Kernel component:
```
DotProductKernel dp = new DotProductKernel(getKernel(), vecSize, dfeFloat(8,24));
dp.setInputs(inPort, weight);
mul = dp.getOutput();
```

The kernel code of the dot product is available here: [DotProductKernel.maxj]() ADD LINK!!!

The table below shows the results of different input vector size for both layers compared to the previous basic implementation (first line of the table).

<div align="center">

<table>
    <thead>
        <tr>
            <th>Input Dim1</th> 
            <th>Input Dim2</th>     
            <th>10'000 images</th>
            <th>30'000 images</th>
            <th>60'000 images</th>
            <th>Theoretical time</th>
        </tr>
    </thead>
    <tbody>      
        <tr>
            <td>1</td>
            <td>1</td>
            <td>60.28s</td>
            <td>179.31s</td>
            <td>364.64s</td>
            <td>365.87s</td>
        </tr>
        <tr>
            <td>8</td>
            <td>8</td>
            <td>s</td>
            <td>s</td>
            <td>s</td>
            <td>45.73s</td>
        </tr>
        <tr>
            <td>16</td>
            <td>16</td>
            <td>3.8s</td>
            <td>11.35s</td>
            <td>22.65s</td>
            <td>22.86s</td>
        </tr>
    </tbody>
</table>
</div>

The result is clear: by parallelizing the input data by 8, the runtime is divided by a factor 8. With vectors of size 16, the execution time is 16 times smaller. This is because the computation time is much larger and dominating the I/O transfer and memory access times. As seen before the computation time can be computed using the number of ticks. In this case the number of ticks is simply divided by the input vector size.

## Output vectors
With the previous optimization, multiple multiplications are performed each clock cycle. But this is only for one single output at a time. The memory allows to reuse the inputs to compute the next output a few ticks later. Another idea of parallelization is to take advantage of the fact that an input vector enters the pipeline from the memory to execute several dot products with different weights for several outputs at each clock cycle. This behavior can be achieved using a for-loop and accessing the correct weights in memory.

```
FOR LOOP CODE
```

PRESENT TABLE

<div align="center">

<table>
    <thead>
        <tr>
            <th>Input Dim1</th> 
            <th>Input Dim2</th>     
            <th>Output Dim1</th>
            <th>Output Dim2</th>
            <th>10'000 images</th>
            <th>30'000 images</th>
            <th>60'000 images</th>
            <th>Theoretical time</th>
        </tr>
    </thead>
    <tbody>      
        <tr>
            <td>1</td>
            <td>1</td>
            <td>1</td>
            <td>1</td>
            <td>60.28s</td>
            <td>179.31s</td>
            <td>364.64s</td>
            <td>365.87s</td>
        </tr>
       <tr>
            <td>8</td>
            <td>8</td>
            <td>1</td>
            <td>1</td>           
            <td>s</td>
            <td>s</td>
            <td>s</td>
            <td>45.73s</td>
        </tr>
        <tr>
            <td>16</td>
            <td>16</td>
            <td>1</td>
            <td>1</td> 
            <td>3.8s</td>
            <td>11.35s</td>
            <td>22.65s</td>
            <td>22.86s</td>
        </tr>
        <tr>
            <td>16</td>
            <td>16</td>
            <td>2</td>
            <td>1</td> 
            <td>s</td>
            <td>s</td>
            <td>s</td>
            <td>s</td>
        </tr>
        <tr>
            <td>28</td>
            <td>32</td>
            <td>2</td>
            <td>1</td> 
            <td>s</td>
            <td>s</td>
            <td>s</td>
            <td>s</td>
        </tr>
         <tr>
            <td>28</td>
            <td>32</td>
            <td>4</td>
            <td>1</td> 
            <td>s</td>
            <td>s</td>
            <td>s</td>
            <td>s</td>
        </tr>
    </tbody>
</table>

</div>

TABLE OBSERVATION
## Loop tiling



At low time the offset of transferring parameters is more important than the gain due to parallelization vs theory -> can be calculated (show formula)

## Fixed point implementation

## Higher DFE clock frequency

## Fixed point type size
Send actual integer values and then apply normalization on DFE

## Multiple DFEs

## Resource Usage


## Conclusion
Limits = i/o + logic on board. Here the design is relatively simple (1 layer of size 64). It means that the logic is only ... % and the computation time is negligible compared to the transfer of data which is large (205MB).

The input is not large -> vector of size 784 to avoid using RAM for the input. This way we win in memory space + memory timing. But here not really important because we have enough memory and bottleneck is transfer.

Solution = better transfer bus

Larger networks would lead to a larger gap with the CPU. Indeed, the calculation part would be more important than the data transfer and would leave more room for parallelization. 


