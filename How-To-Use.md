# Getting Started

BrainGrid is designed to be as easy to use as possible, but given its scope and flexibility, there are some tradeoffs. So, first things first:

1. NVIDIA! If you want your simulator to run on GPUs, you MUST use an NVIDIA GPU that is CUDA capable. Check this list: [[https://developer.nvidia.com/cuda-gpus]]. Of course, BrainGrid is totally open source, so if you really wanted, you COULD make an OpenCL version and use that. But for the speedups that we desire, we found that CUDA was the most reasonable way to go.
1. LINUX! Currently, BrainGrid only works on linux. Any distro that supports GNU-Make and your chosen NVIDIA graphics card (if going the GPU route) should work.
