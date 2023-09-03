<p>Works on all 1K and early 2K models (those compatible with Pandora), <code>Testing Tool</code> and <code>Development Tool</code> firmware<b> ONLY</b></p>


<p>Classic cIPL will not install if not compatible with your PSP model. If your PSP is not compatible you can instead install <a href="https://github.com/PSP-Archive/ARK-4/wiki/Infinity">Infinity</a></p>

<p><b>What is cIPL?</b>
<br />
Patches OFW IPL to allow loading of custom modules that provide a CFW. </br>
Historically the only mechanism for loading a custom IPL was the so called "pandora block" a forged IPL block that appeared valid to the PSP. Only supported 01g/some 02g models.<br/>
New mechanism is the "reset exploit" but as a side effect the pre-ipl is unmapped and requires additional patching to allow the OFW IPL to load/decrypt later stages successfully.
</p>


<h3><u>Prerequisites</u></h3>
<ul><li>Please make sure you have done <a href="https://github.com/PSP-Archive/ARK-4/wiki/Installation_on_PSP">these</a> steps before proceding</li></ul>

<hr/>


<h3><u>Setup & Install</u></h3>
1. Open ARK4.zip unless already opened.

2. Connect PSP to PC

3. Extract `ARK cIPL` from within the PSP folder of ARK4.zip to `??:/PSP/GAME/` (`??` means depending on if you are using a PSP GO `ef0` or any other model `ms0`)

4. Safely unmount PSP from PC

5. On PSP, go to Game

6. Click on Memory Stick&#8482; 

7. Launch `ARK cIPL Flasher`

8. Press the corresponding button in the installation page to install or remove the cIPL patch.

9. Reboot your PSP afterward and verify you are still running ARK-4.

    1. Go to `Settings`
    
    2. `System Settings`

    3. `System Information`

    4. `System Software` should report `ARK 4.20.XX cIPL`

# <img src="res/system_settings.png" alt="System Settings"/>

