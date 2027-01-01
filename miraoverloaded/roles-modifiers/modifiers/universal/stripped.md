---
title: Stripped
description: "A Stripped player loses their abilities and becomes the most basic role that exists in their faction for the rest of the game."
parent: Universal Modifiers
grand_parent: Modifiers
permalink: /miraoverloaded/roles-modifiers/modifiers/universal/stripped/
---

![Stripped icon]({{ '/assets/modifiers/stripped.png' | relative_url }}){: .role-icon }

# Stripped
{: .stripped }

*Lose all abilities*\\
Alignment: **Universal Passive**

A **Stripped**{: .stripped } player loses their abilities and becomes the most basic role that exists in their faction for the rest of the game.

{: .note }
> This modifier is not meant to be one that anyone starts the game with. It is meant to be given out by other roles, such as the [**Eraser**{: .eraser }]({{ '/miraoverloaded/roles-modifiers/impostor/power/eraser/' | relative_url }}).

## Mechanics

{: .note }
> A lot of the mechanics listed have configuration options to change how the modifier plays. This simply describes the default experience, and it may vary from host to host.

### Losing a Role
What a player turns into depends on the role they had before:

| Before | After |
| --- | --- |
| **Crewmate**{: .crewmate } role | Regular **Crewmate**{: .crewmate } |
| **Impostor**{: .impostor } role | Regular **Impostor**{: .impostor } |
| **Neutral Benign**{: .neutral } role | Regular **Crewmate**{: .crewmate } |
| Any other **Neutral**{: .neutral } role | [**Fake-*postor***{: .fakepostor }]({{ '/miraoverloaded/roles-modifiers/neutral/killing/fake-postor/' | relative_url }}) |

The player is told about the conversion with a private message only they can see.

{: .note }
> Unlike other factions, a **Neutral**{: .neutral } doesn't just simply lose abilities but may also lose the goal it was working toward. It also isn't exactly clear what a **Neutral**{: .neutral } should turn into upon being stripped, which is why that option is left up to the host.

## Options

| Option | Description | Default | Range |
| --- | --- | :---: | :---: |
| Neutral Benigns | What **Neutral Benign**{: .neutral } roles turn into. | Become **Crewmate**{: .crewmate } | Become **Crewmate**{: .crewmate }, **Fake-*postor***{: .fakepostor }, or [Amnesiac](https://au-avengers.github.io/docs.toum.gg/docs/roles/neutral/benign/Amnesiac) / Die |
| Other Neutrals | What all other **Neutral**{: .neutral } roles turn into. | Become **Fake-*postor***{: .fakepostor } | Become **Fake-*postor***{: .fakepostor } or [Amnesiac](https://au-avengers.github.io/docs.toum.gg/docs/roles/neutral/benign/Amnesiac) / Die |
