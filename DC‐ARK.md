<p><b>Time Machine</b> allows you to boot 6.61 firmware and ARK-4 entirely from the Memory Stick&#8482;

<b>Despetar del Cementerio</b> allows to revive a bricked PSP when used in combination with a Pandora or Baryon Sweeper</p>

<p>
<b>What is Time Machine and DCC?<br>
Time Machine:</b> Loads cIPL off the Memory stick. Patches official firmware to redirect flash access to ms allowing firmwares to be loaded off the Memory Stick
<br>
<b>DDC:</b> Uses Time Machine to load 6.61 off the Memory Stick, provides an interface that allows for various actions to be performed including flashing ARK CFW/OFW.
</p>

<h3><u>Prerequisites</u></h3>

 1. This method only works for non-GO models. For GO models (05g) use <a href="https://github.com/PSP-Archive/ARK-4/wiki/DC%E2%80%90ARK%E2%80%90Maker">DC-ARK-Maker</a>

 2. You have to already be running <b>any</b> CFW to install DC-ARK.

 3. You have to have a `Pandora battery` or `Baryon Sweeper` to use this.


<h3><u>Setup & Install</u></h3>

1. <b>RECOMMENED</b> The Memory Stick need to have enough space for the boot sector. You can use <a href="https://dlhb.gamebrew.org/psphomebrew/psptool.7z">PSP Tool</a> to do so.

    <b>Note:</b> DC-ARK will error on writing ipl if you do not have enough space then this step will be <b>REQUIRED</b>

    <b>This will remove all data on your memory stick so <u>BACK IT UP FIRST!</u></b>
 
    1. Once you are in PSP Tool, click <code>Memory Stick Options</code>.
    2. <code>Format Memory Stick</code>.
    3. <code>Yes</code>. 

2. Open ARK4.zip unless already opened.

3. Download [Sony PSP Update 6.61](http://du01.psp.update.playstation.org/update/psp/image/us/2014_1212_6be8878f475ac5b1a499b95ab2f7d301/EBOOT.PBP)
<!--
    1. PSP GO users Download [Sony PSP Update 6.61](http://du01.psp.update.playstation.org/update/psp/image2/us/2014_1212_fd0f7d0798b4f6e6d32ef95836740527/EBOOT.PBP) here.
-->


4. Rename it to `661.PBP`

5. Connect PSP to PC

6. Put the `661.PBP` on the root of the Memory Stick.
<!--
7. Extract `DC-ARK` from within the PSP folder of ARK4.zip to `??:/PSP/GAME/` (`??` means depending on if you are using a PSP GO `ef0` or any other model `ms0`)
-->

7. Extract `DC-ARK` from within the PSP folder of ARK4.zip to `ms0:/PSP/GAME/` 

8. Safely unmount PSP from PC

9. On PSP, go to Game

10. Click on Memory Stick&#8482; 

11. Launch `ARK DC Installer`

12. Press the corresponding button to install `DC-ARK` and create a Magic Memory Stick&#8482;

13. On compatible models, use the `Advanced VSH Menu` setting `Convert Battery` to create a `Pandora` battery.

14. Using either a `Pandora` or an `Baryon Sweeper` with your newly created <code>Magic Memory Stick&#8482;</code> to boot into `Despetar del Cementerio`.

