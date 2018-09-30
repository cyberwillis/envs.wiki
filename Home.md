## Known Problems
### launch_gpu
- Disable the scripts you don't have interest to use like R, Javascript or Octave Kernels
- Every time a Container is build passing over this steps a snapshot will be produced so can be easly returned to that point in time. Also if a previous container with the same name already exists the scripts will just execute the remaning steps (remaning snapshots) to fulfill the objective of complete the container.
- If the script launch_gpu be called outside the scripts folder will produce a error because the folders are dependent from the startup folder.
