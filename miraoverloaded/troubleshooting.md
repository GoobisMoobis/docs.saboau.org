---
title: Troubleshooting
nav_order: 5
description: "Fix common problems that occur while installing MiraOverloaded for Among Us."
parent: MiraOverloaded
permalink: /miraoverloaded/troubleshooting/
---

# Troubleshooting

<!-- "Important" admonition -->
<blockquote class="important">
<p>
    The best place to get help is our <a href="https://discord.saboau.org">Discord</a>. If you join and open a ticket, you can get live support from us, which will do much better than anything we could ever write out on a wiki page. This page only covers the basics; if it doesn't fix your problem, please ask us!
</p>
<small>
    <i>
        (If you can't get the base <a href="https://github.com/AU-Avengers/TOU-Mira">Town of Us: Mira</a> to work, ask in the <a href="https://discord.com/invite/town-of-us">Town Of Us Discord Server</a> instead)
    </i>
</small>
</blockquote>

## Finding LogOutput.log
`LogOutput.log` is a file that is created by the mod loader BepInEx, and it lists everything that every single mod did. It is the most useful asset you have to determine what went wrong.

{: .tip }
> This is also the file that we will ask for if you join the [Discord](https://discord.saboau.org) for extra support; oftentimes fixing a problem simply comes down to who can read this log better.
>
> If you join the discord and open a ticket for support, make sure you already have this file ready.

1. Open your modded Among Us folder. If you're on Starlight PC, make sure to choose your MiraOverloaded profile; every profile has a different log.
2. Open the `BepInEx` folder.
3. `LogOutput.log`. should be in this folder. If you don't see the `.log` part, don't worry, this is usually due to a Windows file explorer setting. As long as you see `LogOutput`, you're fine.

{: .warning }
> The log is replaced every time you launch the game. If something goes wrong, copy the log **before** you launch the game again.

{: .info }
> Logs contain folder paths, which may include your username.

### The game's own log
Among Us also creates its own log, which can be useful in the event of a game crash to figure out what went wrong. It is named `Player.log`, and the one from the previous launch is named `Player-prev.log`.

| System | Folder |
| --- | --- |
| Windows | `%USERPROFILE%\AppData\LocalLow\Innersloth\Among Us` |
| Linux (Steam) | `steamapps/compatdata/945360/pfx/drive_c/users/steamuser/AppData/LocalLow/Innersloth/Among Us` |

On Windows, you can paste that path into the address bar of File Explorer, or run the shortcut `Win + R`, paste it in, and hit enter. Either way, it will take you to the correct folder.

## I can't download the DLL
Mods are stored in files called DLL files. Even if the DLL file is completely safe, most web browsers and antivirus programs are suspicious of them. Although this is perfectly logical to protect users, it is also very annoying and can make it hard to download MiraOverloaded.

{: .warning }
> Only download MiraOverloaded from our [Releases page](https://github.com/SabotagedAU/MiraOverloaded/releases). Downloading it from anywhere else CAN be dangerous.

### My browser says the file is dangerous
Open the list of downloads in your browser, find `MiraOverloaded.dll`, and choose to keep it. Usually this is by clicking a hamburger menu and finding the option to keep the file.

### Windows Defender removes the file
If you get a notification from Windows Defender or a similar antivirus program saying that "a threat was removed" whenever you download the file or try to move it into your modded Among Us folder, it has most likely been nuked by said antivirus.

1. Open **Windows Security** and look for its protection history. If you're using another antivirus, most likely they will have a similar history-type list.
2. Find `MiraOverloaded.dll`
3. Allow/restore that file. If it doesn't come back, download it again.

{: .important }
> If you have any questions about the mod being blocked by an antivirus, or are questioning a warning, do not hesitate to join our [Discord](https://discord.saboau.org). We will be happy to answer any questions or walk you through antivirus issues.

<h1>The <img src="/assets/logo.png" alt="SaboAU logo" style="height: 2.5em; width: auto; vertical-align: middle;" /> logo doesn't show up</h1>

This means that MiraOverloaded didn't load. Start with [your log](#finding-logoutputlog).

| Outcome | Meaning |
| ------- | ------- |
| The log has no mention of MiraOverloaded | This usually occurs if the mod loader cannot find the mod. Make sure you installed it correctly, and that `MiraOverloaded.dll` is inside `BepInEx/plugins` |
| The log mentions Mira Overloaded next to an error | You can troubleshoot further yourself, however we will offer you live support on our [Discord](https://discord.saboau.org). |

## No mods load whatsoever
{%- comment -%}
    This is not actually a role icon, but I'm re-using the class
{%- endcomment -%}
![Mod Stamp](https://www.innersloth.com/wp-content/uploads/2022/11/ModStamp.png){: .role-icon }

If you do not see this icon in-game, no mods have loaded whatsoever. This can be for a myriad of reasons; try troubleshooting your TOU Mira install first.

## I can't join my friends
Everyone in the lobby needs the same mods, and the same version of each one.

## Asking for help
If you do decide to open a ticket, include your log, what platform you're on, what store you got Among Us from, and any other information you think might be helpful, such as if it was working beforehand or if it never worked in the first place.
