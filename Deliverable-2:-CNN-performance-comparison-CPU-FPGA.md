## Goal
The initial findings in [Deliverable 1](https://github.com/cyberbotics/optima/wiki/Deliverable-1:-CNN-Performance-Comparison-CPU-%7C-FPGA) demonstrated a potential theoretical enhancement in simulation speed by utilizing an FPGA instead of a CPU for the controller execution in a simulated autonomous car. However, due to the absence of a GPU on Jumax, we were unable to fully observe these results.

One significant issue we encountered was the slow rendering time of Webots, which became a bottleneck in the controller execution process. As a result, it obscured the true potential of achieving the best possible performance.

To address these limitations and achieve practical results that align closely with the theoretical ones, we have implemented further optimization steps and made specific configuration choices following the installation of a GPU. The aim is to maximize the simulation speed and obtain outcomes that mirror the earlier theoretical improvements.

This page details step-by-step new installations, configuration adpatations and choices, optimizations and results obtained.

## GPU
The installation of the GPU on the `jumaxbuild1` machine was the obvious first step in the optimization process. It was undertaken by the people at the Jülich Supercomputer Center in order to address the bad rendering performance of Webots. By introducing a standard GPU, specifically the RTX 3060, we aimed to significantly accelerate the camera rendering process, thereby allowing the Neural network of the controller to become the true bottleneck and fully unlock its potential.

As a result of this installation, the rendering time in Webots was effectively reduced from approximately 22ms (see [Results obtained on Jumax](https://github.com/cyberbotics/optima/wiki/Deliverable-1:-CNN-Performance-Comparison-CPU-%7C-FPGA#results-obtained-on-jumax)) to just around 1ms. This substantial reduction in rendering time allows for a much faster and smoother execution of the controller.

Webots runs on `jumaxbuild1`, while the neural network controller utilizes FPGAs on jumax-cpu. This setup maximizes performance by using the GPU for faster rendering in Webots and making the most of the FPGAs for efficient execution of the neural network controller. This forces the usage of the [extern controller feature](https://cyberbotics.com/doc/guide/running-extern-robot-controllers#launcher) of Webots, allowing robot controllers to be executed on a different machine than the simulator.

## `webots-controller` launcher

The configuration involving two machines necessitates the use of an external controller, which establishes a TCP connection to Webots. To facilitate this setup, specific environment variables must be specified on jumax-cpu. These variables define the path to the controller library and provide information about the remote machine, such as its IP address, the protocol to use, the port number of the Webots instance, and the name of the robot to connect to.

In previous versions of Webots, configuring these variables manually was a complicated and time-consuming process. To simplify this setup, we have developed a launcher that automatically defines all the necessary environment variables based on the provided parameters and controller type. This launcher significantly simplifies the configuration process and makes the integration of the external controller with Webots much more efficient.

The launcher is called `webots-controller` and its full documentation can be found [here](https://cyberbotics.com/doc/guide/running-extern-robot-controllers#launcher).

With the current setup, Webots can be [initiated in headless mode](https://github.com/cyberbotics/optima/wiki/Start-Webots) on `jumaxbuild1`, while the `webots-controller` launcher can be utilized on `jumax-cpu` to execute the [autonomous car controller](https://github.com/cyberbotics/optima/blob/main/CNN-autonomous-car/controllers/CNN_autonomous_car_fpga/CNN_autonomous_car_fpga.cpp). The communication between the controller and the simulation occurs seamlessly via TCP, enabling the transfer of information such as sensor values and motor commands.

## `jumax-cpu` - `jumaxbuild1` interface
During each simulation timestep, Webots renders the camera image and transmits it to the controller. Meanwhile, the controller computes motor commands, which are then transferred to Webots to simulate the subsequent step. More information about the controller architecture can be found in [the upcoming section](#controller-structure) and in the [detailed controller code for the FPGA implementation](https://github.com/cyberbotics/optima/wiki/Convolutional-Neural-Network-Inference-On-FPGA#cpu-code-1).

The image size is 320 x 80 x 3, with each pixel represented by floating-point values encoded over 4 Bytes. Consequently, the size of the transferred images is approximately 307 kB. Maintaining a fast connection between the two machines is crucial to avoid any delays that might create new performance bottlenecks. Initially, the Ethernet connection was limited to less than 1 Gbit/s, resulting in a latency exceeding 5 milliseconds. Webots' rendering and physics computation take about 1 to 2 ms, while the neural network requires around 5 ms. Therefore, over 3 to 4 milliseconds, the overall Webots time becomes bigger than the controller one, which means the connection is too slow and should be improved.

To address this issue, the team at the Supercomputer Center implemented and configured a new 100 Gbit/s interface, significantly reducing latency to below a millisecond (including the initial offset). This upgrade eliminated the connection bottleneck.

Moreover, efforts were made to enhance the CPU performance of `jumaxbuild1` and `jumax-cpu` during the process of reducing interface latency. This improvement positively affected the execution of the entire project's code, including the FPGA interface and neural network computations. As a result, the subsequent sections' results are slightly superior to those presented in the initial deliverable.

<div align=center>
<img src="https://github.com/cyberbotics/optima/assets/61198661/8832666b-c4cd-42cd-9c37-71d74c4d0e04" alt="jumax-connection" width="600">
</div>


## Controller structure
as already detailed, there are three possible controller architecture possible. To be as fair as possible we chose the one that is possible in both. We want to limit as much as possible difference in controller optimization between the FPGA and CPU version. So we choose this architecture:

FIGURE OF CONTROLLER ARCHITECTURE 

Also this allows to get as low latency as possible between the image captured and the resulting motor commands to apply. If we use the config with non blocking CNN on FPGA, the latency is increased to 2 steps. This allows to increase a little the timestep of the simulation without crashing the car. The final ratio is therefore increased, which doesn't impact the difference between CPU and FPGA because they are both improved, but can be useful to get the simulation to run as fast as possible.

## Controller optimization choice
_TODO_

## Results
_TODO_

## Final discussion - limitations
* fair comparison: config are not always same (remote vs local, multithreading vs not, operation order in controller)