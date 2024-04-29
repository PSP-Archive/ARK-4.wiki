`IMPORTANT NOTE`: Infinity has been deprecated in favor of `cIPL` (https://github.com/PSP-Archive/ARK-4/wiki/cIPL).

<br>
<br>
<br>
<br>

<p>After you have ARK-4 launched and already running and want to not have to re-run ARK Loader ever reboot there (depending on your model) multiple ways to have a Permanent CFW.</p>
<p><u><b>This method works on all PSP Models</b></u></p>

<p style="color:#FF7F50;">If coming from another CFW it is <u><em>recommended</em> <b>NOT REQUIRED</b></u>  to use <a href="https://github.com/krazynez/Chronoswitch/releases/tag/v7.3">Chronoswitch</a> to revert back to 6.60/6.61 OFW (Official Firmware) to simplify the process.</p>

<h3><u>Prerequisites</u></h3>
<ul><li>Please make sure you have done <a href="https://github.com/PSP-Archive/ARK-4/wiki/Installation-on-PSP">these</a> steps before proceding</li></ul

<hr/>


<h3><u>Setup & Install</u></h3>

1. Open ARK.zip file is not already opened from previous step.

2. Connect PSP to PC

3. On the PSP filesystem make a directory (depending on model)

    1. For PSP GO: `ef0:/PSP/GAME/UPDATE`

    2. For any other model or if Internal Memory Card is not working on GO: `ms0:/PSP/GAME/UPDATE`

4. From ARK4.zip (depending on model) extract

    1. For PSP GO: `PSP/Infinity/EBOOT_GO.PBP` to the `UPDATE` folder **<u>RENAME IT TO EBOOT.PBP</u>**

    2. For any other model **NOT** including the GO: `PSP/Infinity/EBOOT.PBP` to the `UPDATE` folder.
    
        1. If you have a GO and your Internal storage (`ef0:`) is not working you must still use the `EBOOT_GO.PBP` file, just renamed to `EBOOT.PBP`

5. Safely unmount your PSP from the PC

6. Go over to GAME on XMB

7. Click on Memory Stick&#8482; 

8. Click on Infinity
    
    1. Install Infinity.

    2. <b>If upgrading from a previous Infinity version press right (DPAD) onces Infinity loads and update Infinity to 2.0.5.</b>

### Note: there is two ways to run Infinity if it crashes use the following.

#### ARK Loader before Infinity
1. After your PSP reboots, run ARK Loader again.

2. Once back on XMB rerun Infinity holding Start while it boots (Prevents Plugins from messing Infinity up)

3. If Infinity loads your good to continue to Step 9.

#### Infinity from OFW
1. After your PSP reboots, run Infinity.

2. Once Infinity loads continue to Step 9.

<br>

9. Click left on the DPAD

10. Go down to ARK-4 option and press X

11. Press HOME and return to XMB

12. Reboot your PSP afterward and verify you are still running ARK-4.

    1. Go to `Settings`
    
    2. `System Settings`

    3. `System Information`

    4. `System Software` should report <code>ARK 4.20.XX Infinity&#8734;</code>


# <img src=".res/system_settings_infinity.bmp" alt="System Settings with Infinity"/>


13. You now have permanent CFW. This will be persistence for ARK-4 updates so you can just update.
