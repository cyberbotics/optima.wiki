The following sections explain how to open a Maxeler project on Jumax, the location of important files, how to build it and run it on a DataFlow Engine.

## Import a project
Maxeler provides a lot of example and exercise projects on Jumax. We will see how to load an existing simple project.

* At the start of MaxIDE, you have to give a workspace directory. This directory will contain all your projects.
* Once done, you can import a project from the Menu bar using _File_>_Import..._
* Then select _General_>_Existing Projects into Workspace_ and click on _Next >_.
* Then _Browse_ a root directory: The projects are located in `/opt/Software/maxeler/maxcompiler-2018.3.1/examples/`. For now select the `./maxcompiler-tutorial/examples/` directory and click on _Validate_.
* MaxIDE will list all the projects from the folder. Click on _Deselect All_ and re-select only the _Tutorial-chap04-example02-simplekernel_ project. Be sure to select the CPU **and** the DFE one.
* Tick the _copy projects into workspace_ box to copy them and allow editing.

Now that the projects are imported, you can open the important files, namely the CPU application, the kernel and the manager.
* The location of the CPU code is `/Tutorial-chap04-example02-simplekernel-CPU/src/simplekernel/SimpleCpuCode.c`
* The location of the kernel code is `/Tutorial-chap04-example02-simplekernel-DFE/src/simple/SimpleKernel.maxj`
* The location of the manager code is `/Tutorial-chap04-example02-simplekernel-DFE/src/simple/SimpleMAX5CManager.maxj`

This application is creating an array of size 1024 and computing the result of x*x+x operation on each element in the DFE by calling the Simple function defined in the kernel. See also that _Simple.h_ (header of the corresponding .max file) and _MaxSLiCInterface.h_ are linked to the C code.

## Build and Run
To run this application, the DFE part must first be built. There is 2 ways to do it. It can be built for simulation or for hardware DFE. Here are the main differences:
* Simulation: Building for simulation is very fast. It allows to test if our kernel and manager implementations work well. But it runs much slower than real hardware DFE, so it should be tested with small data.
* Hardware DFE: Building for DFE is **very** slow. The simple kernel program can take up to 2 hours to build. This is why it is important to first test the program in simulation. But running on DFE is very fast, and it should be done on big data to see a clear difference with CPU execution.

2 differents ways
Remark on data size
Makefile problem

## Resulting files 

To build and run applications for DFE in MaxIDE, MaxCompiler is used.