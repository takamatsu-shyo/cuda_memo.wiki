https://docs.nvidia.com/cuda/cuda-for-tegra-appnote/

```
Please note that the CUDA driver internally performs the GPU cache management operations
 when managed memory or interop memory is used.
```

```
The cudaMemGetInfo API may return a smaller size than the actually allocatable memory 
since the CPU may be able to free up some DRAM region by moving pages to the SWAP area. 
```

```
The unified memory model requires the driver and system software to manage coherence 
on the current Tegra SOC. 
Software managed coherence is by nature non-deterministic and not recommended in a safe context. 
Zero-copy memory (pinned memory) is preferable in these applications.
```