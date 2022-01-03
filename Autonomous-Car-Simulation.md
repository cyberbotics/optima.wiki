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

The autonomous car that calculates its speed and steering from a front camera makes an interesting basis for a simulation comparison implementation on CPU and FPGA. The neural network is less complex than in the other papers but still interesting in terms of number of operations. In addition, car simulation is a more and more popular domain on Webots. Moreover, this is a very illustrative example of the capabilities of neural networks on an everyday application.

## Trajectory planning and dataset collection
The authors of the paper do not give access to their dataset. Furthermore, their research were focused on the Udacity car simulator, which is not the case of this project, centered on Webots. Therefore, the first step consists in collecting a ground truth dataset and training it on the network described by the paper.

The network takes an RGB image of size 80x320 as input and has 2 values as output: the corresponding steering and speed applied to the car. The collection of the dataset associates the inputs and the corresponding outputs. To perform this collection, the car must be driven accurately and consistently on a track.

<div align=center>

<img src="https://github.com/cyberbotics/optima/blob/main/docs/images/in_CNN_out.png" alt="in and out" width="600">

</div>

The global idea is to create a training track in Webots with Road objects and use a script to compute the speed and steering to apply to the car at each timestep. This process is called trajectory planning.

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

* From the angles, the curvature of the track is calculated at each point. Authors from [Trajectory Planning for a Four-Wheel-Steering Vehicle](https://personal.ntu.edu.sg/edwwang/confpapers/wdwicar01.pdf) compute the maximal safe speed for a car given the road friction and the curvature:

    <div align=center>

    <img src="https://github.com/cyberbotics/optima/blob/main/docs/images/velocity_formula.png" alt="velocity formula" width="100">

    </div>

     Each segment between waypoints gets an associated speed. This list is saved to another text file.

    <div align=center>

    <img src="" alt="velocity profile" width="300">

    </div>

* The car is controlled in a complete open loop, i.e. it has no feedback at runtime. This means that the time spent between each waypoint must be known precisely to avoid any drift in time. In addition, the car is controlled in speed. Using the acceleration of the car and the speed calculated at each segment, the exact time spent between each waypoint is known. The time codes are stored in a text file and will be used by the controller as information to know when to switch to the next speed and heading values.

### Dataset collection
Show training circuit with realistic environment around to make a varié dataset. Use time, angle and speed files to drive car on circuit.  Car driven in speed and steering computed with P controller. All of this is done with the car controller. Timestep of world and cameras. Collection of data with front cameras (left, center , right) + real speed and steering.

### Dataset processing
averaging steering values because very rough. Each image gets a corresponding steering and speed output. Left and right camera images get an offset on steering values. Data is augmented using image flipping and opposite steering angle.

## Neural network architecture and training
CNN architecture from paper, list hyper-parameters, training with pytorch on Nvidia GPU. Training process (batches) and epochs. Evolution of loss (show graph).

## Inference in simulation
Show test circuit never seen before. Car is able to use single centered front camera to follow the road and keep on right lane. Ideas of improvement -> augmented dataset to be more robust against shadows, sharper turns are not highly represented in training dataset making it hard for the car to turn on sharp turns. Dataset dedicated to the recovery. Cite paper which gives ideas to augment dataset and be more robust.