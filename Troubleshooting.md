## Can't move or shoot in local servers or local server crashes

Enter `host_thread_mode 0` in console. When you're done, switch it back to `host_thread_mode 1`.

## Models are black unless you're very close to them

Enter `mat_forcemanagedtextureintohardware 0` in console. If it is still not fixed, use `mat_mipmaptextures 0`, at a performance loss.

## Engine hunk overflow on custom maps

Enter `r_hunkalloclightmaps 0` when you want to load that certain map. The lightmaps on a few maps are too big to store in the hunk, but it is better to store lightmaps in the hunk so keep this console variable at 1 if you can.

## TF2 crashing on a costume map

If TF2 is crashing after a costume map loading / after picking a class on a costume map enter `mat_phong 1` to console. This is caused by lightmap. All Valve maps but rd_asteroid don't use lightmap. More information here https://developer.valvesoftware.com/wiki/Lightmap and here https://tf2maps.net/threads/guide-prop-lightmaps.24682/ .
On Windows this will display a "hl2 has stopped working" message. 

## My autoexec isn't working

The autoexec provided by mastercomfig is overriding your autoexec. You'll have to delete `mastercomfig/cfg/autoexec.cfg` and add `exec comfig` to your own autoexec.

## Item panels are taking too long to load

Try setting `tf_time_loading_item_panels 0.0005`.
