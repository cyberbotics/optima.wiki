## Goal
Now that the [results of executing the forward propagation on CPU](https://github.com/cyberbotics/optima/wiki/Forward-Propagation-on-CPU:-Tests-and-Results) for a simple net are known, the forward propagation is implemented on Maxeler DFEs to compare the execution time.

This page explains the basic elements of the FPGA application. To understand further optimization steps and the final architecture, head to [Forward Propagation on DFE: Results and Optimization](https://github.com/cyberbotics/optima/wiki/Forward-Propagation-on-DFE:-Results-and-Optimization).

## Kernels
As seen in the [Basics of DFE Applications](https://github.com/cyberbotics/optima/wiki/Basics-of-DFE-Applications#programming-a-dfe-application) chapter, a Maxeler FPGA application is made of kernel blocks. In the case of deep learning inference, one block can represent one layer of the network. 

So each kernel should apply the following operations: take inputs of dimension equal to the layer input size, perform a dot product between each input and all weights of the layer, sum the bias values and apply the activation function. Outputs are the synaptic weights and the activations with a dimension equal to the output size of the layer.

<div align=center>
 <img src="https://github.com/cyberbotics/optima/blob/main/docs/images/SchemaKernelBasic.png" alt="Kernel operations" width="400"/><br>
Basic schema of operations that need to be performed in the kernel of a specific layer.

</div>
<br>
The name of the kernel is FLinearLayerKernel.maxj and can be found [here](). ADD LINK !!!

## Manager

## CPU