# Reading materials

## CUDA C Programming Guide
https://docs.nvidia.com/cuda/pdf/CUDA_C_Programming_Guide.pdf

p.7
```
It its core are three key abstractions — a hierarchy of thread groups, shared memories, and barrier
synchronization — that are simply exposed to the programmer as a minimal set of language extensions.
```

p.12
```
On current GPUs, a thread block may contain up to 1024 threads.
```

p.13
```
More precisely, one can specify synchronization
points in the kernel by calling the __syncthreads() intrinsic function; __syncthreads() acts as a
barrier at which all threads in the block must wait before any is allowed to proceed.
```
## CUDA C++ Best Practices Guide

[My MEMO](https://github.com/takamatsu-shyo/cuda_memo/wiki/CUDA-C---Best-Practices-Guide)

Ref: https://docs.nvidia.com/cuda/cuda-for-tegra-appnote/

## CUDA for Tegra
[My MEMO](https://github.com/takamatsu-shyo/cuda_memo/wiki/CUDA-for-Tegra)

Ref: https://docs.nvidia.com/cuda/cuda-for-tegra-appnote/

## Fundamental CUDA Optimization
https://bluewaters.ncsa.illinois.edu/liferay-content/document-library/Documentation%20Documents/Workshops/Advanced%20User%20Workshop%20Oct%202014/NCSA02_Fundamental_CUDA_Optimization.pdf
P. 12, Launch Configuration: Summary

## NVIDIA Nsight Systems user guide
https://docs.nvidia.com/nsight-systems/UserGuide/index.html#
