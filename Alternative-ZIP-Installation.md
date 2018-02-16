**These instructions are for the not recommended, alternative ZIP installation.**

**If you don't explicitly know you want this, use [the VPK installation](https://github.com/mastercoms/mastercomfig/blob/release/docs/README.md#installation) instead.**

Download `mastercomfig.zip` from the [latest release](https://github.com/mastercoms/tf2cfg/releases/latest) and then extract the `mastercomfig` and `mastercomfig_exec` folders to `tf/custom` after [cleaning your config](https://github.com/mastercoms/mastercomfig/blob/release/README.md#clean-up).

To get to the `tf/custom`, right click Team Fortress 2 in your Steam library, click **Properties**,
go to the **Local Files** tab, and then click the **Browse Local Files...** button. Then in the files app 
that appears, open the `tf` folder and then open the `custom` folder.

Next, you'll have to set the launch options.
Right click Team Fortress 2 in your Steam library, click **Properties** and click the **Set Launch Options...** button.
In the window that appears, remove anything that's in there and paste `-novid -nojoy -nosteamcontroller -noff -softparticlesdefaultoff -reuse` into the box and click ok.
More information on launch options can be found in `mastercomfig_exec/cfg/autoexec.cfg`.

If you already have your own `autoexec.cfg`, rename it to `custom.cfg`, or if you don't have one and would like to override
config options, create `custom.cfg` in `tf/cfg`. Then uncomment `exec custom` in `mastercomfig_exec/cfg/autoexec.cfg`.

You can also find some instructions at the bottom of `mastercomfig_exec/cfg/autoexec.cfg` to choose a preset to adjust
the config quality level for maximum performance, maximum quality, etc or to further tune the config for your computer's
hardware by selecting addons.

Having issues (like crashes or local servers not working where you can't move or shoot)? Check out some [troubleshooting instructions](https://github.com/mastercoms/tf2cfg/wiki/Troubleshooting).