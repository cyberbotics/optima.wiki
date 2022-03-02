This page lists a series of tips for monitoring the various stages of compilation of DFE applications, spotting timing problems and improving the parts that prevent a successful compilation. 

## Supervise compilation steps
The console of MaxIDE shows the different steps of on-going compilations. Unfortunately, some of them (synthesis, placing and routing) take several hours and no additional details are given. These steps still register logs, which can be visualized.

The best way to access these logs is via the sftp protocol in the file manager. 
* Open the file manager.
* In the left panel, click on _Other Locations_.
* At the bottom of the window, in the _Connect to Server_ field, type `sftp://jumax-cpu/` and _Connect_.

You now have access to the file system of Jumax. Go to your personal home directory which should be located in `mnt/beegfs/jusers/username1/jumax/`.

Navigate to your MaxIDE workspace and open the current compilation folder in `workspace/my-project-DFE/builds/my-build-folder/maxfile-name/`. From this location you can now open three important log files:
* **Synthesis**: `scratch/xilinx_vivado/synth/runSynth.log`. This step is converting VHDL files into logic elements.
* **Place**: `scratch/xilinx_vivado/implementation/VIVADO_DEFAULT/xilinx_vivado/runPlace.log`. This step is placing logic elements on the FPGA.
* **Route**: `scratch/xilinx_vivado/implementation/VIVADO_DEFAULT/xilinx_vivado/runRoute.log`. This step is connecting logic blocks with programmable wires on the FPGA.

Place and Route steps already give you hints if the compilation will be able to meet timing or not. The logs provide multiple intermediate estimated timing information. They are displayed with four timing measures: WNS, TNS, WHS, THS. WHS and THS stand for Worst Hold Slack and Total Hold Slack. These data are not very interesting in most the designs. On the other hand, WNS (Worst Negative Slack) and TNS (Total Negative Slack) are important as they represent the actual timing problems in the design. If a path in the design doesn't meet timing, it has a negative slack. WNS gives the worst path, while TNS sums all paths that don't meet timing. In general, if one of these values is negative, the design is currently not meeting timing. However, intermediate timing estimates must be taken carefully in account, as they can change a lot between the beginning of the Place step and the end of the Routing. 

The Route step also indicates the congestion of the design. In general, congestion above level 6 (64x64 tiles) indicates that the kernels are too congested and that parallelism might be too high in one or more of them. Once the Place and Route steps are terminated, the disposition of the kernel on the DFE can be visualized in the following folder: `scratch/xilinx_vivado/implementation/VIVADO_DEFAULT/slr_report/`

## Spot timing failures
Timing report folder

## Improve timing closure
SLR, set freq (stream, LMEM), multiple build strategies with parallelism.

## General known bugs
2^15 memories, mapped memory duplicated.