### Custom Firmware Settings

You can use the XMB and/or the Recovery Menu to easily handle CFW settings. Depending on your region you might have them in `Game` or `Extras` category.
However if you prefer you can also manually handle the settings yourself.

#### Settings and what they do (Some settings are model specific and will only show on models that it supports)
<table>
<tr style="text-align: center;">
    <th>Name</th>
    <th>Description</th>
<tr>
<tr>
    <td>USB Charge</td>
    <td>Allows charging via in all runlevels (PSP MUST BE ON).</td>
<tr>
    <td>Overclock</td>
    <td>Sets the CPU to 333MHz and BUS to 166MHz.</td>
</tr>
<tr>
    <td>Power Save</td>
    <td>Sets the CPU to 133MHz and the BUS to 66MHz.</td>
</tr>
<tr>
    <td>Balanced Clock Speed</td>
    <td>Forces the CPU clock to 222MHz and the BUS to 111MHz.</td>
</tr>
<tr>
    <td>Autoboot Launcher</td>
    <td>Boot into Custom Launcher (ARK Menu) instead of XMB.</td>
</tr>

<tr> <td>Use Extra Memory</td>
    <td>Enables extra memory on all models besides 1K. By default it is set to "Auto", meaning that it will only be enabled on certain homebrew (in EBOOT format) that require it, but will be disabled otherwise (i.e retail PSP games). When set to "Forced" it will be enforced on every homebrew and retail PSP games. Extra RAM is never enabled on PS1 or XMB.</td>
</tr>
<tr>
    <td>Memory Stick Speedup</td>
    <td>Allows caching to speed reading from Memory Stick.</td>
</tr>
<tr>
    <td>Inferno Cache</td> 
    <td>Enables cache for Inferno Driver, improving performance in some games.</td> 
</tr>

<tr>
    <td>Skip Sony Logos</td>
    <td>Skips Coldboot and/or Gameboot logos</td>
</tr>
<tr>
    <td>Hide PIC0 and PIC1</td>
    <td>Removes displaying PIC0 and PIC1 on XMB allowing quicker response time.</td>
</tr>

<tr>
    <td>Hide MAC Address</td>
    <td>Hide MAC Address, will instead display base firmware, Model and Generation.</td>
</tr>
<tr>
    <td>Hide DLC</td>
    <td>Hide DLC from showing up as duplicate games.</td>
</tr>
<tr>
    <td>Turn off LEDs</td>
    <td>Turns off LEDs to save some power and/or not be blinding at night.</td>
</tr>
<tr>
    <td>Disable UMD Drive</td>
    <td>Disables the UMD Drive to prevent homebrew from using it consuming power.</td>
</tr>
<tr>
    <td>Disable Analog Stick</td>
    <td>Disables the Analog Stick.... yep.</td>
</tr>
<tr>
    <td>VSH Region</td>
    <td>Changes the region percieved by VSH (the XMB). Allows to unlock region-specific apps and features.</td>
</tr>
<tr>
    <td>UMD Region</td>
    <td>Changes the region of the UMD drive. Allows to play region locked UMD movies.</td>
</tr>
<tr>
    <td>QA Flags</td>
    <td>Tricks the console into thinking it has the `QA Flags` enabled. This makes the `Debug` settings appear in the `XMB`. Though pretty much useless, it still looks cool.</td>
</tr>
</table>

<table>
<tr>
    <th colspan="2" style="text-align: center;">PSP Go Specific Settings</th>
</tr>
<tr>
    <th>Name</th>
    <th>Description</th>
<tr>
    <td>Disable PSP Go Pause</td>
    <td>Disables the pause game feature.</td>
</tr>
<tr>
    <td>Prevent hibernation deletion on PSP Go</td>
    <td>Prevent user from deleting hibernation file.</td>
</tr>
<tr>
    <td>Old Plugins on PSP Go</td>
    <td>Enables old plugins support on PSP Go (redirects ms0 to ef0)</td>
</tr>
</table>
Note: PSP Go `Pause Feature` will be automatically `disabled` when either `Extra RAM` or `Inferno Cache` are `enabled`.

### Game Section

![XMB Custom Firmware Settings GAME](.res/screenshots/xmb_cfw_settings_game.bmp "XMB Custom Firmware Settings GAME")

![XMB Custom Firmware Settings GAME list](.res/screenshots/xmb_cfw_settings_game_list.bmp "XMB Custom Firmware Settings GAME list")

### Extras Section

![XMB Custom Firmware Settings EXTRAS](.res/screenshots/xmb_cfw_settings_extras.bmp "XMB Custom Firmware Settings EXTRAS")

![XMB Custom Firmware Settings EXTRAS list](.res/screenshots/xmb_cfw_settings_extras_list.bmp "XMB Custom Firmware Settings EXTRAS list")

### Recovery Custom Firmware Settings

![Recovery Custom Firmware Settings](.res/screenshots/recovery_cfw_settings.png "Recovery Custom Firmware Settings")
