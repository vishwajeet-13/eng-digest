---
layout: home
list_title: Weekly digests
---

{% assign fact = site.data.facts.first %}
<a class="fact fact--hero" href="{{ "/did-you-know/" | relative_url }}">
  <span class="eyebrow">Did you know? · {{ fact.topic }}</span>
  <strong class="fact-title">{{ fact.title }}</strong>
  <span class="fact-text">{{ fact.text }}</span>
  <span class="fact-more">All facts →</span>
</a>
