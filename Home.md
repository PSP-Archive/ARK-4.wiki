
<img src=".res/LOGO.PNG" alt="ARK-4 Header" width="600"  style="margin-left: 30%;"/>

<p style="text-align: center;"><em>Welcome to the d<u style="color: red;">ARK</u></em> side</p>

<p style="font-weight:bold; text-decoration: underline; text-align:center;">Please utilize the <code style="font-weight: bold;">Quick Links</code> references for all documentation purposes</p>
<p style="font-weight:bold; text-decoration: underline; text-align:center; color: blue;">Join the <a style="color: blue;" href="https://discord.gg/bePrj9W">PSP Homebrew Community Discord</a></p>
<p style="font-size: 14px; text-align: center;">We are located in the <u>#ark-cfw channel</u></p>
<p>This Wiki is 100% ideology-free!</p>

# Featureset
- `Core` system for unsigned code execution heavily updated from traditional CFW with robust patching algorithms and improved API.

- Heavily optimized `Inferno 2` Driver compatible with all known PSP formats (ISO, CSO, ZSO, JSO, CSOv2 and DAX).

- `Popcorn` controller for custom PS1 games with support for external configuration files that allows easy fixing of games.

- Built-in anti-CFW engine `Stargate`, fixes some protections and bugs in games. Compatible with NoDRM plugins.

- `Plugin` support for PSP games and homebrew, PS1 games and VSH (XMB), including the ability to enable and disable plugins per-game.

- Improved support for `UMD Video` by including UMD region changer for playback of region locked discs and native support of UMD Video ISO in the XMB.

- Compatible with all `PSP` models on firmwares `6.60` and `6.61`.

- Compatible with all `PS Vita` models on firmware `2.10` up to `3.74` OFW or Henkaku, including support for the `Adrenaline` pspemu mod.

- Compatible with `6.60 Testing Tool` and `6.60 Development Tool` firmwares for testkit and devkit units (inlcuding `CEX2DEX` converted units).

- Updated `cIPL` compatible with all PSP models, including toolkits, for truely permanent CFW.

- Can be fully installed and booted on memory stick via `Time Machine`.

- Can be used to unbrick any PSP model using `Despertar del Cementerio Version 10` in combination with a `Pandora Battery` or `Baryon Sweeper`.

- Resistant to `bricks`, easy to recover from bad configurations, various recovery methods including being able to load `DC` via `cIPL` without any special device.

- `Custom game launcher` with built-in file browser, FTP, plugin installer and more. Useful when the XMB isn't available or lacks a certain feature.

- Built-in extensions allow the CFW to be managed entirely via the `XMB`.

- Compatible with `PRO Online` and `Xlink Kai`.

- Compatible with `Legacy Homebrew` via eLoader, Leda Plugin or the 1.50 Kernel Addon, including the classic KXploit naming format.

- Can Dual-Boot with 1.50 firmware on certain models via the 150 Kernel Addon.

- `OTA` updates. Fully updateable via the internet.

# Installation Types

<table>
    <tr style="text-align:center;">
        <th>Device</th>
        <th>Type</th>
        <th>Loader</th>
        <th>ARK_01234</th>
        <th>Files on Flash</th>
    </tr>
    <tr style="text-align:center;">
        <td>PSP</td>
        <td>Live</td>
        <td>FinalSpeed</td>
        <td>Yes</td>
        <td>6</td>
    </tr>
    <tr style="text-align:center;">
        <td>PSP</td>
        <td>Standard</td>
        <td>cIPL</td>
        <td>Yes</td>
        <td>6</td>
    </tr>
    <tr style="text-align:center;">
        <td>PSP</td>
        <td>Full</td>
        <td>cIPL</td>
        <td>Yes</td>
        <td>11</td>
    </tr>
    <tr style="text-align:center;">
        <td>PSP</td>
        <td>Classic</td>
        <td>cIPL</td>
        <td>No</td>
        <td>11</td>
    </tr>
    <tr style="text-align:center;">
        <td>PSP</td>
        <td>Light</td>
        <td>cIPL</td>
        <td>No</td>
        <td>6</td>
    </tr>
    <tr style="text-align:center;">
        <td>PSP</td>
        <td>DC</td>
        <td>Time Machine</td>
        <td>Yes</td>
        <td>-</td>
    </tr>
    <tr style="text-align:center;">
        <td>Vita</td>
        <td>Standalone (ePSP)</td>
        <td>ChovySign+PBOOT</td>
        <td>Yes</td>
        <td>-</td>
    </tr>
    <tr style="text-align:center;">
        <td>Vita</td>
        <td>Standalone (ePSX)</td>
        <td>ChovySign+ps1cfw_enabler</td>
        <td>Yes</td>
        <td>-</td>
    </tr>
    <tr style="text-align:center;">
        <td>Vita</td>
        <td>Hybrid (vPSP)</td>
        <td>Adrenaline</td>
        <td>Yes</td>
        <td>-</td>
    </tr>
</table>


# Key Combos

<table>
    <p><em>Some combos only work with permanent CFW</em></p>
    <tr style="text-align:center;">
        <th>Key Combos</th>
        <th>Event</th>
        <th>Availability</th>
    </tr>
    <tr>
        <td>L+R+Down+Select</td>
        <td>Fast exit to VSH</td>
        <td>Anytime</td>
    </tr>
    <tr>
        <td>L+R+Down+Start</td>
        <td>Fast exit to Custom Launcher</td>
        <td>Anytime</td>
    </tr>
    <tr>
        <td>L2+R2+Down+Start</td>
        <td>Fast exit to Custom Launcher</td>
        <td>Anytime (ARK-X)</td>
    </tr>
    <tr>
        <td>L1+R1+Down+Start</td>
        <td>Fast exit to Custom Launcher</td>
        <td>Anytime (ARK-X VitaTV)</td>
    </tr>
    <tr>
        <td>HOME</td>
        <td>Boot OFW</td>
        <td>Reset/Power on</td>
    </tr>
    <tr>
        <td>Start</td>
        <td>Plugins disabled</td>
        <td>Reset/Power on/booting game</td>
    </tr>
    <tr>
        <td>Select</td>
        <td>Settings disabled</td>
        <td>Reset/Power on/booting game</td>
    </tr>
    <tr>
        <td>R</td>
        <td>Boot Recovery</td>
        <td>Reset/Power on</td>
    </tr>
    <tr>
        <td>L</td>
        <td>Boot DC-ARK</td>
        <td>Reset/Power on (PSP with new cIPL)</td>
    </tr>
    <tr>
        <td>Select</td>
        <td>VSH Menu</td>
        <td>XMB/VSH</td>
    </tr>
    <tr>
        <td>L+R+Select</td>
        <td>Force open VSH Menu</td>
        <td>XMB/VSH</td>
    </tr>
</table>
