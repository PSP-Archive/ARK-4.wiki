<p>Works on Official Firmware 3.60 up to 3.74. Requires Henkaku/h-encore or any native hack</p>

<h3><u>Prerequisites</u></h3>

<ul>
    <li>Download both <code>NoPspEmuDrm_kern.skprx</code> and <code>NoPspEmuDrm_user.suprx</code> from <a href="https://github.com/LiEnby/NoPspEmuDrm/releases/latest">here</a></li>
    <p>Add these to you <code>config.txt</code></p>

```
*KERNEL
ur0:tai/NoPspEmuDrm_kern.skprx
*ALL
ur0:tai/NoPspEmuDrm_user.suprx
```
    
<li>Download VitaShell <a href="https://github.com/KuromeSan/VitaShell/releases">here</a></li>

</ul>

<h3><u>Setup & Install</u></h3>


1. Copy VitaShell.vpk to `ux0:/download` and install. You will have 2 VitaShell's remove the old one so you don't get confused.

2. Open the new VitaShell

3. Press select to connect to PC either via USB or FTP

4. Copy both the NoPspEmuDrm files to `ur0:tai/`

5. Open ARK4.zip unless already opened.

6. Copy `ARK_01234` folder to `ux0:pspemu/PSP/SAVEDATA/`

7. Copy `K.BIN` from `PSVita/Standalone/` in the zip file to `ux0:pspemu/PSP/SAVEDATA/ARK_01234/`

8. Copy NPUZ01234 from `PSVita/Standalone/` into `ux0:pspemu/PSP/GAME/`

9. In VitaShell make sure the top left says `home` under VitaShell X.XX

10. Press <code>&#9651;</code> then select <code>Refresh LiveArea&#8482;</code>

11. Safely unmount your Vita from your PC

12. Reboot Vita to implement the plugins.

13. Launch Bubble called `ARK`


