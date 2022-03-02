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

Place and Route steps already give you hints if the compilation will be able to meet timing or not. The logs provide multiple intermediate estimated timing information. They are displayed with four timing measures: WNS, TNS, WHS, THS. WHS and THS stand for Worst Hold Slack and Total Hold Slack. These data are not very interesting in most designs. On the other hand, WNS (Worst Negative Slack) and TNS (Total Negative Slack) are important as they represent the actual timing problems in the design. If a path in the design doesn't meet timing, it has a negative slack. WNS gives the worst path, while TNS sums all paths that don't meet timing. In general, if these values are negative, the design is currently not meeting timing. However, intermediate timing estimates must be taken carefully in account, as they can change a lot between the beginning of the Place step and the end of the Routing. 

The Route step also indicates the congestion of the design. In general, congestion above level 6 (64x64 tiles) indicates that the kernels are too congested and that parallelism might be too high in one or more of them. Once the Place and Route steps are terminated, the disposition of the kernels on the DFE can be visualized in the following folder: `scratch/xilinx_vivado/implementation/VIVADO_DEFAULT/slr_report/`

## Spot timing failures
If the build fails because of timing, the failing paths must be identified. After compilation, the _timingreport_ folder at the root of the build directory contains all details concerning timings. Open the _index.html_ file in a web browser.

The first sections give you a detailed view of failing paths per kernel. These information already give you hints on which kernel may be too congested. 

Further down, in the _Constraints Summary_ section, a detailed view of clocks, memories and streams is given. When timing is not met, the corresponding clock frequency is displayed in red. If the STREAM clock is not meeting timing, it means that one of the kernels could not meet timing with the current clock frequency. If the Memory Controller clock is not meeting timing, it means that the LMEM is working at a too high frequency, and it should be decreased.

## Improve timing closure
### Clock frequencies
The frequencies of the kernel stream and of the LMEM can be adapted in function of the timing report. In the manager the following commands allow to adapt the frequence of the desired clock.
``` java
// LMEM Memory Controller (default: 272.5MHz)
LMemGlobalConfig lmemConfig = getLMemGlobalConfig();
lmemConfig.setMcpFrequency(float frequency);

//Kernel Stream (default: 100 MHz)
setDefaultStreamClockFrequency(float frequency);
```
### Super Logic Regions
By default, the compiler is trying to assign kernels to the same SLR first. There are 3 regions on a Jumax DFE. This can lead to high congestion. The kernels can be assigned to given SLR using the API in the manager.
```java
// SLRs are designated by the letters a, b and c.
assignToNamedRegion(kernel_block, getSlrOfDimm('a'));
```

### Build strategies
By default, the compiler is using the VIVADO_DEFAULT strategy for placing and routing of components. While this strategy is sufficient for most of the designs, some complex ones could be optimized further.
Multiple different strategies can be run in parallel with the following commands in the main function of the manager.
```java
import com.maxeler.platform.max5.manager.ImplementationStrategy;
main(){
  [...]
  buildConfig.setParallelism(3);
  buildConfig.setImplementationStrategies(ImplementationStrategy.VIVADO_DEFAULT, ImplementationStrategy.MAXELER1,ImplementationStrategy.MAXELER2);
  [...]
}
```

The list of available strategies can be found in `/opt/Software/maxeler/maxcompiler-2018.3.1/docs/Max5Platform-API/com/maxeler/platform/max5/manager/ImplementationStrategy.html` on Jumax.

## General known bugs
* Fast memories of size 2^15 bits may output wrong values when running on DFE (which is not the case in simulation mode)
* If fast memories mapped to the CPU are duplicated because they are accessed more than 2 times at each kernel tick, the SLiC API is confused and can't set values when running the DFE from the CPU with the respective actions.
* At high clock stream frequency, the compiler indicates that timing is met, but the result is completely wrong in output. The compiler seems to be optimistic sometimes and timing is actually not met at runtime.