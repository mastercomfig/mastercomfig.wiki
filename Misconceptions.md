## Bad launch options
* `-noipx` : Does not exist and never existed in Source.
* `-heapsize` : Does not exist. It never really worked in Source and was removed in an old update.
* `-nocrashdialog` : Does not improve FPS, plus it makes crashes harder to troubleshoot.
* `+exec autoexec` : autoexec.cfg is already ran on startup, there is no need to run it again
* `+map_background` : Team Fortress 2 has a much more advanced preload system now, so map backgrounds are not needed. If you are using them to bypass sv_pure through preloading, that's fine.

## Resolution and windows launch options
* `-noborder -fullscreen -w -h -full -sw`

These launch options may be creating an improper video mode, which is not preferred by the material system and can reduce performance. Try settings these options through the settings window instead.

## Bad CVars
* `mat_shadowstate` : Does not exist
* `mat_parallaxmap` : Does not exist
* `mat_reducefillrate 1` : Sets shader detail to low. Uses some DX 8 features which puts more load to CPU, which is bad since TF2 is already very CPU dependent and uses little GPU. Use only if you got a bad GPU. Otherwise, use `mat_reducefillrate 0`, which sets shader detail to high.
* `mat_forcemanagedtextureintohardware`/`mat_forcehardwaresync` : There's no need to set this in the config. TF2 will determine if it is appropriate to use it or not.
* `mem_max_heapsize` : The Source Engine will determine the ideal heap size, plus this value isn't really used except in special, old software configurations
* `datacachesize` : No need to adjust this most of the time, Source will decide the best value and if you just increase it for no reason, you'll reduce the amount of heap available for other things other than the datacache
* `sv_forcepreload`/`cl_forcepreload` : [cl_forcepreload was removed](http://www.teamfortress.com/post.php?id=19733 ) - "Fixed two most common forms of framerate stuttering / hitching when using popular FPS configs". Need I say more?