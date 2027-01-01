---
title: Ninja
description: "The Ninja is an Impostor who picks a target. At the right moment, they can teleport to their target and kill them instantly, before turning invisible."
parent: "Impostor Concealing"
grand_parent: Impostor Roles
permalink: /miraoverloaded/roles-modifiers/impostor/concealing/ninja/
---

![Ninja icon]({{ '/assets/roles/ninja.png' | relative_url }}){: .role-icon }

# Ninja
{: .ninja }

*Mark your prey and strike from anywhere*\\
Alignment: **Impostor Concealing**{: .impostor }

The **Ninja**{: .ninja } is an **Impostor**{: .impostor } who picks a target. At the right moment, they can teleport to their target and kill them instantly, before turning invisible for a few seconds to be able to run or vent away. It is similar to [Ambusher](https://au-avengers.github.io/docs.toum.gg/docs/roles/impostor/killing/Ambusher), except it doesn't teleport back to where it was, and it kills the marked player, not the player beside them.

## Objective
The **Ninja**{: .ninja } wins with the **Impostors**{: .impostor }. They can kill and sabotage like any other **Impostor**{: .impostor }, on top of assassinating marked players.

## Mechanics

{: .note }
> A lot of the mechanics listed have configuration options to change how the role plays. This simply describes the default experience, and it may vary from host to host.

### Marking a Target
To mark a player, the **Ninja**{: .ninja } needs to be close enough to them to use the **Mark** ability. The target is not told once they are marked, and only one player is allowed to be marked by the **Ninja**{: .ninja } at a time. The mark stays until death and persists through events such as meetings.

Once someone is marked, the **Mark** button turns into **Assassinate**, which has to cool down first.

### Assassinating
**Assassinate** can be used from anywhere and from any distance. The **Ninja**{: .ninja } teleports to their target, kills them on the spot, and turns invisible for a few seconds. Other **Impostors**{: .impostor } can still see them faintly.

The **Ninja**{: .ninja } isn't perfect with it's prey, however. It leaves two traces on the ground that anyone can see for a while; one where the **Ninja**{: .ninja } came from, and one where it killed the marked player.

{: .note }
> If the target is protected, for example by a shield, they survive. The **Ninja**{: .ninja } still teleports to them and leaves both traces behind. Makes for a pretty scary experience if you're the shielded player!

### Cooldowns
Every kill the **Ninja**{: .ninja } makes restarts the cooldown of **Assassinate**, including regular ones. They can't use a normal **Kill** and follow it up with an assassination right away.

The **Ninja**{: .ninja } also can't use **Assassinate** from inside a vent.

## Abilities

| Button | Ability | Description |
| :---: | :---: | --- |
| ![Mark button]({{ '/assets/buttons/mark.png' | relative_url }}){: .ability-icon } | **Mark** | Choose a nearby player as the target. |
| ![Assassinate button]({{ '/assets/buttons/assassinate.png' | relative_url }}){: .ability-icon } | **Assassinate** | Teleport to the marked player, kill them, and turn invisible. |

## Options

| Option | Description | Default | Range |
| --- | --- | :---: | :---: |
| Mark Cooldown | Time before a new target can be marked after an assassination. | 10s | 0 - 120s |
| Assassinate Cooldown | Time before **Assassinate** can be used after marking a player or killing someone. | 25s | 5 - 120s |
| Invisibility Duration | How long the **Ninja**{: .ninja } stays invisible after an assassination. | 6s | 1 - 30s |
| Trace Duration | How long the traces stay visible. | 10s | 1 - 30s |
| Ninja Can Vent | The **Ninja**{: .ninja } can use vents. | Off | On / Off |
