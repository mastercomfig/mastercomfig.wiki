## Presets

Presets are overrides that set alternative values for easy customization.

You should only be using one preset at a time. However, you can use multiple preset VPKs for fast switching between presets. Just rename the preset you'd like to be the default preset you startup with to have a `01-` prefixing the file name. For example `01-mastercomfig-comp.vpk`.

Then, to switch to for example, `maxquality` when you also have `mastercomfig-maxquality.vpk` installed, just run `exec presets/maxquality` in console. It is recommended to do this on the main menu for max stability. Note that this will not apply some preset changes that aren't in cfg files, like extra model rules and dxsupport console variables.

* **Maximum quality preset** (maxquality) - Absolute maximum quality without caring about performance.
* **Mid quality preset** (midquality) - Enables graphical features missing from default without making them higher quality.
* **Default** (default) - Disables unoptimized features and optimizes the game without making the game look bad.
* **Competitive quality preset** (compquality) - The maximum performance you can get while enabling features that may give you an information advantage and disabling optimizations that may reduce accuracy.
* **Competitive performance preset** (comp) - The maximum performance you can get without making the game too hard to play because of awful visual quality and glitches.
* **Maximum performance preset** (maxperformance) - Maximum performance without caring much about visibility or possible bugs.
* **Stripped performance preset** (stripped) - Negatively affects playability by a lot and disables very essential features in desperation for performance.

There is also a special `no preset` VPK available for download which skips setting any modules that affect quality, so you can directly specify everything in your `custom.cfg`.

## Addons

Addons are additional options that adjust the config and presets to suit more specific or niche use cases.

Any number of addons can be used together, unlike presets.

* **Bad CPU** (badcpu) - Optimizations that generally do not affect quality for bad CPUs with two or less threads. Recommend to be used with the stripped performance, maximum performance or competitive performance preset. **WARNING: can potentially REDUCE performance on other CPUs!!!**
* **Bad GPU** (badgpu) - Optimizations that generally do not affect quality for weak integrated graphics chips (Intel graphics) or weak/old GPUs (lower end made before 2007). Recommend to be used with the competitive performance or maximum performance presets. **WARNING: can potentially REDUCE performance on other graphics cards!!!**
* **SSD** (ssd) - Memory and loading optimizations for when your TF2 installation is on a SSD.
* **Transparent Viewmodels** (transparent_viewmodels) - Enables support for transparent viewmodels. Note that this does not enable transparent viewmodels, your HUD must enable them. This only allows transparent viewmodels to work. Transparent viewmodels also require dxlevel 90 or higher.
