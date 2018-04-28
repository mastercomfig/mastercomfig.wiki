Modules are groups of related commands with specific values for a certain use case or quality level.

Modules are [used in presets](https://github.com/mastercoms/mastercomfig/tree/release/config/cfg/presets) to set quality levels and can also be used in your `modules.cfg` to customize your config easily without searching for individual console variable values. Just alias the module name and then the module level you want in `modules.cfg`. For example, `alias textures textures_high`. If you want to disable running a module entirely, you can put (for example) `alias textures ""` in `modules.cfg`.

Since modules act like normal commands, they can also be used in console to easily change game settings. So you could enter `textures_high` into console to temporarily set your texture quality to high for that game session. You can reset your modules back to what they were on startup before you ran the module commands by entering `exec comfig/modules-run` into console.

## Navigation

* [Network modules](#network-modules)
   * [Packet rate](#packet-rate)
   * [Snapshots](#snapshots)
   * [Packet size](#packet-size)
   * [Upload rate](#upload)
   * [Downloads](#downloads)
* [Rendering modules](#rendering-modules)
   * [Level of detail](#level-of-detail)
   * [Lighting](#lighting)
   * [Shadows](#shadows)
   * [Effects](#effects)
   * [Water](#water)
   * [Particles](#particles)
   * [General Post Processing](#general-post-processing)
   * [Pyrovision](#pyrovision)
   * [Motion blur](#motion-blur)
   * [Software Antialiasing](#antialiasing)
   * [MSAA Antialiasing](#msaa-antialiasing)
   * [Texture filtering](#texture-filtering)
   * [Characters](#characters)
   * [General decals](#general-decals)
   * [Model decals](#model-decals)
   * [Map decals](#map-decals)
   * [Spray decals](#spray-decals)
   * [Gibs](#gibs)
   * [Silly gibs](#silly-gibs)
   * [Props](#props)
   * [Ragdolls](#ragdolls)
   * [3D sky](#3d-sky)
   * [Jigglebones](#jigglebones)
   * [Texture quality](#texture-quality)
   * [Texture blending](#texture-blending)
   * [Bumpmaps](#bumpmaps)
   * [Specular](#specular)
   * [Ropes](#ropes)
* [HUD modules](#hud-modules)
   * [Player model](#player-model)
   * [Messages](#messages)
   * [Killfeed](#killfeed)
   * [Killstreaks](#killstreaks)
   * [Xrays](#xrays)
* [Sound modules](#sound-modules)

## Network modules

### Packet rate

Controls how fast you send and receive from the server.

* **`packet_rate_congestion`**: A lower packet rate for congested networks, usually WiFi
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

### Downloads

* **`download_all`**: Download all custom files from servers
* **`download_nosounds`**: Download everything but sounds from servers
* **`download_mapsonly`**: Download only maps from servers
* **`download_none`**: Download no custom files from servers

## Rendering modules

### Level of detail

Controls how detailed objects are and how decorations fade in.

* **`lod_very_low`**: Low model detail. Decorations are never drawn.
* **`lod_low`**: Low  model detail. Decorations pop in quickly.
* **`lod_medium`**: Low  model detail. Decorations fade in gradually.
* **`lod_medium_high`**: Medium  model detail. Decorations fade in gradually.
* **`lod_high`**: High model detail. Decorations fade out only when far away.
* **`lod_ultra`**: Forces high model detail regardless of distance. Decorations fade out only when far away.

### Lighting

Controls lighting fidelity: dynamic lights, how detailed lighting is, phong, rimlights, light averaging, lightwarps, and ambient boost.

* **`lighting_very_low`**: No dynamic lights. Very inaccurate, blocky lighting. No light brightness smoothing, lightwarps, phong, rimlights or lighting brightness boost
* **`lighting_low`**: No dynamic lights. Inaccurate, blocky lighting. No light brightness smoothing, lightwarps, phong, rimlights or lighting brightness boost.
* **`lighting_medium`**: No dynamic lights. No light brightness smoothing, lightwarps, phong, rimlights or lighting brightness boost.
* **`lighting_medium_high`**: No dynamic lights. No lightwarps.
* **`lighting_high`**: Some dynamic lights. Detailed lighting. No lightwarps.
* **`lighting_very_high`**: Some dynamic lights. Detailed lighting.
* **`lighting_ultra`**: A lot of dynamic lights. Extremely detailed lighting. Extra lighting brightness boost.

### Shadows

Controls shadow quality.

* **`shadows_off`**: No shadows.
* **`shadows_very_low`**: Up to 12 blob shadows.
* **`shadows_low`**: Up to 18 blob shadows.
* **`shadows_medium`**: Up to 18 proper shadows.
* **`shadows_high`**: Up to 18 high resolution shadows.
* **`shadows_ultra`**: Up to 32 ultra resolution shadows.

### Effects

Controls weapon and other miscellaneous effects

* **`effects_very_low`**: disables shell casing ejection, disables muzzle flashes, minimizes bullet tracers, disables water splashes, disables collision checking of some effects,
* **`effects_low`**: disables shell casing ejection, disables muzzle flashes, shows first person tracers, disables water splashes, optimizes collision checking of some effects
* **`effects_medium`**: disables shell casing ejection, disables muzzle flashes, shows first person tracers, enables water splashes, optimizes collision checking of some effects
* **`effects_medium_high`**: disables shell casing ejection, enables muzzle flashes, shows first person bullet tracers and makes bullet tracers thicker, enables water splashes, optimizes collision checking of some effects
* **`effects_high`**: enables shell casing ejection, enables muzzle flashes, shows first person bullet tracers and makes bullet tracers thicker, enables water splashes, optimizes collision checking of some effects
* **`effects_ultra`**: enables shell casing ejection, enables muzzle flashes, shows first person bullet tracers and makes bullet tracers thicker, enables water splashes, does very accurate collision checking of some effects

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

### Pyrovision

Controls pyrovision visual effects

* **`pyrovision_low`**: Disables pyrovision vignette and skybox SSAO depth of field
* **`pyrovision_medium`**: Enables static pyrovision vignette
* **`pyrovision_high`**: Enables skybox SSAO depth of field, dynamic pyrovision vignette

### Motion blur

Controls blurring effect from rotation and movement

* **`motion_blur_off`**: Turns off motion blur
* **`motion_blur_low`**: Turns on motion blur but reduces it significantly
* **`motion_blur_high`**: Motion blur fully enabled

### Antialiasing

Controls additional antialiasing passes (software AA)

* **`aa_off`**: Turns off additional antialiasing
* **`aa_medium`**: Enhanced fence and grass antialiasing, HUD software antialiasing
* **`aa_high`**: Enhanced fence and grass antialiasing, HUD and game software antialiasing

### MSAA Antialiasing

Controls the main hardware based MSAA antialiasing (and CSAA, if you have an Nvidia card that supports it).

* **`aa_msaa_off`**: Turns off MSAA and CSAA
* **`aa_msaa_2x`**: MSAA 2x
* **`aa_msaa_4x`**: MSAA 4x
* **`aa_msaa_6x`**: MSAA 6x (most GPUs won't support this option)
* **`aa_msaa_8x_csaa`**: MSAA 8x + CSAA 2x
* **`aa_msaa_16x_csaa`**: MSAA 4x + CSAA 4x
* **`aa_msaa_8x`**: MSAA 8x
* **`aa_msaa_16xq_csaa`**: MSAA 8x + CSAA 2x

### Texture filtering

Controls texture smoothing/filtering

* **`texture_filter_bilinear`**: Bilinear filtering
* **`texture_filter_trilinear`**: Trilinear filtering
* **`texture_filter_aniso2x`**: Anisotropic filtering 2x
* **`texture_filter_aniso4x`**: Anisotropic filtering 4x
* **`texture_filter_aniso8x`**: Anisotropic filtering 8x
* **`texture_filter_aniso16x`**: Anisotropic filtering 16x

### Characters

Adjust characters

* **`characters_very_low`**: Disables facial animations, no eyes or teeth
* **`characters_low`**: Disables facial animations, enables eyes, disables teeth, disables eye movement and blinking
* **`characters_medium`**: Enables facial animations, enables eyes and teeth, disables eye movement and blinking, disables enhanced lip sync
* **`characters_medium_high`**: Enables facial animations, enables eyes and teeth, enables eye movement and blinking, enables enhanced lip sync at short range
* **`characters_high`**: Enables smooth facial animations, enables eyes and teeth, enables eye movement and blinking, enables enhanced lip sync at a slightly increased range
* **`characters_ultra`**: Enables smooth facial animations, high quality models, enables eyes and teeth, enables eye movement and blinking, enables enhanced lip sync at all ranges

### General decals

Controls bullet holes and overall decal support

* **`decals_off`**: Disables decals
* **`decals_low`**: 9 max decals that hide at a medium range that can't overlap very much
* **`decals_medium`** 96 max decals that hide at a medium range that can't overlap very much
* **`decals_high`**: 96 max decals that hide at a far away range that can overlap much more
* **`decals_ultra`**: 2048 max decals (engine limit) that do not hide and can overlap with practically no limit

### Model decals

Controls blood on hurt players and some bullet decals on props

* **`decals_models_off`**: Disable model decals
* **`decals_models_low`**: Allow up to 9 model decals
* **`decals_models_high`**: Allow up to 32 model decals

### Map decals

Controls decals placed by the map author

* **`decals_art_off`**: Disables map decals
* **`decals_art_on`**: Enables map decals

### Spray decals

Controls decals sprayed by players

* **`sprays_off`**: Completely disables sprays
* **`sprays_on`**: Allows sprays

### Gibs

* **`gibs_off`**: Disables gibs
* **`gibs_low`**: Max of 2 gib parts
* **`gibs_medium`**: Default number of gibs
* **`gibs_high`**: Default number of gibs, gibs can burn

### Silly gibs

* **`sillygibs_off`**: Normal gibs and blood
* **`sillygibs_on`**: Birthday style low violence gibs and blood

### Props

Controls the rendering of various small objects

* **`props_low`**: Disables client side props like bottles, disables foliage, low quality prop models
* **`props_medium`**: Disables client side props, disables foliage, default quality prop models
* **`props_high`**: Enables ambient lighting and decals on static props, enables a small number of client side props, enables foliage at a reasonable distance with instant pop in, default quality prop models
* **`props_ultra`** Enables ambient lighting and decals on static props, enables a high number of client side props, enables foliage at a very high distance with fade in, max quality prop models regardless of distance

Keep in mind that you must add your preferred `cl_detaildist` and `cl_detailfade` settings to your class configs if they are different from your preset, or else they will be overridden.

### Ragdolls

Control physics simulation and fading for bodies that spawn on death

* **`ragdolls_off`**: Disables ragdolls
* **`ragdolls_medium`**: Enables standard ragdolls
* **`ragdolls_high`**: Enables ragdolls with collisions with a high fade out time

### 3D sky

Controls the enhanced 3D skybox enabled in most maps

* **`3dsky_off`**: Disables 3D sky
* **`3dsky_on`**: Enables 3D sky

### Jigglebones

Controls cloth and joint physics on some items like the fish and skull bat

* **`jigglebones_off`**: Always disable jigglebones
* **`jigglebones_on`**: Disable jigglebones only if the framerate is below 67FPS
* **`jigglebones_force_on`**: Never disable jigglebones

### Texture quality

Controls texture quality

* **`textures_very_low`**: Low texture quality, blocky textures
* **`textures_low`**: Low texture quality
* **`textures_medium`**: Medium texture quality
* **`textures_high`**: High texture quality
* **`textures_very_high`**: Very high texture quality

### Texture blending

Controls if textures blend together

* **`texture_blending_off`**: Disables texture blending
* **`texture_blending_on`**: Enables texture blending

### Bumpmaps

Controls bumpmapping on textures

* **`bumpmap_off`**: Disables bumpmapping
* **`bumpmap_on`**: Enables bumpmapping

### Specular

Control specular on textures

* **`specular_off`**: Disables specular
* **`specular_on`**: Enables specular

### Ropes

Controls ropes for Mannpower grappling hook and decorations in maps

* **`ropes_off`**: Disables ropes
* **`ropes_low`**: Basic ropes
* **`ropes_high`**: Ropes with smoothing and basic subdivisions
* **`ropes_ultra`**: Ropes with max smoothing, increased subdivisions, collision checks and wind simulation

## HUD modules

### Player model

Toggle the live 3D player model in the corner of your screen

* **`hud_player_model_off`**: Disables the player model
* **`hud_player_model_on`**: Enables the player model

### Messages

* **`messages_disable`**: Disables all text messages
* **`messages_userchat`**: Only displays user generated messages
* **`messages_enable`**: Enables all text messages

### Killfeed

* **`killfeed_off`**: Disables killfeed
* **`killfeed_on`**: Enables killfeed

### Killstreaks

* **`killstreaks_off`**: Disable killstreak banner
* **`killstreaks_low`**: Enables killstreak solid banner
* **`killstreaks_high`**: Enables killstreak translucent banner

### Xrays

* **`xrays_off`**: Completely disable xrays
* **`xrays_low`**: Enable xray labels for players
* **`xrays_high`**: Enable labels for players and outline for players and objective

## Sound modules

* **`sound_low`**: Disable sound volume mixing, very low quality sound spatialization and positional effects, delays spatialization
* **`sound_medium`**: Enables sound volume mixing, only basic sound spatialization and positional effects enabled, slightly delays spatialization
* **`sound_high`**: Enables sound volume mixing, enables all sound spatialization and positional effects, slightly delays spatialization
* **`sound_very_high`** Enables sound volume mixing, enables all sound spatialization and positional effects, immediately spatializes and traces sounds, enables pitch smoothing
* **`sound_ultra`**: Enables sound volume mixing, enables enhanced sound spatialization and positional effects, immediately spatializes and traces sounds, enables pitch smoothing

Note that in the Low and Very Low presets, spatialization and positional effects (called [DSP](https://developer.valvesoftware.com/wiki/DSP) in the Source Engine) are completely disabled.