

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