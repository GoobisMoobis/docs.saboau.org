---
title: Chaos Tokens
description: "Chaos Tokens let players roll for a random effect, some extremely overpowered and some causing a death on the spot."
parent: Universal Modifiers
grand_parent: Modifiers
permalink: /miraoverloaded/roles-modifiers/modifiers/universal/chaos-tokens/
---

![Chaos Tokens icon]({{ '/assets/modifiers/chaos-tokens.png' | relative_url }}){: .role-icon }

# Chaos Tokens
{: .chaostokens }

*Take your chances!*\\
Alignment: **Universal Utility**

This modifier is based on the [Chaos Tokens](https://github.com/xChipseq/ChaosTokens) mod by Chipseq, and we would like to sincerely thank him for his permission to integrate it into MiraOverloaded. The original mod can't be installed at the same time as MiraOverloaded.

**Chaos Tokens**{: .chaostokens } let players roll for a random effect. There are various different effects that can be applied to a player who rolls, some extremely overpowered and some causing a death on the spot. Every round, a few random players are handed new tokens.

{: .note }
> **Chaos Tokens**{: .chaostokens } are turned off by default. To add them to a game, the host has to set the Chaos Token Amount to at least 1 in-game in the settings.

## Mechanics

{: .note }
> A lot of the mechanics listed have configuration options to change how the modifier plays. This simply describes the default experience, and it may vary from host to host.

### Getting Tokens
A small amount of players will automatically start the game with one token. On top of that, 5 to 10 random other players are handed a token at the start of every round, including the first one. Players who don't get tokens early on become more likely to receive them the next time.

### Rolling
Using **Roll** spends one token and gives the player a random effect. All effects are equally likely by default. If an effect wouldn't do anything, another one is rolled instead.

Most effects last until the next meeting is over.

## Effects

### Good

| Effect | Description |
| --- | --- |
| Defense | A shield that blocks kills for 15 to 59 seconds. This doesn't protect against indirect attacks such as explosions, however. |
| Speed | Move 1.25 to 3 times as fast. |
| Votes | At least one extra vote in the next meeting. |
| More Tokens | Get one or two more tokens. |
| Transparent | Become partly see-through, or even completely invisible. |
| Lower Cooldown | Cooldowns go down up to twice as fast. |
| Medium | See ghosts. The ghosts are shown who can see them. |
| Kill Button | A **Kill** button that works once, no matter the role. |
| Tasks | One or two tasks are completed right away. |
| Vision | See up to twice as far. |
| Invisible | Wear a box, and fade away while standing still. |
| Assassin | One guess in the next meeting. A wrong guess does not kill the player. |

### Bad

| Effect | Description |
| --- | --- |
| Reveal Self | The player's role is shown to everyone for the rest of the game. |
| Fake Reveal | The player is shown to everyone as a random role from another team for the rest of the game. |
| Death | The player dies at the end of the next meeting, and everyone can see that they will. |
| Blackmailed | The player can't talk in the next meeting. |
| Drunk | The controls are inverted. |
| Hyperactive | Sudden bursts of speed, and abilities that use themselves. |
| Colorblind | The player sees in greyscale, and can't read any names. |

### Neutral

| Effect | Description |
| --- | --- |
| Reveal Random | The role of another random player is shown to everyone for the rest of the game. |
| Position Swap | Swap places with a random player. |
| Role Swap | Swap roles with a random player on the same team. |
| Revive | Bring back a random player who died this round. |
| Random Modifier | A random modifier from TOU Mira until the next meeting is over. |
| No Skip | Nobody can skip the vote in the next meeting. |

## Abilities

| Button | Ability | Description |
| :---: | :---: | --- |
| ![Roll button]({{ '/assets/buttons/roll.png' | relative_url }}){: .ability-icon } | **Roll** | Spend a token for a random effect. |

## Options

| Option | Description | Default | Range |
| --- | --- | :---: | :---: |
| Chaos Token Amount | How many players start the game with a token. 0 turns **Chaos Tokens**{: .chaostokens } off completely. | 0 | 0 - 15 |
| Chaos Token Chance | The chance for each of them to get it. | 100% | 0 - 100% |
| Start Roll Cooldown | Time before the first roll. | 10s | 0 - 60s |
| Roll Cooldown | Time between rolls. | 5s | 5 - 60s |
| Hand Tokens First Round | Tokens are also handed out at the start of the first round. | On | On / Off |
| Enable Weighted Tokens | Players who didn't get a token are more likely to get one next time. When off, everyone always has the same chance. | On | On / Off |
| Handed Tokens Min | The fewest players who are handed tokens each round. | 5 | 1 - 30 |
| Handed Tokens Max | The most players who are handed tokens each round. 0 means no limit. | 10 | 0 - 30 |
| Initial Double Token Chance | The chance to be handed two tokens instead of one in the first round. | 10% | 0 - 100% |
| Double Token Chance Increase Per Round | Added to that chance after every round. | 10% | 5 - 50% |
| Disable Death Token | Removes the Death effect. | Off | On / Off |
| Disable Revival | Removes the Revive effect. | Off | On / Off |
| Max Role Reveals | How many roles can be revealed in a game, including fake ones. 0 means no limit. | 0 | 0 - 15 |
| Max Role Swaps | How many times roles can be swapped in a game. 0 means no limit. | 0 | 0 - 15 |
| Show Advanced Effect Chances | Adds an option for every effect, to set how likely it is compared to the others. 0 removes the effect. | Off | On / Off |
