---
title: Hive Mind
parent: "Neutral Killing"
grand_parent: Neutral Roles
permalink: /miraoverloaded/roles-modifiers/neutral/killing/hive-mind/
---

![Hive Mind icon]({{ '/assets/roles/hive-mind.png' | relative_url }}){: .role-icon }

# Hive Mind
{: .hivemind }

*Assimilate into the hive*\\
Alignment: **Neutral Killing**{: .neutral }

The **Hive Mind**{: .hivemind } is a **Neutral Killer**{: .neutral } who builds another team of killers to work against both the **Crew**{: .crewmate } and the **Impostors**{: .impostor }. At the start of the game, one person will be given the role, and they will also be linked to a few other **Crewmates**{: .crewmate } called dormant minds. Using the **Awaken** ability will turn all of these dormant minds into other **Hive Minds**{: .hivemind }.

## Objective
The **Hive Mind**{: .hivemind } wins as a team, including its dead members. It wins once no other killers are left and it makes up at least half of the living players.

## Mechanics

{: .note }
> A lot of the mechanics listed have configuration options to change how the role plays. This simply describes the default experience, and it may vary from host to host.

### Start of the Game
As soon as the round begins, the starting player will be given a countdown. By the end of the countdown, they must have used the **Awaken** ability, or they will die. However, _it is not so simple..._

The **Awaken** ability unleashes a roar that wakes the dormant minds, turning them into other **Hive Minds**{: .hivemind }. This roar, however, can also be heard by anyone else with line of sight, instantly outing the **Hive Mind**{: .hivemind }. Even if nobody can hear the roar, awakening also leaves the player [weakened](#weakened).

If the **Hive Mind**{: .hivemind } dies for any reason before using the **Awaken** ability, the hive is never created, and the dormant minds stay **Crewmates**{: .crewmate }. The starting player will let out one last desperate roar that can be heard by anyone with line of sight; however this roar isn't strong enough to awaken the hive.

{: .note }
> By default, dormant minds don't know what they are. The **Hive Mind**{: .hivemind }, by default, sees their names in **gold**{: .hivemind } similar to how **Impostors**{: .impostor } see their teammates in **red**{: .impostor }.

### Once Awakened
The **Hive**{: .hivemind } must collaborate and conceal their kills, whilst trying to keep themselves alive too.

By default, the **Kill** cooldown is shared between all members of the **Hive**{: .hivemind }. When one member kills, the cooldown restarts for everyone. Each kill is broadcast to the rest of the **Hive**{: .hivemind }: every member instantly knows which one of them was responsible for the kill, who died, and exactly where they died. However, killing is a laborious task, and every living member will become [weakened](#weakened) after a kill.

The **Hive**{: .hivemind } must try to keep themselves alive, too. The more members that fall, the longer the **Kill** cooldown becomes. Whenever a member dies, the rest of the **Hive**{: .hivemind } will also be left temporarily [weakened](#weakened).

{: .note }
> The **Hive**{: .hivemind } has its own meeting chat, similar to the **Impostors**{: .impostor }.

## Weakened
A weakened **Hive Mind**{: .hivemind } moves slower and sees in greyscale for a few seconds. This makes timing a key part of playing a good round as a **Hive Mind**{: .hivemind }: an improper **Kill/Awaken**, and all of a sudden they're moving slower than everyone else, making their alignment obvious.

## Abilities

| Button | Ability | Description |
| :---: | :---: | --- |
| ![Kill button]({{ '/assets/buttons/kill.png' | relative_url }}){: .ability-icon } | **Kill** | Kill a nearby player. |
| ![Awaken button]({{ '/assets/buttons/awaken.png' | relative_url }}){: .ability-icon } | **Awaken** | Turn the dormant minds into **Hive Minds**{: .hivemind }. The starting player is the only one given this ability. |

## Options

| Option | Description | Default | Range |
| --- | --- | :---: | :---: |
| Kill Cooldown | Time between kills. | 35s | 5 - 120s |
| Cooldown Addition Per Dead Mind | Added to the kill cooldown for each dead member. | 10s | 0 - 60s |
| Hive Mind Cooldowns Linked | A kill restarts the cooldown of the whole hive. | On | On / Off |
| Hive Mind Can Vent | Members can use vents. | On | On / Off |
| Hive Mind Has Impostor Vision | Members see as far as **Impostors**{: .impostor }. | On | On / Off |
| Hive Mind Has Assassin Ability | Members can guess roles in meetings. | On | On / Off |
| Connected Minds | How many dormant minds there are. Players with an alliance modifier, such as Lovers, are never picked. | 2 | 1 - 4 |
| Awakening Window | Time to use **Awaken** before death occurs. | 30s | 5 - 120s |
| Dormant Minds Know They Are Dormant | Dormant minds are told what they are, and can use the hive's chat. | Off | On / Off |
| Hive Mind Members Know Each Other | Members see each other's names in gold and can't kill each other. When off, they are anonymous in chat and messages. | On | On / Off |
| Hive Mind Members Know Victims And Locations | Messages say who died and where. When off, a kill only shows who did it, and a death only shows that a member died. | On | On / Off |
| Hive Is Also Weakened After Kills | Every kill weakens the whole hive. | On | On / Off |
| Slowdown While Weakened | How much slower weakened members move. | 0.3x | 0 - 0.9x |
| Greyscale Screen While Weakened | Weakened members see in greyscale. | On | On / Off |
| Weakened Duration | How long it lasts. 0 turns it off. | 7.5s | 0 - 30s |
