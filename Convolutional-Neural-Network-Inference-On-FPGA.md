## Goal
Implement the neural network computation on FPGA to accelerate controller.

## Structure
### Manager
Show the detailed diagram of the kernels forming the neural network and describe it. Explain presence of Transpose layers.

### Convolution kernel
Show the detailed diagram of the kernel and describe it. Explain order of operations with 'layer' diagram + choice of structure (no memory duplication mandatory because of fully streaming architecture with no LMEM writing).

### Max-pooling kernel
Show the detailed diagram of the kernel and describe it.

### Linear Layer kernel
Show the detailed diagram of the kernel and describe it. Explain what has changed from MLP toy example.

### Large Memory
Weights must be kept on board between runs to avoid loading time at each step. Use of LMEM.

### CPU code
Simulation code with LMEM loading, bias memory mapping, and DFE computation.

## Optimization
### Convolution kernel
Explain how dot products are parallelized. 

### Transpose kernel
Explain why it becomes important when parallelizing.

### Linear Layer kernel
Show the detailed diagram of the kernel and describe it. Simply multiple dot products

## Results