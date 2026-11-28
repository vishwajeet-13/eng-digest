---
layout: page
title: Did you know?
permalink: /did-you-know/
---

<p class="lede">One small computer science fact a day.</p>

{% for fact in site.data.facts %}
<article class="fact">
  <span class="eyebrow">{{ fact.topic }} · {{ fact.date | date: "%-d %b" }}</span>
  <strong class="fact-title">{{ fact.title }}</strong>
  <span class="fact-text">{{ fact.text }}</span>
  {% if fact.link %}<a class="fact-more" href="{{ fact.link }}">Learn more →</a>{% endif %}
</article>
{% endfor %}
