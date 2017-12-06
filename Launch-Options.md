## DXLevel Launch Options
These launch options should be added to first launch, and then removed.

Windows (recommended dxlevel):
* **-dxlevel 95**: Shader Model 3 (default)

Windows (alternative dxlevels):
* **-dxlevel 90**: Shader Model 2
* **-dxlevel 98**: DirectX 9Ex
* **-dxlevel 100**: DirectX 9Ex (no support fallbacks)

OpenGL (Linux and macOS) (required dxlevel):
* **-dxlevel 92**: OpenGL dxlevel

## Launch Options
**Recommended**: -novid -nojoy -nosteamcontroller -noff -nohltv -softparticlesdefaultoff -reuse -primarysound -snoforceformat -swapcores

* **-novid**: disables Valve startup logo
* **-nojoy**: stops Joystick system from starting up
* **-nosteamcontroller**: disable Steam controller system
* **-noff**: disables rumble system
* **-nohltv**: disables SourceTV
* **-softparticlesdefaultoff**: disable depth blending for particles and sprites, more FPS
* **-reuse**:  allow network sockets to be reused when busy (sets SO_REUSEADDR), better network performance
* **-primarysound**: always use a direct hardware sound buffer
* **-snoforceformat**: do not set the hardware sound format
* **-swapcores**: sets the material system thread to use the 2nd thread and server thread to use the 1st

## Extra Launch Options
* **-threads X**: _ONLY USE THIS IF YOU HAVE 6 OR MORE CORES_. How many worker threads are allowed, set X to CPU logical core count minus two, or if you have an older than 2013 CPU, set X to CPU physical core count minus two. Threads should never be set less than 4, so if from these calculations you get a number less than 4, do not use -threads.
* **-console**: displays console on startup
* **-high**: runs TF2 with High priority, which runs tasks ASAP, but not before OS level tasks, more FPS and responsiveness depending on your CPU
* **-limitvsconst**: limits the hardware vertex shader constants to 256, FPS boost on weak GPUs
* **-nouserclip**: uses software clipping instead of hardware user clip planes, FPS depends on your driver
* **-NoQueuedPacketThread**: disable the net queued packet thread, use with net_queued_packet_thread 0

## Niche Launch Options
* **-nosrgb**: disables SRGB (limits variety of colors), very bright lighting, flatter colors, more FPS
* **-nops2b**: uses pixel shaders 2.0 instead of 2.0b, makes fog thicker, more frames on really old/bad GPUs
* **-r_emulate_gl**: emulates OpenGL, FPS boost on certain cards/drivers for Windows, probably NVidia cards (makes flamethrower particles invisible)
* **-nostartupsound**: disable game music on main menu
* **-nosound**: disables sound, no performance boost unless your drivers are slow
* **-mat_softwaretl**: forces software vertex processing, might be good for very bad GPUs and low resolution, will decrease FPS otherwise
* **-small**: allow for resolutions smaller than 640x480

## Experimental Launch Options
None at this time.