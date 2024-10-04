<p>Allows ARK-4 to be ran entirely from flash, allowing you to remove the entire <code>ARK_01234</code> folder and/or the Memory Stick&#8482;</p>

<p>Please note, ARK-4 will run in a <code>Classic</code> mode doing this if no <code>ARK_01234</code> or Memory Stick&#8482; are found. This is equivalent to other CFW's such as PRO or ME. ARK-4 in this state will have a classic recovery menu, PRO Shell is used as a replacement for the default Custom Launcher, including plugins manager and CFW settings. Updater server file will be stored in <code>flash1:/UPDATER.TXT</code></p>

<p>CFW Settings and other CFW files are installed in <code>??0:/SEPLUGINS/</code>, which is used as the default ARK path when no <code>SAVEDATA</code> folder is available.

<p>If you run ARK Updater, the <code>ARK_01234</code> folder will be re-created and ARK will go back to using the files stored in this savedata folder as long as it's available. If the memory stick is removed or the savedata folder deleted then ARK will go back to `Classic` mode.

<h3><u>Prerequisites</u></h3>

<ul><li>Please make sure you have done <a href="https://github.com/PSP-Archive/ARK-4/wiki/Installation-on-PSP">these</a> steps before proceding</li></ul>

<h3><u>Setup & Install</u></h3>

1. Download latest release <a href="https://github.com/PSP-Archive/ARK-4/releases/latest">here</a> (Unless already downloaded)

2. Open ARK4.zip (Unless already opened/extracted)

    1. If you do not have a zip program to extract zip files look into 7zip/peazip for Windows, or p7zip for *nix.

3. Connect PSP to PC

4. Copy `ARK_Full_Installer` from the `PSP/` folder located in the zip file to `??0:/PSP/GAME/` (`??` means depending on if you are using a PSP GO `ef0` or any other model `ms0`)

5. Run the installer while running ARK-4 (can be within live ARK-4 CFW).

6. There are options that will dynamically change depending on your model. We added `fatms371_mod` to Full Flash Installer ( FFI ) for 1K's and 2K's as well.
