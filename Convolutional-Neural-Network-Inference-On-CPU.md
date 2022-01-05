## Goal
In [Autonomous Car Simulation](https://github.com/cyberbotics/optima/wiki/Autonomous-Car-Simulation), a car was trained to follow a track using the PyTorch framework. The project is not focused on the accuracy of the network but on its execution time. The goal is to show that the speed of the simulation can be improved using FPGAs instead of optimized CPU code. This page explains the key points of the CPU code.

## Architecture
Same architecture as MLP framework with CONV and MAXPOOL classes.

Network from the paper. Loading model parameters from text file into the Network object.

Get image from car camera, normalize using mean and std from scripts, pass through forward propagation to compute speed and steering, apply them to the car.

## Fixed-point representation
As for MLP, optimization through number representation. 16 fractional bits were enough.

## Multithreading implementation
Multithreading is a bit trickier than for the MLP example, as there is only a single image going through the forward propagation during a step of simulation. Some parts of the network can still be parallelized.

For convolution layers, the operations on different output channels are independent and can be done in parallel. For linear layers, the operations can be parallelized on output neurons, but the process is very limited as the threads are trying to access the same resources at the same time. Even on Jumax, using more than 6 threads becomes sub-optimal because of the memory access overhead.

It is also important to be careful about the order of the output. OpenMP allows to recover the correct order of a loop output using threads index values.

The optimized code containing fixed-point representation and multithreading is located [here](https://github.com/cyberbotics/optima/blob/main/CNN-autonomous-car/controllers/CNN_autonomous_car_cpu_fixed/CNN_autonomous_car_cpu_fixed.cpp).

## Results
See performance page.