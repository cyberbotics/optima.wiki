## Goal
The structure of the DFE implementation of the deep learning inference is detailed on the following page: [Forward Propagation on DFE: Structure](https://github.com/cyberbotics/optima/wiki/Forward-Propagation-on-DFE:-Structure). This design is not optimized and has very large execution time, far away from the CPU and from the best reachable FPGA performance. These results are shown in the next section named "Basic design".

This page shows the different approaches and solutions to optimize the application and improve the execution time. Each section explains the new approach used and the new intermediate results obtained.

## Basic design
The table below shows the time in seconds to execute the forward propagation using the basic adaptation. It shows the results for different number of images. 

The times can be predicted very accurately. The number of ticks is known and has to be set in the manager. The FPGA on Jumax are running at the frequency of 100 MHz. This means that the time to execute a program is simply equal to nbTicks / 100 MHz. The theoretical time for the maximal number of images (60'000) is shown in the result tables.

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

We can observe that the value obtained in practice is very close to the theoretical one. In fact, it is even a bit smaller. This is because the theoretical calculation is naive and is the sum of each layer. In reality the blocks in the manager work asynchronously. This means that output values from the first kernel are buffered inside FIFO memory blocks until it can be used by the second one. Once a complete vector is available the second kernel computes the first dot product. This means that in reality the time is a bit lower than the one computed in the table.

DESCRIBE AND EXPLAIN LOGIC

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

## Input vectors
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
            <td>s</td>
        </tr>
    </tbody>
</table>

</div>
Input vectors 
add line to table

## Output vectors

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
            <td>s</td>
        </tr>
    </tbody>
</table>

</div>
"loop unrolling"

## Loop tiling
At low time the offset of transferring parameters is more important than the gain due to parallelization vs theory -> can be calculated (show formula)

## Fixed point implementation

## Stream replication

## Higher DFE clock frequency

## Multiple DFEs

## Fixed point type size

## Conclusion
Limits = i/o + logic on board. Here the design is relatively simple (1 layer of size 64). It means that the logic is only ... % and the computation time is negligible compared to the transfer of data which is large (205MB).

Solution = better transfer bus

Larger networks would lead to a larger gap with the CPU. Indeed, the calculation part would be more important than the data transfer and would leave more room for parallelization. 


