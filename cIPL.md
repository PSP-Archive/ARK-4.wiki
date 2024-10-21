<p>ARK_cIPL: Works on every retail model (1K, 2K, 3K, Go and Street), testkits/CEX2DEX with 6.60 Testing Tool Firmware, and DTP-T1000 devkit models on 6.60 Development Tool Firmware<br>

<b>Note: For new cIPL 6.60 or 6.61 is required works on all PSP models. Classic cIPL works on both 6.60 and 6.61 on supported models.</b>

<p><b>What is cIPL?</b>
<br />
Patches OFW IPL to allow loading of custom modules that provide a CFW. </br>
Historically the only mechanism for loading a custom IPL was the so called "pandora block" a forged IPL block that appeared valid to the PSP. Only supported 01g/some 02g models.<br/>
New mechanism is the "reset exploit" but as a side effect the pre-ipl is unmapped and requires additional patching to allow the OFW IPL to load/decrypt later stages successfully.
</p>

<h3><u>Prerequisites</u></h3>
<ul>
<li>Remove Infinity if installed with <a href="https://github.com/krazynez/Chronoswitch/releases/latest">ChronoSwitch</a> before proceding</li>
<li>Please make sure you have done <a href="https://github.com/PSP-Archive/ARK-4/wiki/Installation-on-PSP">these</a> steps before proceding</li>
</ul>

<hr/>


<span><u><b>Installation</b></u></span>

<p>This will do both checking your PSP and Install if compatible</p>

1. Open ARK4.zip unless already opened.

2. Connect PSP to PC

3. Extract `ARK_cIPL` from within the PSP folder of ARK4.zip to `??0:/PSP/GAME/` (`??` means depending on if you are using a PSP GO `ef0` or any other model `ms0`)

4. Safely unmount PSP from PC

5. On PSP, go to Game

6. Click on Memory Stick&#8482; 

7. Launch `ARK cIPL Flasher`

8. Press the corrisponding accept button to install.

9. Reboot your PSP afterward and verify you are still running ARK-4.

    1. Go to `Settings`
    
    2. `System Settings`

    3. `System Information`

    4. `System Software` should report `ARK 4.20.XX cIPL`

# <img src=".res/system_settings.bmp" alt="System Settings"/>


