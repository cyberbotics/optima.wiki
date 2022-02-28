[Convolutional Neural Network Inference On CPU](/cyberbotics/optima/wiki/Convolutional-Neural-Network-Inference-On-CPU) and [Convolutional Neural Network Inference On FPGA](/cyberbotics/optima/wiki/Convolutional-Neural-Network-Inference-On-FPGA) describe the structure and the results obtained with the two different implementation of the CNN inference. This page is reusing these results for comparison.

First, it is important to understand how Webots handles the execution of controllers. In a classical controller loop, the step function allows to send new parameters to sensors and actuators, perform one simulation step and get new sensors values. Then, the controller code is executed sequentially. The timestep variable defines the amount of time to simulate at each step. In synchronous and reproducible mode, Webots waits for the controller to finish its computation before simulating a new step. The speed ratio of the simulation (simulated time over real time) can be precisely predicted in function of the timestep and the execution time of the controller. For example, if the timestep is set to 32ms and the execution of one controller loop takes 1.6ms, the simulation runs 20 times faster. 

In this project, the execution time is the central result, making the optimization of the controller loop particularly important. As seen in the respective pages, the rendering part can be quiet slow. This becomes a true problem if the controller is slow too. In this case, the sequential execution of the two processes can cause the simulation speed ratio to drop considerably. This problem has been addressed by splitting the step function in two parts to perform the Webots update in parallel with the controller execution.

The CNN inference on CPU is slower than the rendering, even on a machine without GPU like Jumax. The parallelization of both process is making the CNN the only bottleneck of the simulation.

As seen on the FPGA page, two additional optimizations of the controller loop are possible thanks to the non-blocking execution on the FPGA chip. The Webots rendering and the image normalization can be executed sequentially, while the CNN inference is computed in parallel. This becomes particularly interesting when the rendering is accelerated by a GPU. In this case, the rendering time added to the normalization time is still smaller than the CNN inference, making it the only bottleneck.

The following results are not actually observed on Jumax. The CNN inference time, as well as the normalization time, are measured on Jumax but the rendering part is not real. The optimization on FPGA is focused on CNN inference, and the very slow rendering of Webots completely masks the performance gain obtained. This is why, the results are a prediction of that could be achieved if a GPU was available on Jumax. The results are not real, but can still be accurately predicted based on the previous statements and results obtained on a local machine with GPU.

### Results obtained on Jumax
<div align="center">

<table>
    <thead>
        <tr>
            <th>Device</th>            
            <th>CNN inference</th>
            <th>Webots rendering</th>
            <th>Image normalization</th>
            <th>Best loop execution time</th>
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


### Predicted results with GPU on Jumax
<div align="center">

<table>
    <thead>
        <tr>
            <th>Device</th>            
            <th>CNN inference</th>
            <th>Webots rendering</th>
            <th>Image normalization</th>
            <th>Best loop execution time</th>
            <th>Sim speed</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>CPU</td>            
            <td>27.6ms</td>
            <td>1ms</td>
            <td>1.7ms</td>
            <td>29.3ms</td>
            <td>1.02x</td>
        </tr>        
        <tr>
            <td>FPGA</td>
            <td>5.5ms</td>
            <td>1ms</td>
            <td>1.7ms</td>
            <td>5.5ms</td>
            <td>5.45x</td>
        </tr>
    </tbody>
</table>

</div>

### Comparison of simulation speed ratio between CPU and FPGA with and without GPU
<div align=center>

<img src="https://github.com/cyberbotics/optima/blob/main/docs/images/fpga_cpu_compare.png" alt="graph comparison fpga and cpu" width="500">

</div>

The above tables and graph show the importance of the GPU. Without GPU, the gain achieved on FPGA is masked by the camera rendering. The final result is a gain of 5.01 in the CNN inference computation, which translates to a gain of 5.34 in simulation speed.