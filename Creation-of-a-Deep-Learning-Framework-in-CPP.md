## Goal
The goal of the project is to show that running a robot simulation that uses deep learning applications in its controller(s) can be optimized and run faster using FPGAs. To do that, the simulation controllers must interface with a deep learning framework. Unfortunately adapting well-known Python libraries like [PyTorch](https://pytorch.org/) or [TensorFlow](https://www.tensorflow.org/?hl=fr) to FPGAs is not yet very developed and often only optimized for precise FPGA brands. 

Here for Jumax, the first step consists in designing a basic deep learning framework from scratch in C++. This way the bottlenecks can be easily identified and translated to DFE later. First, it is optimized to run as fast as possible on CPU and evaluated using the [MNIST hand-written numbers dataset](http://yann.lecun.com/exdb/mnist/) on Jumax CPU. In a second step, it is adapted to be executed on Jumax DFEs (see [Adapting the Framework for FPGAs](https://github.com/cyberbotics/optima/wiki/Adapting-the-Framework-for-FPGAs)).

## Structure
## Optimization
## Results


