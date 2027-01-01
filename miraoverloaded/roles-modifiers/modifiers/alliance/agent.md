---
title: Agent
description: "The Agent is an Impostor who secretly works for the Crew. They keep their Impostor role and abilities, but don't know who the other Impostors are."
parent: Alliance Modifiers
grand_parent: Modifiers
permalink: /miraoverloaded/roles-modifiers/modifiers/alliance/agent/
---

![Agent icon]({{ '/assets/modifiers/agent.png' | relative_url }}){: .role-icon }

# Agent
{: .agent }

*Aid the Crewmates*\\
Alignment: **Impostor Alliance**{: .impostor }

The **Agent**{: .agent } is an **Impostor**{: .impostor } who secretly works for the **Crew**{: .crewmate }, acting as the direct inverse to the [**Crewpostor**{: .impostor }](https://au-avengers.github.io/docs.toum.gg/docs/modifiers/alliance/Crewpostor) from TOU Mira. Their **Impostor**{: .impostor } role stays the same and they retain their abilities, but due to the fact that they are undercover they have no knowledge on who the other **Impostors**{: .impostor } are. The other **Impostors**{: .impostor } see them as just another teammate.

{: .note }
> **Agents**{: .agent } are turned off by default. To add them to a game, the host has to manually change the amount of them in-game in the settings.

## Objective
The objective of the **Agent**{: .agent } is a 180 flip from a regular **Impostor's**{: .impostor }. Agents win with the **Crewmates**{: .crewmate }, dead or alive, and actually lose if the **Impostors**{: .impostor } win.

## Mechanics

{: .note }
> A lot of the mechanics listed have configuration options to change how the modifier plays. This simply describes the default experience, and it may vary from host to host.

### Start of the Game
Each **Agent**{: .agent } is tasked to work with two random **Crewmate**{: .crewmate } associates. The associates know that they are working with an **Agent**{: .agent }, however everyone's identity remains 100% anonymous.

### Agent Chat
Between meetings, the **Agent**{: .agent } and their associates share a private chat. Messages are 100% anonymized, however messages from the **Agent**{: .agent } get labeled as such (associates always know when the **Agent**{: .agent } is speaking, just not who it is).

### Finding the Impostors
The **Agent**{: .agent } can use their **Inquire** ability on nearby players to learn their faction: whether they're a **Crewmate**{: .crewmate }, **Neutral**{: .neutral }, or an **Impostor**{: .impostor }. They can then share these results with the associates. They can inquire once per round, and three times per game. If they find an **Impostor**{: .impostor }, they can kill them like any other player.

They can also read and write in the **Impostor**{: .impostor } chat during meetings, however they still will not be given any information about the other **Impostors**{: .impostor } that may initiate conversation with them.

{: .note }
> Other **Agents**{: .agent } show up as **Impostors**{: .impostor } when inquired. This will rarely ever come up in real games, however.

### Being Hunted
During meetings, **Impostors**{: .impostor } can guess each other as the **Agent**{: .agent }, even if one isn't present in the current game and the regular assassin ability is turned off.

## Double Agent
{: .doubleagent }

*Main article: [Double Agent]({{ '/miraoverloaded/roles-modifiers/modifiers/alliance/double-agent/' | relative_url }})*

Not every **Agent**{: .agent } is trustworthy. Some are secretly **Double Agents**{: .doubleagent }, who get every ability an agent gets and still win with the **Impostors**{: .impostor }.

## Abilities

| Button | Ability | Description |
| :---: | :---: | --- |
| ![Inquire button]({{ '/assets/buttons/inquire.png' | relative_url }}){: .ability-icon } | **Inquire** | Reveal whether a nearby player is a **Crewmate**{: .crewmate }, **Neutral**{: .neutral }, or an **Impostor**{: .impostor }. |

## Options

| Option | Description | Default | Range |
| --- | --- | :---: | :---: |
| Agent Amount | The most **Agents**{: .agent } a game can have, including **Double Agents**{: .doubleagent }. | 0 | 0 - 5 |
| Agent Chance | The chance for each of them to appear. | 50% | 0 - 100% |
| Minimum Impostors For An Agent | How many **Impostors**{: .impostor } a game needs before one of them can be an **Agent**{: .agent }. This is more a convenience setting than anything. | 2 | 2 - 5 |
| Number of Associates | How many associates each **Agent**{: .agent } has. Players with an alliance modifier, such as Lovers, are never picked. | 2 | 1 - 5 |
| Associates Can Be Neutral | **Neutrals**{: .neutral } can be picked as associates too. | Off | On / Off |
| Agent Chat Shows Who Is The Agent | Messages from the **Agent**{: .agent } are labeled, without showing their name. When off, they look the same as everyone else's. | On | On / Off |
| Inquire Cooldown | Time between inquiries. | 40s | 5 - 120s |
| Max Inquiries Per Game | How often **Inquire** can be used in a game. 0 means no limit. | 3 | 0 - 15 |
| Max Inquiries Per Round | How often **Inquire** can be used between meetings. 0 means no limit. | 1 | 0 - 5 |
| Associates Can Guess Double Agents | Associates can guess players as the **Double Agent**{: .doubleagent } in meetings. A wrong guess kills them. | On | On / Off |
