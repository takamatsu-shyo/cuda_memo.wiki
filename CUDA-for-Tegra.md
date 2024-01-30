https://docs.nvidia.com/cuda/cuda-for-tegra-appnote/

```
Please note that the CUDA driver internally performs the GPU cache management operations
 when managed memory or interop memory is used.
```

```
The cudaMemGetInfo API may return a smaller size than the actually allocatable memory 
since the CPU may be able to free up some DRAM region by moving pages to the SWAP area. 
```