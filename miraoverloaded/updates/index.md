---
title: Updates
description: "Update logs for every version of MiraOverloaded, an extension mod for Town of Us: Mira."
has_children: true
child_nav_order: desc
parent: MiraOverloaded
has_toc: false
permalink: /miraoverloaded/updates/
---

# Updates
{% assign updates = site.pages | where: 'parent', 'Updates' | sort: 'title' | reverse %}
{%- for update in updates %}
- [{{ update.title }}]({{ update.url | relative_url }})
{%- endfor %}
