### nvidia drivers
This is from [Issue #187](https://github.com/CDAT/vcdat/issues/187)
In short you need to update your nvidia drivers `sudo apt install nvidia-384`

### full trace

    glxinfo
      ...
      OpenGL renderer string: NVE7
      OpenGL core profile version string: 4.3 (Core Profile) Mesa 17.2.8
      ...

    sudo apt install nvidia-384
    nvidia-smi

    glxinfo
      ...
      OpenGL renderer string: Quadro K420/PCIe/SSE2
      OpenGL core profile version string: 4.5.0 NVIDIA 384.111
      ...