---
layout: page
title: Did you know?
permalink: /did-you-know/
---

{% for fact in site.data.facts %}
**{{ fact.title }}** · *{{ fact.topic }} · {{ fact.date | date: "%-d %b %Y" }}*

{{ fact.text }}{% if fact.link %} [Learn more]({{ fact.link }}){% endif %}

{% endfor %}
