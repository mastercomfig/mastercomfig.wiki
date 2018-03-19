## DXLevel Launch Options
**These launch options should be added to first launch, and then removed.**

DXLevel Launch options are very system dependent so you will only find the best one by testing it yourself.

However, `-dxlevel 98` is your best bet and works for most people.

### Windows (recommended dxlevel)
* **-dxlevel 98**: DirectX 9Ex

### Windows (alternative dxlevels)
* **-dxlevel 95**: Shader Model 3
* **-dxlevel 90**: Shader Model 2
* **-dxlevel 100**: DirectX 9Ex (max settings allowed, no GPU feature support checking)

### Windows (low-end dxlevels)
These should only be beneficial on low end machines. DirectX 9 takes better advantage of your hardware (especially your GPU) and has more modern optimizations not available on DirectX 8.

* **-dxlevel 81**: DirectX 8 with a few extra graphics features
* **-dxlevel 80**: DirectX 8 rendering pathway

### OpenGL (Linux and macOS) (recommended dxlevel)
* **-dxlevel 92**: OpenGL partial Shader Model 3

### OpenGL (Linux and macOS) (alternative dxlevel)
* **-dxlevel 90**: OpenGL Shader Model 2

## Launch Options
**Recommended**: -novid -nojoy -nosteamcontroller -noff -softparticlesdefaultoff -reuse

* **-novid**: disables Valve startup logo, saves time
* **-nojoy**: stops Joystick system from starting up, faster startup and less memory usage
* **-nosteamcontroller**: disable Steam controller system, faster startup, less memory usage and less input conflicts
* **-noff**: disables controller rumble (vibration) system, faster startup and less memory usage
* **-softparticlesdefaultoff**: disable scene depth blending for particles and sprites, more FPS
* **-reuse**:  allow network sockets to be reused when busy (sets `SO_REUSEADDR`), better network performance

## Extra Launch Options
* **-console**: displays console on startup
* **-r_emulate_gl**: emulates OpenGL on Windows, FPS boost on most GPUs. Does not work with the ESEA client, so remove it when you want to play in ESEA matches.
* **-nohltv**: disables SourceTV, faster startup and less memory usage but can't spectate through SourceTV
* **-nostartupsound**: disable game music on main menu
* **-primarysound**: always use a direct hardware sound buffer (only works on stereo or headphones), may cause sounds to not play
* **-snoforceformat**: do not set the hardware sound buffer format, may cause sounds to not play
* **-limitvsconst**: limits the hardware vertex shader constants to 256, FPS boost on weak GPUs
* **-NoQueuedPacketThread**: disable the net queued packet thread, use with `net_queued_packet_thread 0`, use only on Linux, faster startup and less memory usage
* **-threads X**: _ONLY USE THIS IF YOU HAVE 8 OR MORE THREADS_. How many extra worker threads are allowed. Set X to thread count minus four. If your value for threads is less than 4, there is no point to using `-threads`. More FPS and less FPS variance
* **-freq x**: forces your refresh rate for when TF2 does not automatically detect it. for example, if you have a 144Hz monitor, x would be 144.

## OpenGL Launch Options (Linux and macOS only)
* **-gl_enablesamplerobjects** : use OpenGL Sampler Objects for better texture preloading (Linux only)
* **-gl_texclientstorage** : reduce memory usage by relying on GPU memory instead of a host copy (macOS only)
* **-gl_nv_bindless_texturing** : use `GL_NV_bindless_texture` for optimized texture objects in shaders (Nvidia only)
* **-gl_amd_pinned_memory** : use `GL_AMD_pinned_memory` for optimized buffer allocation (AMD only)

## Niche Launch Options
* **-nouserclip**: uses software clipping instead of hardware user clip planes, FPS increase or decrease depends on your CPU+GPU
* **-disable_d3d9_hacks** : Disables a few Source Engine hacks, FPS increase or decrease depends on system 
* **-high**: runs TF2 with High priority, which depending on your CPU may decrease or increase performance
* **-nosound**: disables sound, no performance boost unless your drivers are slow
* **-small**: allow for resolutions smaller than 640x480

## Experimental Launch Options
None at this time.