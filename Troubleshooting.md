## Can't move or shoot in local servers or local server crashes

Enter `host_thread_mode 0` in console. When you're done, switch it back to `host_thread_mode 1`.

## Models are black unless you're very close to them

Enter `mat_forcemanagedtextureintohardware 0` in console.

## Engine hunk overflow on custom maps

Enter `r_hunkalloclightmaps 0` when you want to load that certain map. The lightmaps on a few maps are too big to store in the hunk, but it is better to store lightmaps in the hunk so keep this console variable at 1 if you can.

## My autoexec isn't working!

The autoexec provided by the mastercomfig is overriding your autoexec. You'll have to delete `mastercoms/cfg/autoexec.cfg` and add `exec comfig` to your own autoexec.

## Item panels are taking too long to load!

Try setting `tf_time_loading_item_panels 0.0005`.