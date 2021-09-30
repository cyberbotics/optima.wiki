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

## Build and Run
2 differents ways
Remark on data size
Makefile problem

## Resulting files 

To build and run applications for DFE in MaxIDE, MaxCompiler is used.