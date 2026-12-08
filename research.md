---
layout: default
title: Research
permalink: /research/
---
<p class="eyebrow">Research</p>
# Selected publications

My work sits between mathematical modelling of infectious diseases and pharmacoepidemiology, with a focus on children's health, causal inference and real-world evidence. Below are two selected papers per year; the complete and most up-to-date list is on ORCID.

<div class="btns"><a class="btn primary" href="https://orcid.org/{{ site.orcid }}">Full list on ORCID →</a>
{% if site.google_scholar %}<a class="btn" href="{{ site.google_scholar }}">Google Scholar</a>{% endif %}</div>

{% assign shown = site.data.publications | where: "top", true %}
{% assign years = shown | group_by: "year" | sort: "name" | reverse %}
{% for y in years %}
<h2 class="year">{{ y.name }}</h2>
{% for p in y.items %}{% include pub.html p=p %}{% endfor %}
{% endfor %}

<p style="margin-top:2.5rem"><a href="https://orcid.org/{{ site.orcid }}">See all my publications on ORCID →</a></p>
