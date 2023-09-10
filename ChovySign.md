<p>Works on Official Firmware 2.10 up to 3.74. Does not require Henkaku/h-encore or any native hack, however you might need henkaku/h-encore to faciliate the installation process, but will not be needed afterwards.</p>

<p><em>Note: There may be some issues if you try using ChovySign while having DLC for the game installed.</em></p>


<h3><u>Prerequisites</u></h3>

<ul>
    <li>On your PC Download <a href="https://silica.codes/SilicaAndPina/chovy-sign">ChovySign</a></li>
    <li>On youre PC Download the latest ARK-4 version: <a href="https://github.com/PSP-Archive/ARK-4/releases/latest">here</a>
    <li>On youre PC Download the latest psvimgtool version: <a href="https://github.com/yifanlu/psvimgtools/releases/latest">here</a>
    <li>On your Vita download a PSP game/demo from the PSN, the free demo of Ape Quest or LocoRoco Midnight Carnival is recommneded.</li>
</ul>

<h3><u>Setup & Install</u></h3>

1. Connect your Vita to the PC using Content Manager (<a href="https://github.com/codestation/qcma/releases/tag/v0.4.1">QCMA</a> is highly recommended to do this with).

2. Copy the official PSP/PS1 Game to your PC using the Content Manager.

3. Open chovy-sign2

4. select either PSP or PS1 and click the "Get Keys" button.

5. click "EBOOT.PBP method".

6. Select the Game you copied.

7. click on select "Content Manager" backup
    
    1. You will see the RIF and KEY fields populate

8. Open ARK4.zip file and extract the contents to your PC. Remember where you extracted it to.

9. Copy `K.BIN` located in `PSVita/Standalone` into `ARK_01234` located in the root of the extracted zip file folder.

10. Select the `ark_loader.iso` located in the extracted ARK4.zip in `/PSVita/Standalone`

11. Click "go"

12. This will generate an installable `ARK Loader` in the Content Manager folder as `NPUZ01234` <br>(i.e `/Documents/PS Vita/PGAME/xxxxxxxxxxxxxxxx/NPUZ01234`)<br><b><em>Note: `xxxxxxxxxxxxxxxx` is a placeholder put remember the actual path.</em></b>

13. Insert the actual `xxxxxxxxxxxxxxxx` string from above <a href="http://cma.henkaku.xyz/">here</a>
    
    1. If the AID is valid, it will yield a key that you can now use to decrypt/re-encrypt your game.

14. Decrypt the game backup by executing the following command in your command line/terminal. <b>You <u>MUST</u> be located in the NPUZ01234 folder</b>

    * command: `psvimg-extract -K YOUR_KEY_PROVIDED_BY_WEBSITE_LINK game/game.psvimg game_dec`

15. Use the `PBOOT.PBP` file provided in the `ARK` download under the `/Vita/Standalone/NPUZ01234/` folder.

    1. Copy the `PBOOT.PBP` to `game_dec/ux0_pspemu_temp_game_PSP_GAME_YYYYZZZZZ/`

        1. If there already is a `PBOOT.PBP` overwrite it with ARK's.

16. Now re-encrypt the backup, again <b>You <u>MUST</u> be located in the NPUZ01234 folder</b>

    * command: `psvimg-create -n game -K YOUR_KEY game_dec game`

17. Copy `ARK_01234` from the extracted zip file folder to the `/Documents/PS Vita/PSAVEDATA/xxxxxxxxxxxxxxxx/` folder.

18. Remove `game_dec`, then Refresh Database in the Content Manager settings (QCMA)

19. Copy the modifed backup and the ARK savedata folder from the PC to the Vita with the Content Manager. If done succesfully you will see a diffrent icon called <em>ARK Loader</em>, if you rebuild the database in the recovery mode it will also change the bubble look.

