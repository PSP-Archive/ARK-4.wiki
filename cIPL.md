<p>new cIPL: Works on 1g, 2g and 3g models (1K, 2K and early 3K) <b>ONLY</b> and <b>ONLY</b> on 6.61.<br>
Does <b>NOT</b> work on Testing and Developement Tool firmwares.</p>

<p>classic cIPL: Works on 1g, and early 2g (Pandora-compatible models) <b>ONLY</b on 6.60 or 6.61.<br>
Works on Testing Tool firmware.</p>

<p>DevTool cIPL: Works on DTP-T1000 devkit models <b>ONLY</b on 6.60 Development Tool firmware</p>

<p><em>Unlike the classic cIPL, this method can not be easily uninstalled.<br>To revert the IPL to original use ChronoSwitch to reinstall OFW 6.61</em></p>

<p><b>What is cIPL?</b>
<br />
Patches OFW IPL to allow loading of custom modules that provide a CFW. </br>
Historically the only mechanism for loading a custom IPL was the so called "pandora block" a forged IPL block that appeared valid to the PSP. Only supported 01g/some 02g models.<br/>
New mechanism is the "reset exploit" but as a side effect the pre-ipl is unmapped and requires additional patching to allow the OFW IPL to load/decrypt later stages successfully.
</p>

<h3><u>Prerequisites</u></h3>
<ul><li>Please make sure you have done <a href="https://github.com/PSP-Archive/ARK-4/wiki/Installation_on_PSP">these</a> steps before proceding</li></ul

<hr/>


<h3><u>Setup & Install</u></h3>

<p>How to verify your model?</p>
1. Make sure ARK-4 is running.

2. Go to Settings on XMB

3. Go to `Custom Firmware Settings`

4. Enable `Hide MAC Address` to be the `XMB` option

5. Press `Select` and press `Reset VSH`

6. Once back on XMB go to Settings 

7. Go down to `System Settings`

8. Go down to `System Information`

9. Your PSP Model will be listed in the MAC Address location

    1. Example: `[ FW: 6.61 Model: 01g ]`

# <img src="res/system_settings_hidden_mac.bmp" alt="System Settins with hidden MAC"/>


<span><u><b>Installation</b></u></span>

<p>This will do both checking your PSP and Install if compatible</p>

1. Open ARK4.zip unless already opened.

2. Connect PSP to PC

3. Extract either `ARK_newIPL`, `ARK_classicIPL` or `ARK_DevTool_cIPL` from within the PSP folder of ARK4.zip to `??0:/PSP/GAME/` (`??` means depending on if you are using a PSP GO `ef0` or any other model `ms0`)

4. Safely unmount PSP from PC

5. On PSP, go to Game

6. Click on Memory Stick&#8482; 

7. Launch `6.61 ARK cIPL Flasher`

8. Press the corrisponding accept button to install.

9. Reboot your PSP afterward and verify you are still running ARK-4.

    1. Go to `Settings`
    
    2. `System Settings`

    3. `System Information`

    4. `System Software` should report `ARK 4.20.XX cIPL`

# <img src="res/system_settings.png" alt="System Settings"/>


