---
layout: default
title: Talks
permalink: /talks/
---
<p class="eyebrow">Presentations</p>
# Talks & posters

{% assign upcoming = site.data.talks | where: "upcoming", true | sort: "date" %}
{% if upcoming.size > 0 %}
<h2>New events</h2>
{% for k in upcoming %}
<div class="talk">
  <h3>{{ k.title }}{% if k.type %} <span class="badge">{{ k.type }}</span>{% endif %}</h3>
  <p class="pub-meta">{{ k.date | date: "%-d %B %Y" }}{% if k.time %} · {{ k.time }}{% endif %}</p>
  <p class="pub-meta">{{ k.event }}{% if k.location %} · {{ k.location }}{% endif %}</p>
  {% if k.note %}<p class="pub-meta"><em>{{ k.note }}</em></p>{% endif %}
  {% if k.link %}<p><a href="{{ k.link }}">More information →</a></p>{% endif %}
</div>
{% endfor %}
{% endif %}

<h2>Past relevant conferences</h2>
{% assign past = site.data.talks | where_exp: "k", "k.upcoming != true" | sort: "date" | reverse %}
{% for k in past %}
<div class="talk">
  <h3>{{ k.title }}{% if k.type %} <span class="badge">{{ k.type }}</span>{% endif %}</h3>
  <p class="pub-meta">{{ k.event }}{% if k.location %} · {{ k.location }}{% endif %} · {{ k.date | date: "%-d %B %Y" }}</p>
  {% if k.slides and k.slides != "" %}<p><a href="{{ k.slides | relative_url }}">Slides →</a></p>{% endif %}
</div>
{% endfor %}
