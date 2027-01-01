---
title: Loner
description: "The Loner is an Impostor who has no idea who their teammates are. They keep their role and abilities, and still remain a part of the Impostor team."
parent: Impostor Modifiers
grand_parent: Modifiers
permalink: /miraoverloaded/roles-modifiers/modifiers/impostor/loner/
---

![Loner icon]({{ '/assets/modifiers/loner.png' | relative_url }}){: .role-icon }

# Loner
{: .loner }

*You don't know who the other Impostors are*\\
Alignment: **Impostor Passive**{: .impostor }

The **Loner**{: .loner } is an **Impostor**{: .impostor } who has no idea who their teammates are. Unlike an [**Agent**{: .agent }]({{ '/miraoverloaded/roles-modifiers/modifiers/alliance/agent/' | relative_url }}), they are not a traitor: they keep their role and abilities, and still remain a part of the **Impostor**{: .impostor } team.

{: .note }
> **Loners**{: .loner } are turned off by default. To add them to a game, the host has to manually change the amount of them in-game in the settings.

## Objective
The **Loner**{: .loner } wins with the **Impostors**{: .impostor }, just like any other **Impostor**{: .impostor }.

## Mechanics

{: .note }
> A lot of the mechanics listed have configuration options to change how the modifier plays. This simply describes the default experience, and it may vary from host to host.

### Going in Blind
The names of the other **Impostors**{: .impostor } are not shown in red to the **Loner**{: .loner }, so they look just like everyone else. The other **Impostors**{: .impostor } still see the **Loner**{: .loner } as a member of their team.

This also means that the **Kill** button works on everyone. A **Loner**{: .loner } who isn't careful can kill their own teammates by accident.

### Impostor Chat
The **Loner**{: .loner } can read and write in the **Impostor**{: .impostor } chat during meetings, but every other name in it is replaced with "Anonymous". The other **Impostors**{: .impostor } see the chat as usual, including the name of the **Loner**{: .loner }.

{: .note }
> When **Agents**{: .agent } are turned on, the **Loner**{: .loner } can guess any player as the **Agent**{: .agent } during meetings, as they don't know which ones are **Impostors**{: .impostor }. A wrong guess still kills them.

### Who Can Be a Loner
This modifier is restricted to **Impostors**{: .impostor } who would by default be able to know who their teammates were: an **Agent**{: .agent } or **Double Agent**{: .doubleagent } can never be a **Loner**{: .loner }.

**Loner**{: .loner } does not appear in FFA Impostor mode.

## Options

| Option | Description | Default | Range |
| --- | --- | :---: | :---: |
| Loner Amount | The most **Loners**{: .loner } a game can have. | 0 | 0 - 5 |
| Loner Chance | The chance for each of them to appear. | 50% | 0 - 100% |
| Minimum Impostors For A Loner | How many **Impostors**{: .impostor } a game needs before one of them can be a **Loner**{: .loner }. | 2 | 2 - 5 |
| Loner Can Use Impostor Chat | The **Loner**{: .loner } can read and write in the **Impostor**{: .impostor } chat. | On | On / Off |
