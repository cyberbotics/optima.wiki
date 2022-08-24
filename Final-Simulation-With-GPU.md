## Goal
This page shows the results obtained on the car simulation after installing a GPU on the jumax-build machine. The procedure to run the simulation on jumaxbuild1, and the remote controller on jumax-cpu is also detailed. This configuration allows to run Webots with GPU acceleration while the controller can run the computationally intensive convolutional neural network on FPGA.

## Run the car simulation with remote controller
1. [Connect to jumaxbuild1 through SSH](https://github.com/cyberbotics/optima/wiki/Access-Jumax).
2. [Compile Webots from sources](https://github.com/cyberbotics/optima/wiki/Compile-Webots-on-Jumax) (master branch). Be sure to compile the generic resources (which include the driver library) correctly so that the following steps can be performed without problems.
3. [Start Webots with GUI](https://github.com/cyberbotics/optima/wiki/Start-Webots).
4. Open [autonomous_car_test.wbt](https://github.com/cyberbotics/optima/blob/main/CNN-autonomous-car/worlds/autonomous_car_test.wbt).
5. Select the `<extern>` controller for the car. This way the controller running remotely on jumax-cpu will be able to connect to the instance of Webots.
6. In a new terminal, [connect to jumax-cpu through SSH](https://github.com/cyberbotics/optima/wiki/Access-Jumax).
7. Browse to the location of the FPGA controller:
    ```
    cd optima/CNN-autonomous-car/controllers/CNN_autonomous_car_fpga
    ```
8. Add the libController library to `LD_LIBRARY_PATH` with
    ```
    export LD_LIBRARY_PATH=${WEBOTS_HOME}/lib/controller${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}
    ```
9. In general, custom libraries should be added to a `runtime.ini` file. In the case of extern controllers, they should be added to `LD_LIBRARY_PATH`:
    ```
    export LD_LIBRARY_PATH=$PWD/../../libraries/cnn_dfe/lib/MAX5C/${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}
    ```
10. Now that the controller has access to all the libraries, it just needs to know where to find the Webots instance. To do this, the `WEBOTS_CONTROLLER_URL` parameter must be defined. The IP address of jumaxbuild1 is `192.168.17.100`:
    ```
    export WEBOTS_CONTROLLER_URL=tcp://192.168.17.100:1234
    ```
11. You can now start the controller in mode 2:
    ```
    ./CNN_autonomous_car_fpga 2
    ```
12. Once the weights are loaded on the FPGA, the simulation should be able to run at a ratio of 4 to 5 in fast mode.

## Results