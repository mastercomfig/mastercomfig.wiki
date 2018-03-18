Modules are groups of related commands with specific values for a certain use case or quality level.

Modules are used in presets to set quality levels and can also be used in your `custom.cfg` to customize your config easily without searching for individual console variable values. Since they act like normal commands, they can also be used in console to easily change game settings.

## Network modules

### Packet rate

Controls how fast you send and receive from the server.

* **`packet_rate_congestion`**: A lower packet rate for congested network, usually WiFI
* **`packet_rate_standard`**: The standard 66 packet rate which is the maximum for all normal servers.
* **`packet_rate_high`**: A higher 133 packet rate for modded servers with a high tickrate.

### Snapshots

Controls how reliable to consider the snapshots you receive from the server to apply client side smoothing between snapshot receives.

* **`snapshots_unreliable`**: Heavily protects against packet loss by using every 3rd snapshot
* **`snapshots_safe`**: Safest option with minimal snapshot delay by using every other snapshot
* **`snapshots_balanced`**: Even less snapshot delay with unreliable snapshot fallback to prevent infrequent packet loss issues
* **`snapshots_lan`**: Very reliant on snapshots by using every snapshot. Only use on LAN.

### Packet size

Controls how big packets are and how they are split up/compressed

* **`packet_size_conservative`**: Uses a smaller, safe packet size that should be able to be processed by most routers, even lower end ones
* **`packet_size_lowend`**: Uses big single packets while avoiding compression unless needed to avoid splitting up packets. This minimizes computations done on packets before sending.
* **`packet_size_minimal`**: This minimizes data usage by aggressively compressing packets and avoiding splitting packets (which have more data size overhead than a single packet).
* **`packet_size_balanced`**: Uses a reasonably large packet size limit that should work with most routers except the lowest end ones.
* **`packet_size_large`**: Uses big single packets with no compression for high end, fast (100Mbps+ upload) connections

### Upload

Controls how fast packets are sent to the server.

