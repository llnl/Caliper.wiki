# What's new in v2.6.0

A list of new features in Caliper v2.6.0.

## New ConfigManager recipes for CUDA profiling

Profile CUDA GPU activities such as memory copies and kernels with the `cuda-activity-profile` and `cuda-activity-report` configs. This example output for cuda-activity-report shows GPU time spent in various CUDA kernels:

```
$ CALI_CONFIG=cuda-activity-report,show_kernels lrun -n 4 ./tea_leaf
Path                        Kernel                                           Avg Host Time Max Host Time Avg GPU Time Max GPU Time GPU %
timestep_loop
 |-                                                                              17.068956     17.069917     0.239392     0.240725 1.402501
 |-                         device_unpack_top_buffe~~le*, double*, int, int)                                 0.091051     0.092734
 |-                         device_tea_leaf_ppcg_so~~ const*, double const*)                                 5.409844     5.419096
 |-                         device_tea_leaf_ppcg_so~~t*, double const*, int)                                 5.316101     5.320777
 |-                         device_pack_right_buffe~~le*, double*, int, int)                                 0.112455     0.113198
 |-                         device_pack_top_buffer(~~le*, double*, int, int)                                 0.092634     0.092820
(...)
 |-                         device_pack_bottom_buff~~le*, double*, int, int)                                 0.098929     0.099095
  summary
   |-                                                                             0.000881      0.000964     0.000010     0.000011 1.179024
   |-                       device_field_summary_ke~~ble*, double*, double*)                                 0.000325     0.000326
   |-                       void reduction<double, ~~N_TYPE)0>(int, double*)                                 0.000083     0.000084
    cudaMemcpy                                                                    0.000437      0.000457     0.000010     0.000011 2.376874
    cudaLaunchKernel
     |-                                                                           0.000324      0.000392
     |-                     device_field_summary_ke~~ble*, double*, double*)                                 0.000325     0.000326
     |-                     void reduction<double, ~~N_TYPE)0>(int, double*)                                 0.000083     0.000084
```

Learn more about CUDA profiling in the [CUDA profiling how-to](https://software.llnl.gov/Caliper/CUDA.html).

## OpenMP profiling with the OpenMP tools interface

Caliper v2.6.0 introduces basic support for profiling CPU-side OpenMP constructs like, parallel regions and workshare constructs, with the OpenMP tools interface (OMPT). Note that only OpenMP 5.1 compliant compilers like clang v9+ support OMPT. When OMPT support is available, Caliper provides the `openmp-report` config. Here is example output showing the time spent in OpenMP workshare regions and barriers:

```
$ CALI_CONFIG=openmp-report ./caliper-openmp-example
Path   #Threads Time (thread) Time (total) Work %    Barrier % Time (work) Time (barrier)
main                 0.005122     0.027660 85.969388 14.030612
  work        4      0.005110     0.027572 85.969388 14.030612    0.011121       0.001815
```

Learn more about OpenMP profiling in the [OpenMP profiling how-to](https://software.llnl.gov/Caliper/OpenMP.html).

## Write ConfigManager reports into user-defined C++ streams

There is a new API to write ConfigManager reports into user-defined C++ streams:

```c++
auto res = cali::make_collective_output_channel("runtime-report(profile.mpi)");
auto channel = res.first;

channel->start();
//...

channel->collective_flush(std::ostream, MPI_COMM_WORLD);
```

Find a more detailed example program [here](../blob/master/examples/apps/collective-output-channel.cpp).

