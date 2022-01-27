[Run DFE Applications with MaxIDE](https://github.com/cyberbotics/optima/wiki/Run-DFE-Applications-With-MaxIDE) explains how to use MaxIDE to create accelerated functions. In a further step, one may want to combine the C/C++ code of the DFE project with the controller code of a Webots robot.

This page explains the workflow to include .max files and DFE SLiC functions in a Webots controller.

### Build shared library
The first step consists in building a shared library from the DFE project.

<img align="right" src="https://github.com/cyberbotics/optima/blob/main/docs/images/my_library_maxide.png" alt="shared lib folder" width="280">

* First, duplicate the CPU folder (the one named your-project-name-CPU) in the left panel of MaxIDE. Name it according to the desired library name.
* Delete the `src` folder.
* Select the .max files to be compiled in the library by right-clicking on the _my\_library_ directory in the left pane and click on Manage MaxFiles, as shown in [Select .max files for CPU execution](https://github.com/cyberbotics/optima/wiki/Run-DFE-Applications-With-MaxIDE#select-max-files-for-cpu-execution). Be sure to select the DFE files and not the SIM files.
* Open the Makefile and choose a name for the shared library on line 14: `EXE := library_name`
* Edit line 15 to correctly generate the .so file (parenthesis are missing around EXE): <br> `SONAME := lib$(shell echo $(EXE) | tr '[:upper:]' '[:lower:]').so`
* Open a terminal, go to the library directory and build the shared library.
    ``` console
    cd your_workspace_path/my_library
    make create_so
    ```
* The _my_library_ directory now contains all necessary files.

### Copy to Webots project
* Create a _libraries_ folder at the root of the Webots project (at the same level as the _worlds_ or _controllers_ folders).
* Copy the _my_library_ folder you created in the last section.

### Modify controller Makefile

### Create runtime.ini

### Add max CPU code to controller code and build