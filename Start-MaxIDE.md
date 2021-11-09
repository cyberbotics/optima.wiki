MaxIDE is the [Maxeler](https://www.maxeler.com) development environment. It is based on the [Eclipse](https://www.eclipse.org/ide/) platform. It allows to easily program DFE applications, build and run them.

To start MaxIDE a few modules are necessary:
* GCC
* vivado/2017.4
* maxcompiler/2018.3.1
* maxide/2.0

They can be loaded using the following command: `module load GCC vivado/2017.4 vivado/2020.1 maxcompiler/2020.2 maxide/2.0` on the jumax machine. Note that vivado needs to first be loaded in version 2017 and then in 2020. If 2017 version is omitted, the loading will return an error.

These are essential modules so it is recommended to load them at the start of a session by adding the following line to the `~/.bash_profile` file: `module load GCC vivado/2017.4 vivado/2020.1 maxcompiler/2020.2 maxide/2.0`.<br> 
**WARNING**: GCC module loading may have already been added at step 6 of the following tutorial: [Compile Webots on Jumax](https://github.com/cyberbotics/optima/wiki/Compile-Webots-on-Jumax) 

Finally to launch MaxIDE, execute `maxide` on the jumax machine.

For more information on how a DFE application should be programmed, see the following page: [Basics of DFE Applications](https://github.com/cyberbotics/optima/wiki/Basics-of-DFE-Applications)<br> 
For more information on how to build and run an accelerated application using MaxCompiler on MaxIDE, see the following page: [Compile with MaxCompiler](https://github.com/cyberbotics/optima/wiki/Compile-with-MaxCompiler)