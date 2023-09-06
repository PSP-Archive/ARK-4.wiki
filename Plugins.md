<h5>There are 2 ways to install Plugins on ARK-4.</h5>

<br/>

<p><b>NOTE:</b> If coming from PRO/ME you can import your plugins from within the <code>Advanced VSH Menu</code><br/>the selection is called <code>Import Classic Plugins</code></p>

<p><b>Compatibility:</b> ARK should be compatible with every plugin made for PRO, with the exception of plugins that replace the VSH Menu (i.e. System Menu, Ultimate VSH Menu, etc). If you find a non-working plugin, please open an issue thread.

<h3><u>First Method (Easiest)</u></h3>

1. Connect your PSP/Vita to the computer

2. Copy your PSP Plugin(s)

    1. Copy your PSP Plugin to `??0:/SEPLUGINS/` if using a PSP (`??` means depending on if you are using a PSP GO `ef0` or any other model `ms0`)

    2. if you are using a Vita copy your plugin to `ux0:pspemu/SEPLUGINS`

3. Safely umount your PSP/Vita

4. Boot into ARK-4 (if not already)

5. Press `Select`

6. Either choice

    1. You can choose and boot into `Custom Launcher` option

    2. You can choose and boot into `Recovery Menu` option

7. Press <code>&#9651;</code> this will show the drop down menu. 

8. Navigate to `Files` tab

9. In the File Browser, navigate to `SEPLUGINS` folder.

10. Press your corresponding accept key to install the plugin.

11. You will get a menu that looks like this:

<img src="res/Custom_Launcher_Install_Plugin.png" alt="Custom Launcher Install Plugin" />

12. Depending on your plugin choose what section it applies to.

    1. If the plugin is used in mutliple locations i.e: GAME and VSH. Just repeat step 10 and choose the other option and it will be for both options.

13. You can either go to `XMB` or `Recovery Menu` to turn `On/Off` or `Uninstall` the Plugins.

<br />


<h3><u>Per-Game Plugin Install</u></h3>

1. In Custom Launcher press `L` Trigger on the Game Icon you would like to add a plugin to.

2. A menu will populate like this.

<img src="res/plugins/arkMenu/view_options.bmp" width="375"/>

3. Select `View info`

4. Should display something like this.

<img src="res/plugins/arkMenu/game_id.bmp" width="375"/>

5. Select `Game ID` with your corresponding accept button.

6. Press <code>&#9651;</code> and go to `Files` tab.

7. Go to the plugin you wish to add to the game you selected.

8. Select the plugin you should see a menu like this.

<img src="res/plugins/arkMenu/game_id_plugin.bmp" width="375"/>

9. Go down to `<GAME ID>` and select it.

10. A OSK should show showing the Game ID already in the text area like this.

<img src="res/plugins/arkMenu/psp_game_id_keyboard.bmp" width="375"/>

11. Press `Start` to accept the GAME ID

12. It will ask where to put your new plugin choice like this.

<img src="res/plugins/arkMenu/plugin_install_path.bmp" width="375"/>

13. Choose when path is your default location.

14. Start your game and enjoy your Game Specific plugin ;-)

15. How to disable you can just go the Plugins Manager on XMB or Recovery and disable the game specific plugin.


<br />


<h3><u>Second Method (Advanced)</u></h3>

<p><b>Video showing the setup as well <a href="https://www.youtube.com/watch?v=tDRINcqP7mQ&lc=Ugx3uSrR-eJ78FIM5T94AaABAg.9t9JsPjhLS49t9tE9OCmPh">here</a></b></p>

1. Create a text file called `PLUGINS.TXT` in either `??0:/SEPLUGINS/` or `??0:/PSP/SAVEDATA/ARK_01234/`

2. In your `PLUGINS.TXT` file you will use a Comma Seperated Value (CSV) format to include:
    
    1. runlevel

    2. path

    3. switch (on values include: 1, on, true, enabled) anything else will disable the plugin.

3. some examples:

    * game, ms0:/seplugins/cwcheat/cwcheat.prx, enabled

    * pops, ms0:/seplugins/cdda_enabler.prx, 1
    
    * vsh, ms0:/seplugins/cxmb.prx, true
    
    * ULUS10041, ms0:/seplugins/lcscheatdevice.prx, on

4. You can also enable plugins on more than one game
    
    * ULUS10041 ULES00502, ms0:/seplugins/cheatdevice_remastered.prx, on

5. You can also disable plugins for certain games

    * psp, ms0:/seplugins/cwcheat/cwcheat.prx, on     (this will enable on every PSP game)

    * ULUS10041 ULES00502, ms0:/seplugins/cwcheat/cwcheat.prx, off  (This will filter out GTA LCS (US) and  GTA VCS (EU))


