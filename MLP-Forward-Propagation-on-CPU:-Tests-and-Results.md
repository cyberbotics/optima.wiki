## Goal
Thanks to the [MLP training framework](https://github.com/cyberbotics/optima/wiki/Creation-of-a-MLP-Deep-Learning-Framework-in-CPP), weights and biases for a given simple network can be computed and bottlenecks identified. To have a better idea of its performance and to compare it clearly with the [FPGA implementation](https://github.com/cyberbotics/optima/wiki/MLP-Forward-Propagation-on-DFE:-Results-and-Optimization), only the forward propagation part is first implemented on FPGA. This page describes the tests and results obtained by running only the forward propagation part on CPU. This comparison is still very interesting because forward propagation alone is often used as inference and can be very sensitive to execution time in some networking or robotic applications.


## Structure

The implementation of the inference is very similar to the training framework. The MNIST dataset is loaded and each image is going through forward propagation with already-trained weights and biases to compute its classification.

Two main differences can be noted. The first one is that the trained weights and biases are directly loaded into the network. The second consists in removing all the [backward propagation](https://github.com/cyberbotics/optima/wiki/https://github.com/cyberbotics/optima/wiki/Creation-of-a-MLP-Deep-Learning-Framework-in-CPP#backward-propagation) to only keep the [forward propagation](https://github.com/cyberbotics/optima/wiki/Creation-of-a-MLP-Deep-Learning-Framework-in-CPP#forward-propagation) part.

As in the training framework, the number of misclassified images is computed and displayed at the end of the execution. 

The complete implementation of the inference can be found in the [C++ code](https://github.com/cyberbotics/optima/blob/main/MLP-forward/CPU/src/float-forward-test-CPU.cpp).

## Optimization: OpenMP multithreading
In order to perform a fair comparison between the CPU and FPGA implementations, adapting the application to multi-threading is almost mandatory. Multi-threaded programming allows to parallelize the execution of an application to a given number of threads of the CPU. In our case, parallelizing the execution of the forward propagation of each image is already a good way to optimize the execution time. On a 8-thread CPU, the application could compute the classification of 8 images (maybe a bit less, depending on CPU usage) at the same time.

[OpenMP](https://www.openmp.org/) is a library that allows to perform such adaptation easily. To import it, we simply include the _omp.h_ header file: `#include <omp.h>`.

OpenMP provides a way to easily parallelize for-loops over all available threads. Placing the following line just before the for instruction looping over all images does the trick:
```cpp
#pragma omp parallel for reduction(+:nb_test_errors)
```
Notice the reduction pragma. Because each thread is incrementing the _nb\_test\_error_ variable, this may imply conflicts and wrong output values for this variable. The reduction pragma allows to tell the multi-threading to sum each variable independently on each thread and sum them together at the end.

A last thing that needs to be changed for this optimization is the way the synaptic weights and activations are stored. Until now and in the training framework, they were stored in the global Network object. This was not a problem, because each image was computing its result independently and sequentially. But with multi-threading, multiple results are computed at the same time. The activations must now be stored locally in the current scope and output at the end only.

## Optimization: fixed-point adaptation 
One key point to improve the execution time of neural networks inference is to use fixed point variables instead of floating point precision (see also [Forward Propagation on DFE: Results and Optimization](https://github.com/cyberbotics/optima/wiki/MLP-Forward-Propagation-on-DFE:-Results-and-Optimization#fixed-point-implementation)).

The idea is to load floating point inputs, trained weights and biases and to convert them to a lower precision, using the following function: 
```cpp
#define FIXED_POINT_FRACTIONAL_BITS 16
typedef int32_t fixed_point_t;
fixed_point_t float_to_fixedpt(float input)
{
    return (fixed_point_t)(round(input * (1 << FIXED_POINT_FRACTIONAL_BITS)));
}
```
The [conversion](https://embeddedartistry.com/blog/2018/07/12/simple-fixed-point-conversion-in-c/) is simply done by multiplying the input by the desired precision and round the obtained result. This rounding operation is where the loss of precision is occurring. To obtain a precision of 16 bits and handle signs, an int32 type must be used to avoid overflow.

The multiplication of fixed point variables must also be reconsidered. The result of the multiplication must be divided by 2<sup>FIXED_POINT_FRACTIONAL_BITS</sup>. A rounding step is also useful to avoid losing to much accuracy. The following function shows how to perform these operations:
```cpp
fixed_point_t fixed_mul(fixed_point_t a, fixed_point_t b)
{
    fixed_point_t result;
    int32_t tmp = (int32_t)a * (int32_t)b;
    
    tmp += (1 << (FIXED_POINT_FRACTIONAL_BITS - 1)); //rounding 
    result = tmp >> FIXED_POINT_FRACTIONAL_BITS; // divide by fractional bits

    return result;
}
```

The rest of the code is simply changed from float type to fixed_point_t type. The final implementation of the inference with multi-threading and fixed-point representation can be found in the [C++ code](https://github.com/cyberbotics/optima/blob/main/MLP-forward/CPU/src/fixed-forward-test-CPU.cpp).

## Results
### Performance measurement
The classification error result is not very important here. Therefore it is not a problem to load some images that were already used for the training part. This way, up to 60000 images can be loaded from the MNIST training dataset. 

The most important point in these tests is the execution time. The tests are made on different number of images. The performance measurement is the execution time of the complete forward propagation of all loaded images. To measure precisely the time, the following piece of code can be used:
```cpp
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

### Fixed point accuracy
The following table shows the number of misclassified images and the corresponding percentage over the complete set of images when performing forward propagation on the given number of images and given type of variables used (8 and 16 bits fixed-points vs floats).
<div align="center">

<table>
    <thead>
        <tr>
            <th></th>
            <th colspan =2>8 FRACTIONAL BITS</th>
            <th colspan =2>16 FRACTIONAL BITS</th>
            <th colspan =2>FLOATING POINT</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Total number of images</td>
            <td>Nb test errors</td>
            <td>% test error</td>
            <td>Nb test errors</td>
            <td>% test error</td>
            <td>Nb test errors</td>
            <td>% test error</td>
        </tr>
        <tr>
            <td>10'000</td>
            <td>603</td>
            <td>6</td>
            <td>547</td>
            <td>5.5</td>
            <td>547</td>
            <td>5.5</td>
        </tr>
        <tr>
            <td>30'000</td>            
            <td>2238</td>
            <td>7.8</td>
            <td>2169</td>
            <td>7.2</td>
            <td>2169</td>
            <td>7.2</td>
        </tr>
        <tr>
            <td>60'000</td>  
            <td>4978</td>
            <td>8.3</td>
            <td>4590</td>
            <td>7.7</td>
            <td>4589</td>
            <td>7.6</td>
        </tr>
    </tbody>
</table>

</div>

The results show that using a too small number of fractional bits to represent the floating point numbers leads to a too big loss in parameter accuracy which implies a bigger number of misclassified images. The use of 16 fractional bits is already sufficient to obtain almost the same correct classification rate as using floating points.

### Timing
The following table shows the time in seconds needed to perform the complete forward propagation on the given number of images using the given type of variables (16 bits fixed-points and floats). The double AMD CPU is located on Jumax, while the Intel® one is from a local machine.

<div align="center">

<table>
    <thead>
        <tr>
            <th></th>            
            <th colspan =4>2 × AMD EPYC 7601 @ 2.7 GHz × 64T</th>
            <th colspan =4>Intel® Core™ i7-6700 CPU @ 3.40GHz × 8T</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td></td>
            <td colspan=2>FLOATING POINT</td>
            <td colspan=2>FIXED POINT</td>
            <td colspan=2>FLOATING POINT</td>
            <td colspan=2>FIXED POINT</td>
        </tr>        
        <tr>
            <td>Total number of images</td>
            <td>1 thread</td>
            <td>128 threads</td>
            <td>1 thread</td>
            <td>128 threads</td>
            <td>1 thread</td>
            <td>8 threads</td>
            <td>1 thread</td>
            <td>8 threads</td>
        </tr>
        <tr>
            <td>10'000</td>
            <td>0.71s</td>
            <td"><b><u>0.043s</u></b></td>
            <td>0.53s</td>
            <td><b><u>0.042s</u></b></td>
            <td>0.72s</td>
            <td>0.22s</td>
            <td>0.4s</td>
            <td>0.1s</td>
        </tr>
        <tr>
            <td>30'000</td>
            <td>2.14s</td>
            <td><b><u>0.075s</u></b></td>
            <td>1.6s</td>
            <td><b><u>0.08s</u></b></td>
            <td>2.18s</td>
            <td>0.66s</td>
            <td>1.22s</td>
            <td>0.29s</td>
        </tr>
        <tr>
            <td>60'000</td>
            <td>4.31s</td>
            <td><b><u>0.11s</u></b></td>
            <td>3.31s</td>
            <td><b><u>0.11s</u></b></td>
            <td>4.49s</td>
            <td>1.28s</td>
            <td>2.42s</td>
            <td>0.58s</td>
        </tr>
    </tbody>
</table>

</div>

We can observe that multi-threading is efficient in all situations. The application does not run for very long, which leads to a gain far from 100% of thread usage. For a larger number of images, the gain would be more important.

The clock rate is a bit lower on Jumax, which makes the running time on a single thread sometimes more important. But using the 128 available threads, the AMD CPU far outperforms the Intel CPU.

Fixed-point values also yield better results. On the Intel processor, the time is almost halved compared to the use of floating point variables. On AMD, the difference is a bit lower with one thread and negligible with multiple threads. AMD is a server processor optimized for high performance computing (HPC). It is probably capable to handle better floating point numbers and at a high number of threads the difference becomes almost invisible. On a high number of threads, the overhead introduced may mask the gain obtained by working with fixed point values. (see [Multithreading Costs](http://tutorials.jenkov.com/java-concurrency/costs.html))

The underlined values represent the best performance obtained on the Jumax CPU and are compared to those obtained on the FPGA (see [Forward Propagation on DFE: Results and Optimization](https://github.com/cyberbotics/optima/wiki/MLP-Forward-Propagation-on-DFE:-Results-and-Optimization)).

