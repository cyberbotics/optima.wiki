## Goal
In [Autonomous Car Simulation](https://github.com/cyberbotics/optima/wiki/Autonomous-Car-Simulation), a car was trained to follow a track using the PyTorch framework. The project is not focused on the accuracy of the network but on its execution time. The goal is to show that the speed of the simulation can be improved using FPGAs instead of optimized CPU code. This page explains the key points of the adaptation of the inference into CPU C++ code.

## Structure
Same architecture as MLP framework with CONV and MAXPOOL classes.

Network from the paper. Loading model parameters from text file into the Network object.

Get image from car camera, normalize using mean and std from scripts, pass through forward propagation to compute speed and steering, apply them to the car.

## Optimization: fixed-point representation
As for MLP, optimization through number representation. 16 fractional bits were enough.

## Optimization: OpenMP multithreading
Multithreading is a bit trickier than for the MLP example, as there is only a single image going through the forward propagation during a step of simulation. Some parts of the network can still be parallelized.

For convolution layers, the operations on different output channels are independent and can be done in parallel. For linear layers, the operations can be parallelized on output neurons, but the process is very limited as the threads are trying to access the same resources at the same time. Even on Jumax, using more than 6 threads becomes sub-optimal because of the memory access overhead.

It is also important to be careful about the order of the outputs. OpenMP allows to recover the correct order of a loop output using threads index values.

The optimized code containing fixed-point representation and multithreading is located [here](https://github.com/cyberbotics/optima/blob/main/CNN-autonomous-car/controllers/CNN_autonomous_car_cpu_fixed/CNN_autonomous_car_cpu_fixed.cpp).

## Results

<div align="center">

<table>
    <thead>
        <tr>
            <th></th>            
            <th colspan =4>2 × AMD EPYC 7601 @ 2.7 GHz × 64T</th>
            <th colspan =4>Intel® Core™ i7-6700 CPU @ 3.40GHz × 8T</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td></td>
            <td colspan=2> </td>
            <td colspan=2> </td>
            <td colspan=2> </td>
            <td colspan=2> </td>
        </tr>        
        <tr>
            <td>   </td>
            <td></td>
            <td> </td>
            <td> </td>
            <td> </td>
            <td> </td>
            <td></td>
            <td> </td>
            <td></td>
        </tr>
        <tr>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
            <td></td>
        </tr>
    </tbody>
</table>

</div>

Explain 4 types of results. (fixed float multi no CNN).

Explain bottlenecks: on jumax bottleneck is the camera. Its impact can be reduced by parallelizing the Webots operations (camera rendering) and CNN computation. This is achieved by splitting the Webots step function in two parts: sending data and receiving data. All operations made in between are parallel to the Webots step processing.

Optimized version: 20ms for camera and 30 for CNN. But when no CNN -> simulation speed is limited by the camera rendering.

On the local machine with GPU this is not the case. the camera processing takes approximately 1ms, which even with no forward prop is not the bottleneck. In fact other functions of the controller (like image normalization) is still slower.

For the comparison with the FPGA results, head to [Performance Comparison CPU | FPGA](https://github.com/cyberbotics/optima/wiki/Performance-Comparison-CPU-%7C-FPGA).