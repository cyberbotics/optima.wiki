## C++ forward propagation test file
Thanks to the [deep learning framework](https://github.com/cyberbotics/optima/wiki/Creation-of-a-Deep-Learning-Framework-in-CPP), weights and biases for a given simple network can be computed. The next step consists in testing the time performance of forward propagation in order to compare it with the [FPGA implementation](https://github.com/cyberbotics/optima/wiki/Forward-Propagation-on-DFE:-Results-and-Optimization).

The implementation of the inference is very similar to the training framework. The MNIST dataset is loaded and each image is going through forward propagation with already-trained weights and biases to compute its classification.

Two main differences can be noted. The first one is that the trained weights and biases are directly loaded into the network. The second consists in removing all the [backward propagation](https://github.com/cyberbotics/optima/wiki/Creation-of-a-Deep-Learning-Framework-in-CPP#backward-propagation) to only keep the [forward propagation](https://github.com/cyberbotics/optima/wiki/Creation-of-a-Deep-Learning-Framework-in-CPP#forward-propagation) part.

As in the training framework, the number of misclassified images is computed and displayed at the end of the execution. 

The complete implementation of the inference can be found in the [C++ code](https://github.com/cyberbotics/optima/blob/main/forward-test/src/forward-test-CPU.cpp).

## Multi-thread adaptation
In order to perform a fair comparison between the CPU and FPGA implementations, adapting the application to multi-threading is almost mandatory. Multi-threaded programming allows to parallelize the execution of an application to a given number of threads of the CPU. In our case, parallelizing the execution of the forward propagation of each image is already a good way to optimize the execution time. On a 8-thread CPU, the application could compute the classification of 8 images (maybe a bit less, depending on CPU usage) at the same time.

[OpenMP](https://www.openmp.org/) is a library that allows to perform such adaptation easily. To import it, we simply include the _omp.h_ header file: `#include <omp.h>`.

OpenMP provides a way to easily parallelize for-loops over all available threads. Placing the following line just before the for instruction looping over all images does the trick:
```
#pragma omp parallel for reduction(+:nb_test_errors)
```
Notice the reduction pragma. Because each thread is incrementing the _nb\_test\_error_ variable, this may imply conflicts and wrong output values for this variable. The reduction pragma allows to tell the multi-threading to sum each variable independently on each thread and sum them together at the end.

A last thing that needs to be changed for this optimization is the way the synaptic weights and activations are stored. Until now and in the training framework, they were stored in the global Network object. This was not a problem, because each image was computing its result independently and sequentially. But with multi-threading, multiple results are computed at the same time. The activations must now be stored locally in the current scope and output at the end only.

## Fixed-point adaptation 
One key point to improve the execution time of neural networks inference is to use fixed point variables instead of floating point precision (see also [Forward Propagation on DFE: Results and Optimization](https://github.com/cyberbotics/optima/wiki/Forward-Propagation-on-DFE:-Results-and-Optimization)).

The idea is to load floating point inputs, trained weights and biases and to convert them to a lower precision, using the following function: 
```
#define FIXED_POINT_FRACTIONAL_BITS 16
typedef int32_t fixed_point_t;
fixed_point_t float_to_fixedpt(float input)
{
    return (fixed_point_t)(round(input * (1 << FIXED_POINT_FRACTIONAL_BITS)));
}
```
The [conversion](https://embeddedartistry.com/blog/2018/07/12/simple-fixed-point-conversion-in-c/) is simply done by multiplying the input by the desired precision and round the obtained result. This rounding operation is where the loss of precision is occurring. To obtain a precision of 16 bits and handle signs, an int32 type must be used to avoid overflow.

The multiplication of fixed point variables must also be reconsidered. The result of the multiplication must be divided by 2<sup>FIXED_POINT_FRACTIONAL_BITS</sup>. A rounding step is also useful to avoid losing to much accuracy. The following function shows how to perform these operations:
```
fixed_point_t fixed_mul(fixed_point_t a, fixed_point_t b)
{
    fixed_point_t result;
    int32_t tmp = (int32_t)a * (int32_t)b;
    
    tmp += (1 << (FIXED_POINT_FRACTIONAL_BITS - 1)); //rounding 
    result = tmp >> FIXED_POINT_FRACTIONAL_BITS; // divide by fractional bits

    return result;
}
```

The rest of the code is simply changed from float type to fixed_point_t type. 

## Performance measurement
The classification error result is not very important here. Therefore it is not a problem to load some images that were already used for the training part. This way, up to 60000 images can be loaded from the MNIST training dataset. 

The most important point in these tests is the execution time. The tests are made on different number of images. The performance measurement is the execution time of the complete forward propagation of all loaded images. To measure precisely the time, the following piece of code can be used:
```
#include <sys/time.h>
float elapsed_time = 0;
struct timeval start;
struct timeval end;

gettimeofday(&start, NULL);
/*** FOR LOOP ***/
gettimeofday(&end, NULL);

elapsed_time = (end.tv_sec - start.tv_sec) + (end.tv_usec - start.tv_usec)*1e-6;
```
The elapsed time is simply the time before the for-loop subtracted from the time after the for-loop.

## Results
### Fixed point accuracy

### Timing