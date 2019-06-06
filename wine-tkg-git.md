Wine-tkg-git is a PKGBUILD for custom wine builds creation. It can also build clean plain wine or wine-staging.

## CONFIGURATION
The customization takes place in config files.

The default config file is next to the PKGBUILD and called "customization.cfg". You can edit it directly or create your own modified copy in a custom path (`~/config/frogminer/wine-tkg.cfg` by default). You only need to add the options you want to customize. The missing ones will use the default settings found in `customization.cfg`.

If you want to use patches that aren't already provided by wine-tkg-git, you can add them to the `wine-tkg-userpatches` directory and follow the rules detailed [HERE](https://github.com/Tk-Glitch/PKGBUILDS/tree/master/wine-tkg-git/wine-tkg-userpatches).