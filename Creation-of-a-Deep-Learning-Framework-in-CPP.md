## Goal
The goal of the project is to show that running a robot simulation that uses deep learning applications in its controller(s) can be optimized and run faster using FPGAs. To do that, the simulation controllers must interface with a deep learning framework. Unfortunately adapting well-known Python libraries like [PyTorch](https://pytorch.org/) or [TensorFlow](https://www.tensorflow.org/?hl=fr) to FPGAs is not yet very developed and often only optimized for precise FPGA brands. 

Here for Jumax, the first step consists in designing a basic deep learning framework from scratch in C++. This way the bottlenecks can be easily identified and translated to DFE later. It is first optimized to run as fast as possible on CPU and evaluated using the [MNIST hand-written numbers dataset](http://yann.lecun.com/exdb/mnist/) on Jumax CPU. In a second step, it is adapted to be executed on Jumax DFEs (see [Adapting the Framework for FPGAs](https://github.com/cyberbotics/optima/wiki/Adapting-the-Framework-for-FPGAs)).

## Structure
### Classes
There are 3 classes that allow to create a neural network:
* **Net**: A Net object represents the neural network to train and is made of a nb_layers member, which represents the number of layers, and of a vector of Linear objects.
* **Linear**: A Linear object represents a layer of the network. It is made of a size member, which represents the number of neurons in the layer, and of a vector of Neuron objects. 
* **Neuron**: A Neuron object represents a neuron of the layer is belongs to. It stores all members for forward and backward propagation, including the weights, the biases, the gradients, and activations. 

To create a Net object, the number of layers must be specified, as well as a vector of Layer objects. To create a Linear layer object, the number of neurons is specified as well as the size of the previous layer to initialize the number of weights for each neuron.

The weights and biases of each neurons are automatically initialized using a normal distribution around zero with a small standard deviation. This way, the activations don't explode or vanish during training. It becomes particularly important for deeper networks (see [Results](https://github.com/cyberbotics/optima/wiki/Creation-of-a-Deep-Learning-Framework-in-CPP#results)).

### Loading Dataset

### Forward Propagation

### Backward Propagation

### Training

### Testing

## Optimization
## Results


