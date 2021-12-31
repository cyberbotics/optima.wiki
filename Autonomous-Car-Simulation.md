## Goal
The comparison of the implementation of a toy example ([Multilayers Perceptrons](https://github.com/cyberbotics/optima/wiki/MLP-Forward-Propagation-on-DFE:-Results-and-Optimization)) on CPU and the DFE of Jumax allowed to have an idea of the programming possibilities of the chips as well as the achievable performances.

Still within the framework of deep learning, the continuation of the project aims at extending the evaluation of the performances to a more concrete project involving a simulation on Webots. Until now, only multilayer perceptrons have been considered. The neural network structure is extended to convolutions in order to obtain a higher complexity and a more interesting implementation on DFE.

This page makes a brief literature review of robotic applications involving convolutional neural network (CNN) in order to identify an interesting simulation to implement on Webots. The adaptation of the selected simulation is then described through the collection of the dataset, the architecture of the neural network, its training and finally the test on an unknown dataset.

## Literature review
Convolutional neural networks have become a standard in the field of computer vision. Their ability to detect features in the 2D space (of an image input for example) allows them to be much more accurate than networks consisting only of fully connected layers (MLPs). More and more applications link the vision of the robot to a convolutional neural network in order to dictate its behavior. The following non-exhaustive list shows various state of the art robotics research that use convolutional neural networks.

* 1
* 2
* 3
* ...

## Trajectory planning and dataset collection

## Neural network architecture and training

## Inference in simulation