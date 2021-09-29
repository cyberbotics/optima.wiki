DFE applications are made of kernels, a manager and a CPU code.

Multiple Kernels: define functions to run on DFE → use DFE variables and structure
1 Manager : define kernels and connect CPU to kernels

MaxCompiler : compiles Kernels and Manager → into software functions from each SliC interface which are put in the .max files. These interfaces can be called from CPU program to run a given func (SliC skins interface).

MaxelerOS is responsible to make the link between CPU and DFE with compiled max files from kernels and manager (load, execute, unload).

Sliccompile allows to call max files from any supported language by generating SliC skins. It creates all needed classes / functions /script files to call our kernel functions from matlab, python, etc. A simutils folder is created to make the link to max files.

To start creating DFE applications, you can start MaxIDE on Jumax using this page: [Start MaxIDE](https://github.com/cyberbotics/optima/wiki/Start-MaxIDE)