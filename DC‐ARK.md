<p>
<b>What are TM and DC?<br>
Time Machine:</b> Loads cIPL off the Memory stick. Patches official firmware to redirect flash access to ms allowing firmwares to be loaded off the Memory Stick.
<br>
<b>Despertar del Cementerio:</b> Software for recovering from bricks. Uses Time Machine to load CFW off the Memory Stick, provides an interface that allows for various actions to be performed including flashing ARK CFW/OFW, backing up and restoring nand and booting CFW from memory stick.
</p>

<h3><u>Prerequisites</u></h3>

 - You have to have a `Pandora Battery` or `Baryon Sweeper` to use this.

 - You **can** have `6.61 ARK-4 cIPL` with new cIPL to boot into `DC ARK` by holding LT.


<h3><u>Setup & Install (PSP Method)</u></h3>

<b>** ONLY IF YOU GET IPL OUT OF SPACE DO NUMBER 1 ** </b>.

1. <b>OPTIONAL</b> The Memory Stick need to have enough space for the boot sector. This is usually the case for legit memory sticks, but not such case for genericly-formatted SD cards. You can use <a href="https://github.com/krazynez/psptool/releases/download/v169/psptool.zip">PSP Tool</a> to do so. There are ways to do this on PC via command line but we won't be covering that.

    <b>Note:</b> DC-ARK will error on writing ipl if you do not have enough space then this step will be <b>REQUIRED</b>

    <b>This will remove all data on your memory stick so <u>BACK IT UP FIRST!</u></b>
 
    1. Once you are in PSP Tool, click <code>Memory Stick Options</code>.
    2. <code>Format Memory Stick</code>.
    3. <code>Yes</code>.

2. Open ARK4.zip unless already opened.

3. Download [Sony PSP Update 6.61](http://du01.psp.update.playstation.org/update/psp/image/us/2014_1212_6be8878f475ac5b1a499b95ab2f7d301/EBOOT.PBP)

    1. PSP GO users Download [Sony PSP Update 6.61](http://du01.psp.update.playstation.org/update/psp/image2/us/2014_1212_fd0f7d0798b4f6e6d32ef95836740527/EBOOT.PBP) here.


    3a. If using a PSP 1K (1000) you can use 1.50 Kernel Addon Installer as well within the zip `PSP/ARK_150Addon` this will require 1.50 OFW. Place `ARK_150Addon` folder in `??0:/PSP/GAME/`

    3b. Download [Sony PSP Update 1.50](https://archive.org/download/psp_ofw_firmwares/PSP/150.PBP) here

    3c. Place `150.PBP` on the root of th  memory stick.

4. Rename it to `661.PBP`

    1. PSP GO users rename it to `661GO.PBP`

5. Connect PSP to PC

6. Put the `661.PBP` or `661GO.PBP` on the root of the Memory Stick.

7. Extract `DC-ARK` from within the PSP folder of ARK4.zip to `ms0:/PSP/GAME/` 

8. Safely unmount PSP from PC

9. On PSP, go to Game

10. Click on Memory Stick&#8482; 

11. Launch `ARK DC Installer`

12. Press the corresponding button to install `DC-ARK` and create a Magic Memory Stick&#8482;

13. On compatible models, use the `Advanced VSH Menu` setting `Convert Battery` to create a `Pandora` battery.

14. Using either a `Pandora` or a `Baryon Sweeper` with your newly created <code>Magic Memory Stick&#8482;</code> to boot into `Despetar del Cementerio`.

<h3><u>Setup & Install (PC Method)</u></h3>
Refer to this guide here for the PC method: <a href="https://github.com/PSP-Archive/ARK-4/wiki/DC%E2%80%90ARK%E2%80%90Maker">Magic Memory Creator</a>
