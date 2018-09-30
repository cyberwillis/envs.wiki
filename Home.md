## Known Problems
### launch_gpu
- Disable the scripts you don't have interest to use like R, Javascript or Octave Kernels
- Every time a Container is build passing over this steps a snapshot is created so can be easly returned to that point in time.
- If the script launch_gpu be called outside the scripts folder will produce a error because the folders are dependent from the startup folder.
