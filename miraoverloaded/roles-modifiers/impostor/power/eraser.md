---
title: Eraser
description: "The Eraser is an Impostor who erases the roles of other players for good. An erased player does not die, but their abilities can no longer be used."
parent: "Impostor Power"
grand_parent: Impostor Roles
permalink: /miraoverloaded/roles-modifiers/impostor/power/eraser/
---

![Eraser icon]({{ '/assets/roles/eraser.png' | relative_url }}){: .role-icon }

# Eraser
{: .eraser }

*Wipe their roles from existence*\\
Alignment: **Impostor Power**{: .impostor }

The **Eraser**{: .eraser } is an **Impostor**{: .impostor } who erases the roles of other players for good. An erased player stays in-game and does not die, however becomes useless as all their abilities can no longer be used.

## Objective
The **Eraser**{: .eraser } wins with the **Impostors**{: .impostor }. They can kill, vent, and sabotage like usual, however gain the ability to **Erase** players.

## Mechanics

{: .note }
> A lot of the mechanics listed have configuration options to change how the role plays. This simply describes the default experience, and it may vary from host to host.

### Erasing a Player
Using **Erase** on a player will mark them. Nothing will happen to them when they are marked, and they are not notified about it happening.

As soon as the next meeting is called, marked players lose their role for the rest of the game and become [**Stripped**{: .stripped }]({{ '/miraoverloaded/roles-modifiers/modifiers/universal/stripped/' | relative_url }}). They will get a private message telling them they were marked by the **Eraser**{: .eraser }, and [become different roles based on what their alignment was](#what-erased-players-become).

Every use of **Erase** makes its cooldown longer, making it important to prioritize who gets erased.

### What Erased Players Become

*Main article: [Stripped]({{ '/miraoverloaded/roles-modifiers/modifiers/universal/stripped/' | relative_url }})*

| Before | After |
| --- | --- |
| **Crewmate**{: .crewmate } role | Regular **Crewmate**{: .crewmate } |
| **Impostor**{: .impostor } role | Regular **Impostor**{: .impostor } |
| **Neutral Benign**{: .neutral } role | Regular **Crewmate**{: .crewmate } |
| Any other **Neutral**{: .neutral } role | [**Fake-*postor***{: .fakepostor }]({{ '/miraoverloaded/roles-modifiers/neutral/killing/fake-postor/' | relative_url }}) |

What happens to **Neutrals**{: .neutral } is up to the host, see the [options of Stripped]({{ '/miraoverloaded/roles-modifiers/modifiers/universal/stripped/#options' | relative_url }}).

{: .note }
> The above table is based on the [**Stripped**{: .stripped }]({{ '/miraoverloaded/roles-modifiers/modifiers/universal/stripped/' | relative_url }}) modifier, because by default the **Eraser**{: .eraser } can't erase other **Impostors**{: .impostor }. The only exceptions are **Erasers**{: .eraser } who don't know their teammates, such as an [**Agent**{: .agent }]({{ '/miraoverloaded/roles-modifiers/modifiers/alliance/agent/' | relative_url }}) or a [**Loner**{: .loner }]({{ '/miraoverloaded/roles-modifiers/modifiers/impostor/loner/' | relative_url }}). Other roles that inflict the [**Stripped**{: .stripped }]({{ '/miraoverloaded/roles-modifiers/modifiers/universal/stripped/' | relative_url }}) modifier may be able to make use of the **Impostor**{: .impostor } conversion.

## Abilities

| Button | Ability | Description |
| :---: | :---: | --- |
| ![Erase button]({{ '/assets/buttons/erase.png' | relative_url }}){: .ability-icon } | **Erase** | Mark a nearby player. They lose their role once the next meeting starts. |

## Options

| Option | Description | Default | Range |
| --- | --- | :---: | :---: |
| Erase Cooldown | Time between uses of **Erase**. | 30s | 5 - 120s |
| Cooldown Increase Per Erase | Added to the cooldown every time **Erase** is used. | 10s | 0 - 60s |
| Eraser Can Erase Impostors | Other **Impostors**{: .impostor } can be erased too. | Off | On / Off |
| Eraser Can Vent | The **Eraser**{: .eraser } can use vents. | Off | On / Off |
| Eraser Has Assassin Ability | The **Eraser**{: .eraser } can guess roles in meetings. | On | On / Off |
