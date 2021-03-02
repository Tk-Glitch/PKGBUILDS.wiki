Wine-tkg-git is a PKGBUILD for custom wine builds creation. It can also build clean plain wine or wine-staging.

## CONFIGURATION
The customization takes place in config files.

The default config file is next to the PKGBUILD and called "customization.cfg". You can edit it directly or create your own modified copy in a custom path (`~/config/frogminer/wine-tkg.cfg` by default). You only need to add the options you want to customize. The missing ones will use the default settings found in `customization.cfg`.

If you want to use patches that aren't already provided by wine-tkg-git, you can add them to the `wine-tkg-userpatches` directory and follow the rules detailed [HERE](https://github.com/Tk-Glitch/PKGBUILDS/tree/master/wine-tkg-git/wine-tkg-userpatches).

## DEPENDENCIES
On Arch and other pacman distros, the PKGBUILD will resolve the required dependencies for you.

-----

**For Debian, Ubuntu and derivatives:**

**Debian based OSes have extremely poor multilib support, requiring a quirky workaround (which is handled in our build system)**

!! note: Pop!_OS is the worst at this, and can't build lib32-wine in a multilib env currently. !!

In your customization.cfg (proton-tkg.cfg for proton-tkg) or external config file, set the following:
```
# Set to the distro of your choice to attempt dependency resolution. Valid options are "debuntu" (for debian, ubuntu and similar), "fedora" or "archlinux".
_nomakepkg_dep_resolution_distro="debuntu"
```

-----

**For Fedora and derivatives:**

In your customization.cfg (proton-tkg.cfg for proton-tkg) or external config file, set the following:
```
# Set to the distro of your choice to attempt dependency resolution. Valid options are "debuntu" (for debian, ubuntu and similar), "fedora" or "archlinux".
_nomakepkg_dep_resolution_distro="fedora"
```

-----