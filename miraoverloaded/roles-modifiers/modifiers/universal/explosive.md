---
title: Explosive
description: "A player with the Explosive modifier blows up shortly after they die, killing anyone in a nearby radius to them."
parent: Universal Modifiers
grand_parent: Modifiers
permalink: /miraoverloaded/roles-modifiers/modifiers/universal/explosive/
---

![Explosive icon]({{ '/assets/modifiers/explosive.png' | relative_url }}){: .role-icon }

# Explosive
{: .explosive }

*You will explode upon death, killing nearby players*\\
Alignment: **Universal Postmortem**

A player with the **Explosive**{: .explosive } modifier blows up shortly after they die, killing anyone in a nearby radius to them. This can be especially dangerous if the player afflicted is something like a [Lover](https://au-avengers.github.io/docs.toum.gg/docs/modifiers/alliance/Lovers).

{: .note }
> **Explosive**{: .explosive } is turned off by default. To add it to a game, the host has to manually change the amount in-game in the settings.

## Mechanics

{: .note }
> A lot of the mechanics listed have configuration options to change how the modifier plays. This simply describes the default experience, and it may vary from host to host.

### The Explosion
Half a second after an **Explosive**{: .explosive } player is killed, they explode and kill up to three of the players closest to their body. This explosion is very powerful, too, and it can go through walls. This can act as a sort of payback to whoever kills them.

Everyone in the game is notified of the explosion as soon as it happens, too. The screen flashes orange, and a message in the chat tells everyone who exploded.

{: .note }
> Players who are protected, for example by a shield, survive the explosion. If one of the victims is **Explosive**{: .explosive } too, they will also explode.

## Options

| Option | Description | Default | Range |
| --- | --- | :---: | :---: |
| Explosive Amount | The most **Explosive**{: .explosive } players a game can have. | 0 | 0 - 5 |
| Explosive Chance | The chance for each of them to appear. | 50% | 0 - 100% |
| Kill Distance | How far the explosion reaches. | 3 | 0.5 - 10 |
| Explosion Delay | Time between the death and the explosion. | 0.5s | 0 - 10s |
| Max Kills | The most players one explosion can kill. The closest ones die first. | 3 | 1 - 10 |
