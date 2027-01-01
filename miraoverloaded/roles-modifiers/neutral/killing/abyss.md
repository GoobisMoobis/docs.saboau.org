---
title: Abyss
description: "The Abyss is a Neutral Killer who swallows other players. The swallowed players do not die, but they vanish from the map without leaving a trace."
parent: "Neutral Killing"
grand_parent: Neutral Roles
permalink: /miraoverloaded/roles-modifiers/neutral/killing/abyss/
---

![Abyss icon]({{ '/assets/roles/abyss.png' | relative_url }}){: .role-icon }

# Abyss
{: .abyss }

*Gulp down every last one of them*\\
Alignment: **Neutral Killing**{: .neutral }

{: .error-title }
> This role is not supported with BetterCrewLink
>
> Do not play with the **Abyss**{: .abyss } if your lobby uses [BetterCrewLink](https://github.com/OhMyGuus/BetterCrewLink). Its **Impostor**{: .impostor } radio works at any distance, so a swallowed **Impostor**{: .impostor } can still tell their teammates who the **Abyss**{: .abyss } is.
>
> We recommend [Perfect Comms](https://github.com/artriy/Perfect-Comms) as an alternative; instead of a separate app for VC, this one is just another mod file you add inside BepInEx. It is built by someone the SaboAU team trusts.

The **Abyss**{: .abyss } is a **Neutral Killer**{: .neutral } who swallows other players. The swallowed players do not die, but they vanish from the map without leaving a trace. Until the next meeting nobody finds out what happened to them.

## Objective
The **Abyss**{: .abyss } works alone, and wins once no other killers are left and they make up at least half of the living players. Swallowed players no longer count as living, so the **Abyss**{: .abyss } doesn't have to wait for a meeting to win.

## Mechanics

{: .note }
> A lot of the mechanics listed have configuration options to change how the role plays. This simply describes the default experience, and it may vary from host to host.

### Swallowing Players
The **Abyss**{: .abyss } does not have the ability to kill players through a dedicated **Kill** ability. Instead, they use **Gulp** on a nearby player to swallow them. A swallowed player completely disappears, and does not leave a reportable body.

Swallowed players are stuck inside of the stomach of the **Abyss**{: .abyss }. They travel along and see everything the **Abyss**{: .abyss } sees, but they can't move, use abilities, or be seen by anyone. They cannot be teleported out by means of [Transporter](https://au-avengers.github.io/docs.toum.gg/docs/roles/crewmate/support/Transporter), [Disperser](https://au-avengers.github.io/docs.toum.gg/docs/modifiers/impostor/Disperser), or any other position-changer.

### When a Meeting Starts
As soon as a meeting is called, everyone inside of the **Abyss**{: .abyss } dies.

### Escaping
If the **Abyss**{: .abyss } dies before the next meeting, every swallowed player is released right where the **Abyss**{: .abyss } died. 

## Abilities

| Button | Ability | Description |
| :---: | :---: | --- |
| ![Gulp button]({{ '/assets/buttons/gulp.png' | relative_url }}){: .ability-icon } | **Gulp** | Swallow a nearby player. They die once the next meeting starts. |

## Options

| Option | Description | Default | Range |
| --- | --- | :---: | :---: |
| Gulp Cooldown | Time between uses of **Gulp**. | 25s | 5 - 120s |
| Abyss Has Impostor Vision | The **Abyss**{: .abyss } sees as far as **Impostors**{: .impostor }. | On | On / Off |
| Abyss Can Vent | The **Abyss**{: .abyss } can use vents. | Off | On / Off |
| Abyss Has Assassin Ability | The **Abyss**{: .abyss } can guess roles in meetings. | Off | On / Off |
