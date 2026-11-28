---
layout: page
title: about
permalink: /about/
---

{% if site.avatar %}<img class="avatar" src="{{ site.avatar | relative_url }}" alt="Photo of {{ site.author }}">{% endif %}

{% include about.md %}