Measure your upload speed at [speedtest.net](https://beta.speedtest.net/).

## Rendering modules

### Level of detail

Controls how detailed objects are and how decorations fade in.

* **`lod_very_low`**: Low object detail. Decorations are never drawn.
* **`lod_low`**: Low object detail. Decorations pop in quickly.
* **`lod_medium`**: Low object detail. Decorations fade in gradually.
* **`lod_medium_high`**: Medium object detail. Decorations fade in gradually.
* **`lod_high `**: Forces high object detail independent of distance. Decorations fade out only when very far away.

### Lighting

Controls lighting fidelity: dynamic lights, how detailed lighting is, phong, rimlights, light averaging, lightwarps, and ambient boost.

* **`lighting_very_low`**: No dynamic lights. Very undetailed lighting. No averaging, lightwarps, phong, rimlights or ambient boost.
* **`lighting_low`**: No dynamic lights. Undetailed lighting. No averaging, lightwarps, phong, rimlights or ambient boost.
* **`lighting_medium`**: No dynamic lights. No averaging, lightwarps, phong, rimlights or ambient boost.
* **`lighting_medium_high`**: No dynamic lights. No averaging or lightwarps.
* **`lighting_high`**: Some dynamic lights. Detailed lighting. No averaging or lightwarps.
* **`lighting_very_high`**: Some dynamic lights. Detailed lighting.
* **`lighting_ultra`**: A lot of dynamic lights. Extremely detailed lighting. Extra ambient boost.

### Shadows

Controls shadow quality.

* **`shadows_off`**: No shadows.
* **`shadows_very_low`**: Up to 12 blob shadows.
* **`shadows_low`**: Up to 18 blob shadows.
* **`shadows_medium`**: Up to 18 proper shadows.
* **`shadows_medium_high`**: Up to 18 Proper shadows with perfect clipping.
* **`shadows_high`**: Up to 18 pretty high resolution shadows.
* **`shadows_ultra`**: Up to 32 pretty extreme resoultion shadows.

### Effects

Controls weapon and other miscellaneous effects

* **`effects_very_low`**: disables shell casing ejection, disables muzzle flashes, minimizes bullet tracers, disables water splashes, disables collision checking of some effects,
* **`effects_low`**: disables shell casing ejection, disables muzzle flashes, shows first person tracers, disables water splashes, optimizes collision checking of some effects
* **`effects_medium`**: disables shell casing ejection, disables muzzle flashes, shows first person tracers, enables water splashes, optimizes collision checking of some effects
* **`effects_medium_high`**: disables shell casing ejection, enables muzzle flashes, shows first person bullet tracers and makes bullet tracers thicker, enables water splashes, optimizes collision checking of some effects
* **`effects_high`**: enables shell casing ejection, enables muzzle flashes, shows first person bullet tracers and makes bullet tracers thicker, enables water splashes, optimizes collision checking of some effects
* **``**: 
* **``**: enables shell casing ejection, enables muzzle flashes, shows first person bullet tracers and makes bullet tracers thicker, enables water splashes, does very accurate collision checking of some effects

### Water

Controls water reflections

* **`water_very_low`**: Makes water black
* **`water_low`**: Makes water solid
* **`water_medium`**: Uses standard water with no reflections. Fades out to low quality solid/black water at reasonable ranges.
* **`water_medium_high`**: Uses standard water with basic reflections. Fades out to low quality solid/black water at reasonable ranges.
* **`water_high`**: Uses standard water with all reflections. Fades out to low quality solid/black water at reasonable ranges.
* **`water_very_high`**: Uses high quality water with all reflections. Fades out to low quality solid/black water at reasonable ranges.
* **`water_ultra`**: Uses high quality water with all reflections. Never fades out to low quality water.

### Particles

Controls particle effects

* **`particles_very_low`**: Collapses particles (including bullet tracers) together, makes flames invisible on every other flame stream, disables weather particles, reduces particle density, disables bullet impact flecks
* **`particles_low`**: Disables weather particles, reduces particle density, disables bullet impact flecks
* **`particles_medium`**: Disables weather particles, reduces particle density, enables bullet impact flecks
* **`particles_high`**: Enables weather particles, uses full particle density, enables bullet impact flecks
* **`particles_ultra`**: Enables weather particles, uses full particle density, enables the new bullet impact effects system, enables bullet impact flecks

### General Post Processing

Controls standard post processing effects

* **`post_processing_off`**: No post processing
* **`post_processing_low`**: Enables basic color correction
* **`post_processing_medium`**: Enables color correction on entities as well
* **`post_processing_medium_high`**: Enables LDR bloom
* **`post_processing_high`**: Enables HDR and bloom
* **`post_processing_ultra`**: Enables HDR, bloom and does post processing in multiple passes

### Pyrovision

Controls pyrovision visual effects

* **`pyrovision_low`**: Disables pyrovision vignette and skybox SSAO depth of field
* **`pyrovision_medium`**: Enables static pyrovision vignette
* **`pyrovision_high`**: Enables skybox SSAO depth of field, dynamic pyrovision vignette

### Motion blur

Controls blurring effect from rotation and movement

* **`motion_blur_off`**: Turns off motion blur
* **`motion_blur_low`**: Turns on motion blur but reduces it significantly
* **`motion_blur_low`**: Motion blur fully enabled

### Antialiasing

Controls additional antialiasing passes (CSAA and software AA)

* **`aa_off`**: Turns off antialiasing
* **`aa_medium`**: 2x CSAA, enhanced fence and grass antialiasing, HUD software antialiasing
* **`aa_high`**: 4x CSAA, enhanced fence and grass antialiasing, HUD and game software antialiasing

Note that to control the main game antialiasing (MSAA), you will have to use `mat_antialias 1/2/4/8/16` (choose one of those numbers).

### Texture filtering

Controls texture smoothing/filtering

* **`texture_filter_bilinear`**: Bilinear filtering
* **`texture_filter_trilinear`**: Trilinear filtering
* **`texture_filter_aniso2x`**: Anisotropic filtering 2x
* **`texture_filter_aniso4x`**: Anisotropic filtering 4x
* **`texture_filter_aniso8x`**: Anisotropic filtering 8x
* **`texture_filter_aniso16x`**: Anisotropic filtering 16x