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
The MNIST dataset is used to evaluate the performance of the networks. It consists of hand-written digits (28x28 images) associated with their respective labels (zero to nine). 

The dataset is loaded with an external library: [Simple C++ reader for MNIST dataset](https://github.com/wichtounet/mnist). To compare labels with the output of the network, they must be converted to one hot labels. For example, a label 7 must be converted to [0,0,0,0,0,0,0,1,0,0]. 

For this framework, each image is represented as a 1-dimensional vector. 

### Forward Propagation
The forward propagation consists in passing an image as input and calculating the output of the network, representing the probability for the digit to be one of the 10 numbers. In general, the digit with the biggest probability is called the predicted output.

For each layer, the activation is computed using weights, biases and an activation function. The formula for a neuron k with N previous neurons is the following: 

<div align="center">

![equation](http://www.sciweavers.org/tex2img.php?eq=s%5Ek%20%3D%20%5Csum_i%20%28w%5Ek%5Bi%5D%2Ax%5Bi%5D%29%20%2B%20b%5Ek&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0) 
</div>

Each activation of the previous layer is multiplied by the corresponding weight, summed and added to a bias value. This is done for each neuron of a layer.

This result is passed through an activation function to introduce non-linearity. In this framework, tanh is the activation function.

<div align="center">

![equation](
http://www.sciweavers.org/tex2img.php?eq=x%5Ek%20%3D%20%20%5Csigma%20%28s%5Ek%29&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0) 
</div>

Finally the output activation corresponds to the prediction.

### Backward Propagation
Once the output is known, the goal is to change the weights of the network to get as close as possible to the desired target label. In other words, the should be maximal at the target digit and as small as possible for others.

Backward propagation allows to compute by how much each weight and bias should be tuned to get closer to the target output. These variations are called gradients. The output error can be back-propagated to compute these gradients.

First, one calculates the gradient of the output loss. In this framework, the loss is the Mean Square Error between the output vector and the target one.


### Training

### Testing

## Optimization
## Results


