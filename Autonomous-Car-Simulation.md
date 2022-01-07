## Goal
The comparison of the implementation of a toy example ([Multilayers Perceptrons](https://github.com/cyberbotics/optima/wiki/MLP-Forward-Propagation-on-DFE:-Results-and-Optimization)) on CPU and the DFE of Jumax allowed to have an idea of the programming possibilities of the chips as well as the achievable performances.

Still within the framework of deep learning, the continuation of the project aims at extending the evaluation of the performances to a more concrete project involving a simulation on Webots. Until now, only multilayer perceptrons have been considered. The neural network structure is extended to convolutions in order to obtain a higher complexity and a more interesting implementation on DFE.

This page makes a brief literature review of robotic applications involving convolutional neural network (CNN) in order to identify an interesting simulation to implement on Webots. The adaptation of the selected simulation is then described through the collection of the dataset, the architecture of the neural network, its training and finally the test on an unknown dataset.

## Literature review
Convolutional neural networks have become a standard in the field of computer vision. Their ability to detect features in the 2D space (of an image input for example) allows them to be much more accurate than networks consisting only of fully connected layers (MLPs). More and more applications link the vision of the robot to a convolutional neural network in order to dictate its behavior. The following non-exhaustive list shows various state-of-the-art robotics research that use convolutional neural networks.

Robot vision can be used to detect defects for example.
* [Convolutional Neural Networks for Image Processing: An Application in Robot Vision](https://link.springer.com/content/pdf/10.1007%2F978-3-540-24581-0_55.pdf)

A large number of researches are focusing on robot localization using vision. It can be for simple obstacle avoidance to complete SLAM.
* [Convolutional Neural Network-Based Robot Navigation Using Uncalibrated Spherical Images](https://www.mdpi.com/1424-8220/17/6/1341)
* [Navigating Self-Driving Vehicles Using Convolutional Neural Network](https://ieeexplore.ieee.org/abstract/document/8595533)
* [Convolutional Neural Network Based Sensors for Mobile Robot Relocalization](https://ieeexplore.ieee.org/document/8485921)
* [Two-mode Mapless Visual Navigation of Indoor Autonomous Mobile Robot using Deep Convolutional Neural Network](https://ieeexplore.ieee.org/abstract/document/9025851)

Convolutional Neural networks are are also used to compute the rotation and translation of objects for robots to grasp them.
* [Real-World, Real-Time Robotic Grasping with Convolutional Neural Networks](https://link.springer.com/chapter/10.1007/978-3-319-64107-2_50)

The self-driving car that computes its speed and steering from a front camera makes an interesting basis for a simulation comparison implementation on CPU and FPGA. The neural network is less complex than in the other papers but still interesting in terms of number of operations. In addition, car simulation is a more and more popular domain on Webots. Moreover, this is a very illustrative example of the capabilities of neural networks on an everyday application.

## Trajectory planning and dataset collection
The authors of the paper do not give access to their dataset. Furthermore, their research were focused on the Udacity car simulator, which is not the case of this project, centered on Webots. Therefore, the first step consists in collecting a ground truth dataset and training it on the network described by the paper.

<img align="right" src="https://github.com/cyberbotics/optima/blob/main/docs/images/in_CNN_out.png" alt="in and out" width="600">

The network takes an RGB image of size 80x320 as input and has 2 values as output: the corresponding steering and speed applied to the car. The collection of the dataset associates the inputs and the corresponding outputs. To perform this collection, the car must be driven accurately and consistently on a training track.



The global idea is to create a training track in Webots with Road objects and use a script to compute the speed and steering to apply to the car at each timestep of the simulation. This process is called trajectory planning.

### Trajectory planning
The following steps are applied in a Python script to convert a track to a list of speed and steering values:

* Webots Road PROTOs contain a _waypoints_ field to design the shape of the road. These waypoints can be collected from Webots and saved to a text file using the Road PROTO file.

* The script first rotates all waypoints in the global coordinate system and organizes them in the correct order.

* The car must drive in the right lane of the track. The original waypoints are centered on the road. The first processing is to calculate the normal to these landmarks and apply an offset to them so that they are centered on the right lane. The following picture shows an example of an original trajectory (dashed line) and the one with an offset applied to the right.

    <div align=center>

    <img src="https://github.com/cyberbotics/optima/blob/main/docs/images/lane_offset.png" alt="lane offset" width="300">

    </div>

    The following figure shows the waypoints of the training track. An aerial view of the track is shown in [Dataset collection](#dataset-collection).

    <div align=center>

    <img src="https://github.com/cyberbotics/optima/blob/main/docs/images/3D_waypoints.png" alt="waypoints 3D" width="400">

    </div>

* The next step consists in calculating the angle at each waypoint in the global coordinate system using the atan2 function on the vectors of each joining segments. This list of angles is stored in a text file and will be used as heading information for the simulated car.

* From the angles, the curvature of the track is calculated at each point. Authors from [Trajectory Planning for a Four-Wheel-Steering Vehicle](https://personal.ntu.edu.sg/edwwang/confpapers/wdwicar01.pdf) compute the maximal safe speed for a car given the road friction and the curvature.

    <div align=center>

    <img src="https://github.com/cyberbotics/optima/blob/main/docs/images/velocity_formula.png" alt="velocity formula" width="100">

    </div>

     Each segment between waypoints gets an associated speed. This list is saved to another text file. The following graph shows the velocity profile along the track.

    <div align=center>

    <img src="https://github.com/cyberbotics/optima/blob/main/docs/images/velocity_profile.png" alt="velocity profile" width="500">

    </div>

* The car is controlled in a complete open loop, i.e. it has no feedback at runtime. This means that the time spent between each waypoint must be known precisely to avoid any drift in time. In addition, the car is controlled in speed. Using the acceleration of the car and the speed calculated at each segment, the exact time spent between each waypoint is known. The time codes are stored in a text file and will be used by the controller as information to know when to switch to the next speed and heading values.

### Dataset collection
The following picture shows an aerial view of the track in Webots used for the data collection. Waypoints for the trajectory planning are collected on these Road PROTOs.
<div align=center>

<img src="https://github.com/cyberbotics/optima/blob/main/docs/images/autonomous_car_train_track.png" alt="train track" width="700">

</div>

The car starts at the first waypoint and is driven by a C controller. At each timestep, the time data (stored in a text file by the trajectory planning) is checked to locate the car's position on the circuit according to the waypoints. Webots provides a library called Driver which allows to control the car in speed. For each waypoint, the speed value is read and applied to the car. 
The vehicle is turned into a supervisor in order to obtain its heading at each timestep. A simple proportional controller allows to reduce the error between the heading of the car and the one given by the trajectory planning. The Driver library allows to apply a given steering to the wheels proportional to the error of the heading.

While the car is driving on the track using ground truth data, the data set is recorded in the file system. Three cameras are placed at the front of the car: one in the center, one on the left and one on the right. In this way, the dataset is increased by a factor of 3. The real values of speed and steering are also collected, as they may be slightly different to the commands due to response time and imprecision.

The same process is applied to the opposite direction of the circuit in order to obtain an augmented dataset and a more even distribution of turn directions.

### Dataset processing
After collection the dataset contains 35'628 images with their associated steering and speed values. However, it must be processed and cleaned in order to optimize the chances of convergence during training.

The original recorded steering values are very rough because of the proportional controller and the discrete waypoints along the track. To get a smoother curve, the values are averaged on a window of 81. The following graphs show the first 2000 steering values before and after window averaging.

<div align=center>

Original steering values |  Averaged steering values
:-------------------------:|:-------------------------:
<img src="https://github.com/cyberbotics/optima/blob/main/docs/images/steerings_no_avg.png" alt="original steerings" width="400">  |  <img src="https://github.com/cyberbotics/optima/blob/main/docs/images/steerings_avg.png" alt="averaged steerings" width="400">

</div>

Most of the steering values are around zero, as the track consists of more straights than turns. To avoid overfitting during training, 65% of the values around zero are filtered out. The following graphs show the distribution of the steering values before and after the filter.

<div align=center>

Original steering values |  Averaged steering values
:-------------------------:|:-------------------------:
<img src="https://github.com/cyberbotics/optima/blob/main/docs/images/steerings_no_filter.png" alt="original distribution" width="400">  |  <img src="https://github.com/cyberbotics/optima/blob/main/docs/images/steerings_filter.png" alt="filtered distribution" width="400">

</div>

The left and right camera images get an offset on the steering values. This is very important to improve the car's ability to recover when it is too close to the center line or to the edge of the road. To further increase the size of the dataset, horizontally flipped versions of the images are introduced with reversed steering angles.

Finally, since the network must regress on values with different orders of magnitude, the inputs and outputs are normalized with their respective mean and standard deviation. The final dataset contains 51084 images.

## Neural network architecture and training
<img align="right" src="https://github.com/cyberbotics/optima/blob/main/docs/images/CNN_architecture.gif" alt="CNN architecture" width="300">

The Convolutional Neural Network used in the paper is shown in the right figure. It is made of three convolutional layers, all followed by max-pooling layers for the feature extraction part. Two fully connected layers are used for classification at the end of the network.

The same hyper-parameters are used as in the paper, including dropout, Adam learning strategy and MSE loss. The network is trained using the PyTorch framework on a Nvidia GPU. 

The high number of images forces the training to be done in batches of 600 images to avoid saturating the RAM. This is not bad news, as it has be shown that training in mini-batches allows a more robust and quick convergence. The network is trained during 20 epochs. The evolution of the loss is shown below.

<div align=center>

<img src="https://github.com/cyberbotics/optima/blob/main/docs/images/training_loss.png" alt="train loss" width="450">

</div>

## Inference results in simulation
The trained network is tested on a complete unknown track. This testing track in Webots is shown on the following figure.

<div align=center>

<img src="https://github.com/cyberbotics/optima/blob/main/docs/images/autonomous_car_test_track.png" alt="test track" width="700">

</div>

The results are very good. The car is able to use one single front camera to follow the road and keep on the right lane for multiple laps. Despite this, several solutions could be explored to further improve the robustness of the neural network. 

Sometimes the car is a bit disturbed when there are shadows on the road. Increasing the dataset by randomly darkening some parts of the images would improve the training in this sense. 

The number of data involving very narrow curves is low, underfitting the good driving of the car on these curves. This problem could be corrected by collecting more data on more aggressive tracks.

It happens that after a certain number of laps the car goes off the road or changes lane. The addition of offsets on the left and right cameras is already a good way to improve this point. The creation of a "recovery dataset" collected by driving the car by hand containing sequences that put the car back on the right track is also a solution.

Authors of [Teaching Cars To Drive Using Deep Learning — Steering Angle Prediction](https://towardsdatascience.com/teaching-cars-to-drive-using-deep-learning-steering-angle-prediction-5773154608f2) give more detailed implementations of dataset augmentation to gain in robustness. In the scope of this project, having a perfectly driving autonomous car is not mandatory and not the primary goal. The car is capable of driving several laps without leaving the right lane, which is more than enough. The project is more interested in the execution time than in the robustness of the network.