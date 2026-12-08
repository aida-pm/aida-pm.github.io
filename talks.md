---
layout: default
title: Talks
permalink: /talks/
---
<p class="eyebrow">Presentations</p>
# Talks & posters

{% assign talks = site.data.talks | sort: "date" | reverse %}
{% for t in talks %}
<div class="talk">
  <h3>{{ t.title }} <span class="badge">{{ t.type }}</span></h3>
  <p class="pub-meta">{{ t.event }} · {{ t.location }} · {{ t.date | date: "%B %Y" }}</p>
  {% if t.slides and t.slides != "" %}<p><a href="{{ t.slides | relative_url }}">Slides →</a></p>{% endif %}
</div>
{% endfor %}
