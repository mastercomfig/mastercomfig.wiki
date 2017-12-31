## DXLevel Launch Options
These launch options should be added to first launch, and then removed.

### Windows (recommended dxlevel)
* **-dxlevel 95**: Shader Model 3 (default)

### Windows (alternative dxlevels)
* **-dxlevel 90**: Shader Model 2
* **-dxlevel 98**: DirectX 9Ex
* **-dxlevel 100**: DirectX 9Ex (no support fallbacks)

### OpenGL (Linux and macOS) (required dxlevel)
* **-dxlevel 92**: OpenGL dxlevel

## Launch Options
**Recommended**: -novid -nojoy -nosteamcontroller -noff -nohltv -softparticlesdefaultoff -reuse -swapcores

* **-novid**: disables Valve startup logo
* **-nojoy**: stops Joystick system from starting up
* **-nosteamcontroller**: disable Steam controller system
* **-noff**: disables rumble system
* **-nohltv**: disables SourceTV
* **-softparticlesdefaultoff**: disable depth blending for particles and sprites, more FPS
* **-reuse**:  allow network sockets to be reused when busy (sets SO_REUSEADDR), better network performance
* **-swapcores**: sets the material system thread to use the 2nd thread and server thread to use the 1st

## Extra Launch Options
* **-console**: displays console on startup
* **-r_emulate_gl**: emulates OpenGL, FPS boost on most GPUs
* **-nouserclip**: uses software clipping instead of hardware user clip planes, FPS change depends on your driver
* **-primarysound**: always use a direct hardware sound buffer (only works on stereo or headphones), may cause sounds to not play
* **-snoforceformat**: do not set the hardware sound buffer format, may cause sounds to not play
* **-limitvsconst**: limits the hardware vertex shader constants to 256, FPS boost on weak GPUs
* **-NoQueuedPacketThread**: disable the net queued packet thread, use with net_queued_packet_thread 0, use only on Linux
* **-threads X**: _ONLY USE THIS IF YOU HAVE 6 OR MORE PHYSICAL CORES_ (not logical cores or threads). How many extra worker threads are allowed. Set X to physical core count minus two.
* **-high**: runs TF2 with High priority, which depending on your CPU may decrease or increase performance

## Niche Launch Options
* **-nostartupsound**: disable game music on main menu
* **-nosound**: disables sound, no performance boost unless your drivers are slow
* **-small**: allow for resolutions smaller than 640x480

## Experimental Launch Options
None at this time.