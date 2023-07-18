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
The provided [detailed controller code for FPGA implementation](https://github.com/cyberbotics/optima/wiki/Convolutional-Neural-Network-Inference-On-FPGA#cpu-code-1) outlines three possible controller architectures. Each architecture employs a distinct approach to parallelize the three main operations: Webots rendering, image normalization, and CNN computation. The complete controller code is provided for each architecture.

For this deliverable, we have opted to focus on a single architecture to ensure a fair comparison between the pure CPU integration and the FPGA version. Our goal is to minimize inconsistencies in controller optimization between the FPGA and CPU versions. Achieving parallel execution of the CNN computation alongside other operations on the CPU is not as straightforward as it is when using FPGAs. Implementing such parallelization would introduce additional unfair disadvantages in the comparison. 

Based on the results presented in Deliverable 1, the optimal structure for the FPGA implementation is the one that sequentially executes Webots and image normalization, while performing the CNN computation in parallel. However, achieving the same level of parallelization on the CPU version is not as straightforward. Therefore, we have chosen the following architecture instead:

<div align=center>
<img src="https://github.com/cyberbotics/optima/assets/61198661/249ae35f-c773-4068-823e-f1da2f757609" alt="step parallelization" width="400">
</div>
<br>

The code between `step-begin` and `step-end` is executed in parallel with the Webots simulation step. At the `step-begin` stage, motor commands are sent to Webots, which computes the next position of the car and generates a new camera image. Meanwhile, the controller normalizes the previous image and utilizes the FPGA chips to compute speed and steering values using the neural network. Finally, at `step-end` data is received from Webots, and both threads are re-synchronized.

Furthermore, this architecture enables us to achieve minimal latency between the captured image and the resulting motor commands, maximizing the responsiveness of the system. By using the configuration with non-blocking CNN on FPGA, the latency between image collection and the corresponding motor commands increases to 2 steps. This minimal latency allows for a slight increase in the simulation timestep without causing the car to crash. Consequently, the final ratio is increased, which does not impact the difference between CPU and FPGA as both are improved. However, this adjustment proves beneficial in optimizing the simulation's speed for faster execution.

## Further controller optimization
Image normalization

## Results
_TODO_

## Final discussion - limitations
* fair comparison: config are not always same (remote vs local, multithreading vs not, operation order in controller)