## Goal
The first objective of Cyberbotics in the OPTIMA project is to show that running a robot simulation that uses deep learning applications in its controller(s) can be optimized to run faster using FPGAs. To do that, the simulation controllers must interface with a deep learning framework. Unfortunately adapting well-known Python libraries like [PyTorch](https://pytorch.org/) or [TensorFlow](https://www.tensorflow.org/?hl=fr) to FPGAs is not yet very developed and often only optimized for precise FPGA brands. 

Here for Jumax, the first step consists in designing a basic multilayers perceptrons (MLP) deep learning framework from scratch in C++. This way the bottlenecks can be easily identified and translated to DFE later. This page explains optimization steps to run the code as fast as possible on CPU and its performance when training on the [MNIST hand-written numbers dataset](http://yann.lecun.com/exdb/mnist/) on Jumax CPU. The flexibility of the framework allows to easily create multilayers perceptrons of any depths and sizes. It is very simple and easy to train weights on the MNIST dataset without having to use external libraries like PyTorch or Tensorflow. 

In a second stage (see [MLP Forward Propagation on CPU: Tests and Results](https://github.com/cyberbotics/optima/wiki/MLP-Forward-Propagation-on-CPU:-Tests-and-Results) and [MLP Forward Propagation on DFE: Results and Optimization](https://github.com/cyberbotics/optima/wiki/MLP-Forward-Propagation-on-DFE:-Results-and-Optimization)), MLP inference execution times on CPU and FPGA are compared using weights trained with this framework.

In a further step, more complex neural networks, including convolutional layers, are tested in the context of a robot simulation. 

This page also recalls some basics and principles of how deep learning works.
 
## Structure
### Classes
There are 3 classes that allow to create a neural network:
* **Network**: A Network object represents the neural network to train and is made of a nb_layers member, which represents the number of layers, and of a vector of LinearLayer objects.
* **LinearLayer**: A LinearLayer object represents a layer of the network. It is made of a size member, which represents the number of neurons in the layer, and of a vector of Neuron objects. 
* **Neuron**: A Neuron object represents a neuron of the layer it belongs to. It stores all members for forward and backward propagation, including the weights, the biases, the gradients, the synaptic weights and activations. 

To create a Network object, the number of layers must be specified, as well as a vector of LinearLayer objects. To create a LinearLayer object, the number of neurons is specified as well as the size of the previous layer to initialize the number of weights for each neuron.

The weights and biases of each neurons are automatically initialized using a normal distribution around zero with a small standard deviation. This way, the activations don't explode or vanish during training. It becomes particularly important for deeper networks (see [Results](https://github.com/cyberbotics/optima/wiki/Creation-of-a-Deep-Learning-Framework-in-CPP#results)).

### Loading Dataset
The MNIST dataset is used to evaluate the performance of the networks. It consists of hand-written digits (28x28 images) associated with their respective labels (zero to nine). 

The dataset is loaded with an external library: [Simple C++ reader for MNIST dataset](https://github.com/wichtounet/mnist). To compare labels with the output of the network, they must be converted to one hot labels. For example, a label 7 must be converted to [0,0,0,0,0,0,0,1,0,0]. 

For this framework, each image is represented as a 1-dimensional vector. 

One important step of input processing is the normalization. Images are made of pixels with values between 0 and 255. To counter the problem of high difference in values, normalization with a mean of zero is a good practice. This way the data is still embedding the same information (no distortion) and training becomes faster and has a lot more chance to converge. Another benefit is that negative input values are introduced which make the activation function really more efficient too (See [Why Data should be Normalized before Training a Neural Network](https://towardsdatascience.com/why-data-should-be-normalized-before-training-a-neural-network-c626b7f66c7d)).

### Forward Propagation
The forward propagation consists in passing an image as input and calculating the output of the network, representing the probability for the digit to be one of the 10 numbers. In general, the digit with the biggest probability is called the predicted output.

For each layer, the activation _x_ is computed using weights, biases and an activation function. The formula for a neuron k with N previous neurons is the following: 

<div align="center">

<img src="https://github.com/cyberbotics/optima/blob/main/docs/images/forward.png">
</div>

Each activation _x_ of the previous layer is multiplied by the corresponding weight _w_, summed and added to a bias value _b_. This is done for each neuron of a layer.

This result _s_ is passed through an activation function to introduce non-linearity. In this framework, the _tanh_ function is the activation function.

<div align="center">

<img src="https://github.com/cyberbotics/optima/blob/main/docs/images/activation.png"> 
</div>

At the end, the activation of the output layer corresponds to the prediction.

The implementation of the forward propagation can be found in the _forward_prop()_ function of the [cpp code](https://github.com/cyberbotics/optima/blob/main/framework-dl-CPU/src/DNN-Framework.cpp).

### Backward Propagation
Once the output is known, the goal is to change the weights of the network to get as close as possible to the desired target label. In other words, the output should be maximal at the target digit and as small as possible for others.

Backward propagation allows to compute by how much each weight and bias should be tuned to get closer to the target output. These variations are called gradients. The output error can be back-propagated to compute these gradients. The error is also called loss. In this framework, the loss is the Mean Square Error (MSE) between the output vector and the target one.

First, one calculates the gradient of the output loss with respect to the output. To do this we take the derivative of the MSE loss. Therefore the gradient equals:

<div align="center">

<img src="https://github.com/cyberbotics/optima/blob/main/docs/images/outputgradient.png"> 
</div>

Then, to continue the back-propagation, the gradient is calculated before the activation function (_tanh_ in this case). For a layer k this is equal to:

<div align="center">

<img src="https://github.com/cyberbotics/optima/blob/main/docs/images/dactivation.png "> 
</div>

From this value, the gradient with respect to the bias and the weights can be computed. The previously calculated gradient is added to the bias one. For the weights gradient, the value is multiplied by the activations of the previous layer.

<div align="center">

<img src="https://github.com/cyberbotics/optima/blob/main/docs/images/dbias.png"> <br>
<img src="https://github.com/cyberbotics/optima/blob/main/docs/images/dw.png "> 
</div>

One important point is that the gradients are accumulated. This is because many images will go through the network at training, therefore accumulating their gradients. Once ALL images have gone through the network, the weights and biases are updated and all images are once again going through the network. The process of passing all images, performing forward and backward propagation and updating the weights is called an epoch.

For previous hidden layers the calculation is almost the same. One of the differences is in the gradient with respect to the activations. For the last layer, it was simply the derivative of the loss. For a hidden layer k and its i<sup>th</sup> neuron, it is the multiplication of the i<sup>th</sup> weights of all j<sup>th</sup> neurons of next layer (k+1) times the gradient before the activation function of this same layer (k+1) at j<sup>th</sup> neuron. 

<div align="center">

<img src="https://github.com/cyberbotics/optima/blob/main/docs/images/dactivationhidden.png">
</div>

For the first hidden layer, there is also a small difference in the calculation of the weights gradient. As there isn't any other layer before, the activations are in fact the image input.

<div align="center">

<img src="https://github.com/cyberbotics/optima/blob/main/docs/images/dwfirst.png">
</div>

The implementation of the backward propagation can be found in the _back_prop()_ function of the [cpp code](https://github.com/cyberbotics/optima/blob/main/framework-dl-CPU/src/DNN-Framework.cpp).

For a better intuition of what is happening when doing backward propagation, the following video from the 3Blue1Brown channel is very illustrative on what is really going on: [What is backpropagation really doing?](https://www.youtube.com/watch?v=Ilg3gGewQ5U)

### Weights Update
At the end of each epoch, when all images have passed through the network and all gradients have been updated, the new weights and biases are computed. The way to do this is to add each gradient to its corresponding weight or bias multiplied by a learning coefficient η.

<div align="center">

<img src="https://github.com/cyberbotics/optima/blob/main/docs/images/wupdate.png">
</div>

The choice of the learning coefficient is crucial. When performing gradient descent, a too high learning rate would make the loss oscillate and the learning would never converge. On the contrary, if the learning rate is too low, the weights are updated too weakly and the algorithm is not able to converge either. A good choice of learning rate in this case is to be inversely proportional to the number of images.

<div align="center">

<img src="https://github.com/cyberbotics/optima/blob/main/docs/images/eta.png">
</div>

Another good strategy is to decrease the learning rate after a certain number of epochs, as we get closer to the optimal values.

The implementation of the weights update can be found in the _update_weights()_ function of the [cpp code](https://github.com/cyberbotics/optima/blob/main/framework-dl-CPU/src/DNN-Framework.cpp).

### Training
First the dataset is loaded and processed. Then the Network is created and initialized. 

The created network is trained during a certain number of epochs. As mentioned before, one epoch corresponds to forward propagating each image through the network and calculating the gradients using the backward propagation for each of them. At the end of each epoch the weights are updated and the gradients are reset to zero.

At each epoch, the number of wrongly classified images is computed using the maximal output value. 

If the previous loss was smaller than the one of the current epoch, it means that the network begins to oscillate and that the current learning rate is too high. When this happens, the learning rate is decreased by a factor of 0.8.

### Testing
The performance of the network can be tested by inputting different images than the ones used for training. This way, the robustness of the network and its capacity to recognize digits that it has never seen before are tested.

At each epoch, forward propagation is performed on test images and the number of wrongly classified images is computed.

### Weights Saving
At the end of the training, the program saves the computed weights and biases to two separate txt files. This way, they can be used in another program later to perform inference.

## Optimization
Using a C++ profiler, the bottlenecks of the code can be observed. In the case of this project, the goal is to reduce the bottlenecks to get the fastest CPU code possible and also removing C++ functions bottlenecks that could not be improved using FPGAs.

The first naive implementation of the framework can be found in the [DNN-Framework-naive.cpp](https://github.com/cyberbotics/optima/blob/main/framework-dl-CPU/src/DNN-Framework-naive.cpp) source file. With the help of [Gprof](https://ftp.gnu.org/old-gnu/Manuals/gprof-2.9.1/html_mono/gprof.html), the time used by each function is listed in the [naive.txt](https://github.com/cyberbotics/optima/blob/main/framework-dl-CPU/optimization/naive.txt) file. These data correspond to a training of 10 epochs, on 6000 images and 1 hidden layer of 50 neurons.

The first bottleneck to solve is the call to the Network, LinearLayer and Neuron object vectors. Indeed, these values are retrieved several billion times in the _back_prop_ and _forward_prop_ functions. To counter this, a local neuron object is created in forward and backward propagation.

The second bottleneck is the size method of C++ vectors. In the naive approach, each time the number of weights of a neuron are needed, it is computed using the _size()_ method. To remove the billion re-computations of vector lengths, a _nb\_weights_ member is added to the Neuron class. 

Finally, to optimize further the loops of forward and backward propagation and also the access _operator[]_ of C++ vectors, the G++ [optimize options](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html) are used. The code is compiled using the -O3 flag, allowing a high difference in execution time.

The result of the optimized code can be found in the [optimized.txt](https://github.com/cyberbotics/optima/blob/main/framework-dl-CPU/optimization/optimized.txt) file. The training runs approximately 35 times faster after optimization.

To reproduce these output files, the following procedure can be applied:
* Compile with `g++ -O3 -g -I/mnist DNN-Framework.cpp -o DNN-Framework -pg`
* Compile with `g++ -g -I/mnist DNN-Framework-naive.cpp -o DNN-Framework-naive -pg`
* Run the produced executable files
* Execute the following command for each executable: `gprof executable >location/to/txt/results`

The remaining bottlenecks are forward and back propagation. These two functions are optimized using FPGAs (see [Forward Propagation on DFE: Structure](https://github.com/cyberbotics/optima/wiki/Forward-Propagation-on-DFE:-Structure)).

## Results
The framework is tested for 2 different networks with the following parameters:

<div align="center">

| NETWORK1 | NETWORK2 |
| ---- | ---- |
| 1 hidden layer of 50 neurons | 2 hidden layers of 50 neurons | 
| 6000 input train images   | 6000 input train images | 
| 2000 epochs   | 2000 epochs |
| Standard deviation epsilon for normal weight initialization = 1e-6   | Standard deviation epsilon for normal weight initialization = 1e-2  |
| 6000 test images   | 6000 test images  |
| MSE Loss   | MSE Loss  |
| Tanh activation function   | Tanh activation function  |

</div>

The second network is deeper (1 more layer), which has an impact on the weight initialization. It is important that the weights have a significantly value to avoid gradient vanishing. If the second network had 1e-6 as standard deviation for initialization, the information would be too close to zero at the output, because of weight multiplication, causing the network to never converge.

<div align="center">

| Results | NETWORK1 | NETWORK2 |
| ------- | ---- | ---- |
| Final Loss | 634.2 | 533.3 |
| Train Error | 4.1% | 3.3% |
| Test Error | 9.3% | 8.7 % |

</div>

Even with a small simple network and only 10% of the MNIST dataset, the network can train to recognize more than 90% of the digits. Increasing the number of layers also improves the quality of the prediction.


