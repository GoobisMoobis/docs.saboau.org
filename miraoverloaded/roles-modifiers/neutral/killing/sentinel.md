---
title: Sentinel
description: "The Sentinel is a very destructive Neutral Killer who can set off an explosion around themselves. This can take out an entire group of players at once."
parent: "Neutral Killing"
grand_parent: Neutral Roles
permalink: /miraoverloaded/roles-modifiers/neutral/killing/sentinel/
---

![Sentinel icon]({{ '/assets/roles/sentinel.png' | relative_url }}){: .role-icon }

# Sentinel
{: .sentinel }

*Eliminate those who stand in your path*\\
Alignment: **Neutral Killing**{: .neutral }

The **Sentinel**{: .sentinel } is a very destructive **Neutral Killer**{: .neutral } who can set off an explosion around themselves. This cxan take out an entire group of players at once and is similar to [Bomber](https://au-avengers.github.io/docs.toum.gg/docs/roles/impostor/killing/Bomber).

## Objective
The **Sentinel**{: .sentinel } works alone, and wins once no other killers are left and they make up at least half of the living players.

## Mechanics

{: .note }
> A lot of the mechanics listed have configuration options to change how the role plays. This simply describes the default experience, and it may vary from host to host.

### Exploding
**Explode** kills everyone within range of the **Sentinel**{: .sentinel }, no matter how many players there are. The **Sentinel**{: .sentinel } survives their own explosion.

Once the ability is ready and at least one player is close enough, a circle appears around the **Sentinel**{: .sentinel } to show how far the explosion reaches. The explosion is powerful and can kill players through walls. The power of the explosion does come at a cost. After using the explosion, a sound will be broadcast to everyone revealing the approximate location of the explosion, and also revealing that there is a **Sentinel**{: .sentinel } in play.

{: .note }
> Players who are protected, for example by a shield, survive the explosion.

### Kill or Explode
The cooldowns of **Kill** and **Explode** are linked, meaning if the **Sentinel**{: .sentinel } opts for one, the cooldown restarts for both. The cooldown for **Explode** is also longer than the cooldown for **Kill**, meaning players must decide between one kill or saving up for a large explosion.

## Abilities

| Button | Ability | Description |
| :---: | :---: | --- |
| ![Kill button]({{ '/assets/buttons/sentinel-kill.png' | relative_url }}){: .ability-icon } | **Kill** | Kill a nearby player. |
| ![Explode button]({{ '/assets/buttons/explode.png' | relative_url }}){: .ability-icon } | **Explode** | Kill everyone within range. |

## Options

| Option | Description | Default | Range |
| --- | --- | :---: | :---: |
| Kill Cooldown | Time between kills. | 25s | 5 - 120s |
| Explode Cooldown | Time between explosions. | 60s | 5 - 120s |
| Explosion Radius | How far the explosion reaches. | 0.25x | 0.05 - 1x |
| Sentinel Has Impostor Vision | The **Sentinel**{: .sentinel } sees as far as **Impostors**{: .impostor }. | On | On / Off |
| Sentinel Can Vent | The **Sentinel**{: .sentinel } can use vents. | On | On / Off |
