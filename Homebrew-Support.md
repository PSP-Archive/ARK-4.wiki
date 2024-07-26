ARK-4 has full support for launching unsigned homebrew, either directly from the XMB or via the Custom Launcher.
All usermode homebrew since FW `3.71` onwards work fine, while kernelmode homebrew might require a `6.60` build.

There is also a fair amount of support for legacy `1.50` homebrew, including those formatted using the `kxploit` naming scheme.
However being able to launch these homebrew requires installing the Leda plugin (see https://github.com/PSP-Archive/ARK-4/wiki/Recommended-Plugins).

Homebrew must be installed on `/PSP/GAME/` to be launchable by the XMB and Custom Launcher, however the Custom Launcher also adds support for using `/PSP/APPS/` and `/PSP/VHBL/` as folders to store your homebrew, this is done for backwards compatibility with homebrew installed using the TN-CEF, ARK-2 and VHBL formats, this includes using `wmenu.bin`, `VBOOT.PBP` and `FBOOT.PBP` as alternatives to `EBOOT.PBP`.

Note: There is no support for `/PSP/GAME150/`, homebrew using the `kxploit` format can be installed on `/PSP/GAME/` instead, there is no need to separate them from regular homebrew, ARK will detect them just fine either on the XMB or CL.