## JUMAX Access and Webots Installation
The following pages explain how to access to the JUMAX machine, how to compile and start Webots on it and also expose a benchmark of the 2 Webots display options.

* [How to Access Jumax](https://github.com/cyberbotics/optima/wiki/Access-Jumax)
* [How to Compile Webots on Jumax](https://github.com/cyberbotics/optima/wiki/Compile-Webots-on-Jumax)
* [How to Start Webots](https://github.com/cyberbotics/optima/wiki/Start-Webots)

## MaxIDE and MaxCompiler 
The following pages explain the basics of accelerated applications, how to start the Maxeler IDE to code DFE applications (MaxIDE), and how to compile them using MaxCompiler.
* [Basics of DFE Applications](https://github.com/cyberbotics/optima/wiki/Basics-of-DFE-Applications) 
* [Start MaxIDE](https://github.com/cyberbotics/optima/wiki/Start-MaxIDE)
* [Run DFE Applications with MaxIDE](https://github.com/cyberbotics/optima/wiki/Run-DFE-Applications-With-MaxIDE)
* [Compile DFE Applications for Webots](https://github.com/cyberbotics/optima/wiki/Compile-DFE-Applications-for-Webots)
* [Compilation Debug and Timing Improvement](https://github.com/cyberbotics/optima/wiki/Compilation-Debug-and-Timing-Improvement)

## Accelerated Multilayers Perceptrons
In order to know the order of magnitude of the gain that can be obtained on the Jumax FPGAs, the following workflow is applied:
* Implementation of multilayers perceptrons on CPU :
    * [Creation of a MLP Deep Learning Framework in C++](https://github.com/cyberbotics/optima/wiki/Creation-of-a-MLP-Deep-Learning-Framework-in-CPP)
    * [MLP Forward Propagation on CPU: Tests and Results](https://github.com/cyberbotics/optima/wiki/MLP-Forward-Propagation-on-CPU:-Tests-and-Results)
* Adapting the multilayers perceptron (MLP) inference for FPGA:
    * [MLP Forward Propagation on DFE: Structure](https://github.com/cyberbotics/optima/wiki/MLP-Forward-Propagation-on-DFE:-Structure)
    * [MLP Forward Propagation on DFE: Results and Optimization](https://github.com/cyberbotics/optima/wiki/MLP-Forward-Propagation-on-DFE:-Results-and-Optimization)

## Autonomous car simulation using Convolutional Neural Networks
The following steps show the implementation of a state-of-the-art robotic application in simulation which uses a Convolutional Neural Network (CNN) and highlights the difference in performance between CPU and FPGA in this context.
 
* [Implementation of a state-of-the-art robotic application in simulation](https://github.com/cyberbotics/optima/wiki/Autonomous-Car-Simulation)
    * [Literature review](https://github.com/cyberbotics/optima/wiki/Autonomous-Car-Simulation#literature-review)
    * [Trajectory planning and dataset collection](https://github.com/cyberbotics/optima/wiki/Autonomous-Car-Simulation#trajectory-planning-and-dataset-collection)
    * [Neural network architecture and training](https://github.com/cyberbotics/optima/wiki/Autonomous-Car-Simulation#neural-network-architecture-and-training)
    * [Inference in simulation](https://github.com/cyberbotics/optima/wiki/Autonomous-Car-Simulation#inference-in-simulation)
* [Convolutional Neural Network inference on CPU](https://github.com/cyberbotics/optima/wiki/Convolutional-Neural-Network-Inference-On-CPU)
* [Convolutional Neural Network inference on FPGA](https://github.com/cyberbotics/optima/wiki/Convolutional-Neural-Network-Inference-On-FPGA)
* [Deliverable 1: CNN performance comparison CPU/FPGA](https://github.com/cyberbotics/optima/wiki/Deliverable-1:-CNN-Performance-Comparison-CPU-%7C-FPGA)
* [Deliverable 2: CNN performance comparison CPU/FPGA](https://github.com/cyberbotics/optima/wiki/Deliverable-2:-CNN-performance-comparison-CPU-FPGA)
* [How to run the most optimized car simulation](https://github.com/cyberbotics/optima/wiki/How-to-run-the-most-optimized-car-simulation)
 