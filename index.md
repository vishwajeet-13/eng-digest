---
layout: home
---

{% assign fact = site.data.facts.first %}
<div class="fact" markdown="1">
**Did you know?** {{ fact.title }}

{{ fact.text }}{% if fact.link %} [Learn more]({{ fact.link }}){% endif %}

[All facts →]({{ "/did-you-know/" | relative_url }})
</div>
