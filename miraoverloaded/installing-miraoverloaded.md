---
title: Installing MiraOverloaded
nav_order: 1
description: "How to install the Among Us mod MiraOverloaded with Starlight PC, or manually on Steam, Epic Games, the Microsoft Store, Itch.io and Linux."
parent: MiraOverloaded
permalink: /miraoverloaded/installing-miraoverloaded/
---

There are two main ways to install MiraOverloaded, depending on which download you decide to choose from the [Releases page](https://github.com/SabotagedAU/MiraOverloaded/releases).

<table>
    <thead>
        <tr>
            <th>Filetype</th>
            <th>Includes</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td class="text-center">
                <img src="/assets/misc/icons/zipfile.svg" style="width: 35%; height: auto;" alt="ZIP file" />
                <figcaption>ZIP file (.zip)</figcaption>
            </td>
            <td>
                <strong>This is the easiest way</strong>. It includes Town of Us: Mira and everything else you need to go from a vanilla install of Among Us to a modded install with MiraOverloaded. If you don't have Town of Us: Mira yet, <strong>download the ZIP file</strong> and follow the instructions below.
            </td>
        </tr>
        <tr>
            <td class="text-center">
            <img src="/assets/misc/icons/dllfile.svg" style="width: 35%; height: auto;" alt="DLL file" />
            <figcaption>DLL file (.dll)</figcaption>
            </td>
            <td>
                This is just MiraOverloaded. Use this if you use a mod manager such as Starlight PC, or already have Town of Us: Mira installed.
            </td>
        </tr>
    </tbody>
</table>

## ZIP Install
1. Download the ZIP from the [Releases page](https://github.com/SabotagedAU/MiraOverloaded/releases)
2. Follow whatever [Town of Us: Mira install guide](https://au-avengers.github.io/docs.toum.gg/docs/install/intro) fits for your platform. Instead of using the Town of Us: Mira ZIP, use the MiraOverloaded ZIP instead; all the steps stay the same besides the file they use.
3. Launch the game and verify that the **Sabotaged Among Us Modding** logo shows up on the loading screen. If it doesn't, see [Troubleshooting]({{ '/miraoverloaded/troubleshooting/' | relative_url }}).

You don't need to download the DLL or follow any of the steps below.

## DLL

*(You can ignore this section if you followed the ZIP steps above)*

{: .note }
> The rest of this guide assumes you have already downloaded the [MiraOverloaded DLL](https://github.com/SabotagedAU/MiraOverloaded/releases). If you are having trouble downloading the DLL, see [Troubleshooting]({{ '/miraoverloaded/troubleshooting/#i-cant-download-the-dll' | relative_url }}).

{: .warning }
> Unless you are using Starlight PC, you must also have already installed [Town of Us: Mira](https://github.com/AU-Avengers/TOU-Mira).

### Best Method: Starlight PC (Windows & Linux)

{: .info-title }
> PREREQUISITE
>
> You must already have Among Us installed on a platform such as Steam or Epic

Starlight PC is a mod manager/launcher from the [All Of Us Mods](https://github.com/All-Of-Us-Mods) team, and it works on Windows and Linux natively. It is made by the same team that made [MiraAPI](https://github.com/All-Of-Us-Mods/MiraAPI) and the [Android Starlight](https://play.google.com/store/apps/details?id=dev.allofus.starlight&hl=en_US) app.

Note that manual install methods are still listed below, however this is generally the best way to install Among Us mods.

1. Install [Starlight PC](https://github.com/All-Of-Us-Mods/Starlight-PC) from the [Releases page](https://github.com/All-Of-Us-Mods/Starlight-PC/releases/latest)
2. Install the app, and open the `Library` tab. Create a new profile for MiraOverloaded
3. Install **Town Of Us: Mira** from the `Explore` page in the Starlight app, making sure it installs into the new profile
4. In the new profile, click `Add DLL` and find the MiraOverloaded DLL you should have already downloaded
5. Launch the profile and verify that the **Sabotaged Among Us Modding** logo shows up on the loading screen. If it doesn't, see [Troubleshooting]({{ '/miraoverloaded/troubleshooting/' | relative_url }}).


### Steam
1. Right-click Among Us in your steam library.
2. Click `Manage` > `Browse Local Files`
3. In File Explorer, navigate to your `Common` folder. You can find this folder by looking at the top of File Explorer. Click the red square in the image below: ![common-folder-nav]({{ '/assets/common-folder-nav.png' | relative_url }})
4. Locate your Among Us install that includes Town of Us Mira.
5. Once inside of your TOU install, navigate to `BepInEx` > `Plugins`. You should see your mod files, including Mira itself, and various bundles.
6. Move `MiraOverloaded.dll` into this folder.
7. Relaunch the game and verify that the **Sabotaged Among Us Modding** logo shows up on the loading screen. If it doesn't, see [Troubleshooting]({{ '/miraoverloaded/troubleshooting/' | relative_url }}).

### Epic Games

{: .warning }
> Make sure that you have not only installed [Town of Us: Mira](https://github.com/AU-Avengers/TOU-Mira), but also [EpicGamesStarter](https://github.com/whichtwix/EpicGamesStarter/releases/tag/1.1.0).
> Verify that it works and that you can launch base TOU Mira.
> You do not need this if you are using an alternate Epic launcher such as Heroic or Legendary.

1. Make sure you've disabled auto-updating on Among Us. You can do this by uninstalling Among Us from your Epic library and during re-install uncheck the auto update option.
2. Navigate to wherever you have Among Us installed. This will be different for everyone due to EpicGamesStarter/Heroic.
3. Ensure that your install has TOU installed.
4. Once inside of your TOU install, navigate to `BepInEx` > `Plugins`. You should see your mod files, including Mira itself, and various bundles.
5. Move `MiraOverloaded.dll` into this folder.
6. Relaunch the game and verify that the **Sabotaged Among Us Modding** logo shows up on the loading screen. If it doesn't, see [Troubleshooting]({{ '/miraoverloaded/troubleshooting/' | relative_url }}). We do get the most problems with Epic users, unfortunately.

### Microsoft Store/Xbox App
1. Open the Xbox App, right click Among Us and click `Manage`
2. Go to the **Files** tab > `Browse...`
3. Go to the `Content` folder within the **Among Us** folder. Make sure you've already installed [Town of Us: Mira](https://github.com/AU-Avengers/TOU-Mira) inside this folder.
4. Once inside of your TOU install, navigate to `BepInEx` > `Plugins`. You should see your mod files, including Mira itself, and various bundles.
5. Move `MiraOverloaded.dll` into this folder.
6. Relaunch the game and verify that the **Sabotaged Among Us Modding** logo shows up on the loading screen. If it doesn't, see [Troubleshooting]({{ '/miraoverloaded/troubleshooting/' | relative_url }}).

### Itch.io
1. In your Itch.io library, right-click Among Us, then click `Manage` > `Open folder in explorer`
2. Find the Among Us folder that you have installed [Town of Us: Mira](https://github.com/AU-Avengers/TOU-Mira) to.
3. Once inside of your TOU install, navigate to `BepInEx` > `Plugins`. You should see your mod files, including Mira itself, and various bundles.
4. Move `MiraOverloaded.dll` into this folder.
5. Relaunch the game and verify that the **Sabotaged Among Us Modding** logo shows up on the loading screen. If it doesn't, see [Troubleshooting]({{ '/miraoverloaded/troubleshooting/' | relative_url }}).

### Linux/MacOS
There are various ways to get mods on both of these platforms. 
1. Join the [Town Of Us Discord Server](https://discord.com/invite/town-of-us) and look for the channel labeled [`#🌎│mira-information`](https://discord.com/channels/890249154402586734/1377177841967566949). Use the guides here to install the base mod. Town of Us: Mira's website now has [Linux and Mac guides](https://au-avengers.github.io/docs.toum.gg/docs/install/intro) too, if you'd rather not use Discord.
2. After you are done installing, navigate inside of your TOU install. 
3. From here, navigate to `BepInEx` > `Plugins`. You should see your mod files, including Mira itself, and various bundles.
4. Move `MiraOverloaded.dll` into this folder.
5. Launch the game and verify that the **Sabotaged Among Us Modding** logo shows up on the loading screen. If it doesn't, see [Troubleshooting]({{ '/miraoverloaded/troubleshooting/' | relative_url }}).

## Android
MiraOverloaded is not available on [Starlight](https://allofus.dev/starlight/) which is currently the only mod launcher for Android devices. Support for Starlight is planned eventually.

## IOS, Console
Neither of these platforms are supported by [Town of Us: Mira](https://github.com/AU-Avengers/TOU-Mira) and therefore are not supported by MiraOverloaded.
