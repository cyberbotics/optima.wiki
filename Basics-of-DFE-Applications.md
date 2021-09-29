## What are DFEs 
DFEs (DataFlow Engines) are processing systems developed by [Maxeler](https://www.maxeler.com) and allow accelerated execution of CPU programs. They are based on FPGAs (Field Programmable Gate Arrays) and allow [Dataflow Computing](https://www.maxeler.com/technology/dataflow-computing/). In opposition to CPU control flow computing, where instructions of the program are more or less sequentially executed, dataflow computing allows to parallelize operations on big data. DFEs are composed of thousands of dataflow cores that can be re-programmed for each application to allow the biggest optimization possible. DFEs cores are very simple and each of them executes a very simple operation, but programming an application in space instead of in control is also really more complex. Hopefully Maxeler provides a set of [tools](https://www.maxeler.com/products/software/maxcompiler/) to make it really easier. 

## DFE Architecture
There are 4 main elements to understand the architecture of applications running on DFEs.

### MaxCompiler
MaxCompiler allows to compile [.maxj files](https://github.com/cyberbotics/optima/wiki/Basics-of-DFE-Applications#components-of-a-dfe-application)

### .max files
### MaxelerOS
### SLiC


## Components of a DFE application

DFE applications are made of kernels, a manager and a CPU code.

Multiple Kernels: define functions to run on DFE → use DFE variables and structure
1 Manager : define kernels and connect CPU to kernels

MaxCompiler : compiles Kernels and Manager → into software functions from each SliC interface which are put in the .max files. These interfaces can be called from CPU program to run a given func (SliC skins interface).

MaxelerOS is responsible to make the link between CPU and DFE with compiled max files from kernels and manager (load, execute, unload).

Sliccompile allows to call max files from any supported language by generating SliC skins. It creates all needed classes / functions /script files to call our kernel functions from matlab, python, etc. A simutils folder is created to make the link to max files.

To start creating DFE applications, you can start MaxIDE on Jumax using this page: [Start MaxIDE](https://github.com/cyberbotics/optima/wiki/Start-MaxIDE)

