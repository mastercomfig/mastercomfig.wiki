## Can't move or shoot in local servers

Enter `host_thread_mode 0` in console. When you're done, switch it back to `host_thread_mode 1`.

## Models are black unless you're very close to them

Enter `mat_mipmaptextures 0` in console. Unfortunately, this decreases performance by a bit.

## Engine hunk overflow on custom maps

Enter `r_hunkalloclightmaps 0` when you want to load that certain map. The lightmaps on a few maps are too big to store in the hunk, but it is better to store lightmaps in the hunk so keep this console variable at 1 if you can.