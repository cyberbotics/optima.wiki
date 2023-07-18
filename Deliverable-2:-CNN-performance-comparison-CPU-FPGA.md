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
In the current setup, we can anticipate the expected results based on the nature of the operations involved. Since both parallel operations re-synchronize at the end of each loop, the operation with the longest duration becomes the bottleneck.

With the recent improvements made to Webots rendering, thanks to GPU acceleration and an accelerated TCP interface, its execution speed has significantly increased. Consequently, the sequential computation of image normalization and neural network inference becomes the longest part of the process. However, there is potential for further optimization in image normalization, particularly in the initial version of the controller where multithreading is not utilized.

To address this, we can use OpenMP to normalize multiple pixels simultaneously.

``` cpp
omp_set_num_threads(8);
#pragma omp parallel for
  for (int i = 0; i < inputSize; i++) {
    int segment = (i / (inputSize / 3));
    int idx = 4 * ((floor((i - segment * (inputSize / 3)) / 320)) * 320 + (i - segment * (inputSize / 3)) % 320) + (2 - segment);
    float pxValue = inputChar[idx];
    float mean, std;
    
    // Different mean and std between channels
    if (segment == 0) {
      mean = INPUT_MEANS[0];
      std = INPUT_STDS[0];
    } else if (segment == 1) {
      mean = INPUT_MEANS[1];
      std = INPUT_STDS[1];
    } else {
      mean = INPUT_MEANS[2];
      std = INPUT_STDS[2];
    }

    inputFixed[i] = float_to_fixedpt((pxValue - mean) / std);
}
```

The final optimized versions of the controllers for CPU and FPGA can be found at the following locations:

* [CPU Version](https://github.com/cyberbotics/optima/blob/main/CNN-autonomous-car/controllers/CNN_autonomous_car_cpu_fixed/CNN_autonomous_car_cpu_fixed.cpp)
* [FPGA Version](https://github.com/cyberbotics/optima/blob/main/CNN-autonomous-car/controllers/CNN_autonomous_car_fpga_optimized/CNN_autonomous_car_fpga_optimized.cpp)

The simulation timestep can be increased up to 38 millisecond and the car is still correctly driving on the track.

## Results
In the initial deliverable, the following results were obtained:

<div align="center">

<table>
    <thead>
        <tr>
            <th>Device</th>            
            <th>CNN inference</th>
            <th>Webots rendering</th>
            <th>Image normalization</th>
            <th>One step execution time</th>
            <th>Sim speed</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>CPU</td>            
            <td>27.6ms</td>
            <td>22.8ms</td>
            <td>1.7ms</td>
            <td>29.3ms</td>
            <td>1.02x</td>
        </tr>        
        <tr>
            <td>FPGA</td>
            <td>5.5ms</td>
            <td>22.8ms</td>
            <td>1.7ms</td>
            <td>22.8ms</td>
            <td>1.29x</td>
        </tr>
    </tbody>
</table>

</div>

After implementing the optimization steps discussed earlier, the new measured results are as follows:

<div align="center">

<table>
    <thead>
        <tr>
            <th>Device</th>            
            <th>CNN inference</th>
            <th>Webots rendering</th>
            <th>Image normalization</th>
            <th>One step execution time</th>
            <th>Sim speed</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>CPU</td>            
            <td>17.3ms</td>
            <td>2.1ms</td>
            <td>0.3ms</td>
            <td>17.9ms</td>
            <td>2.11x</td>
        </tr>        
        <tr>
            <td>FPGA</td>
            <td>4.8ms</td>
            <td>2.1ms</td>
            <td>0.3ms</td>
            <td>5.3ms</td>
            <td>7.16x</td>
        </tr>
    </tbody>
</table>

</div>

In the initial measurements, the CPU version showed a CNN inference time of 27.6ms, which was significantly reduced to 17.3ms after optimizations. This is a clear benefit of the performance upgrade of the `jumax-cpu` processor, making the inference process faster and more efficient. The Webots rendering time was reduced from 22.8ms to 2.1ms, showcasing the benefits of GPU acceleration and an accelerated TCP interface. The image normalization time was also optimized, decreasing from 1.7ms to 0.3ms. Overall, these improvements led to a reduced one-step execution time of 17.9ms, compared to the original 29.3ms. The simulation speed for the CPU version increased from 1.02x to 2.11x, more than doubling the previous performance.

Similarly, the FPGA version saw enhancements in performance. The CNN inference time improved from 5.5ms to 4.8ms, also benefiting from the `jumax-cpu` CPU upgrade. The Webots rendering and image normalization times also dropped at 2.1ms and 0.3ms, respectively. The one-step execution time therefore decreased from 22.8ms to 5.3ms. Consequently, the simulation speed for the FPGA version increased from 1.29x to 7.16x, representing a substantial performance boost.

One important observation to note is that the sum of CNN inference and image normalization times does not precisely match the step duration. This difference is due to the overhead introduced by the `step-begin` and `step-end` functions. These functions involve information transfer between Webots and the controller over the TCP interface, which is not completely parallelized. Consequently, a small overhead of approximately 0.2 to 0.3ms should be taken into account when considering the overall step duration.

Overall, the FPGA simulation runs 3.4 times faster than the CPU one.

## Final discussion - limitations
The obtained results should be discussed within the context of the specific application of robot simulation and the neural network architecture utilized, as well as the limitations of the comparison between CPU and FPGA implementations.

Firstly, it is essential to acknowledge that the results are specific to the given application and the chosen neural network architecture. The network used in this study might be relatively small, and as a result, the FPGA implementation may not fully exploit the potential benefits of utilizing multiple FPGAs or taking full advantage of the 8 DFEs available on Jumax. For larger and more complex neural networks, the FPGA implementation could potentially provide even greater advantages over the CPU implementation.

In addition, this complete project is focused on one specific robot simulation example. However, other robot controllers involving complex and parallel operations may benefit from the same or even greater improvement with FPGA implementation. One example could be some optimization algorithm or anything similar that needs multiple sequential simulation to be run to collect some big amount of data. The acceleration of their controller or even the parallelization of multiple instances with concurrent controllers could also benefit from the FPGA parallel architecture.

Furthermore, it is crucial to address the potential unfair comparison between the CPU and FPGA implementations. One significant distinction is the utilization of remote FPGAs in the FPGA implementation, compared to the local execution of the CPU implementation. This difference introduces additional network latency and communication overhead in the FPGA setup, which can impact the overall performance comparison.<br>
Moreover, it is worth noting that the specific configuration (detailed in previous sections, but not used for the results presented here), where the CNN inference runs in parallel with image normalization and Webots rendering, can potentially increase the performance gap between the CPU and FPGA implementations. However, achieving this level of parallelization on the CPU implementation requires extensive effort, as every operation needs to be multithreaded on the same device. In contrast, the FPGA implementation benefits from the separate devices (DFEs) where the CNN can easily run, while other operations are performed on the CPU. This inherent advantage in the FPGA architecture allows for more straightforward parallelization and efficient allocation of tasks.

Considering these factors, it is essential to acknowledge the complexities and challenges involved in achieving similar levels of parallelization and optimization in the CPU implementation. While the FPGA implementation demonstrates notable advantages, it is important to interpret the results within the context of the architectural differences and the associated implementation efforts required for each platform.