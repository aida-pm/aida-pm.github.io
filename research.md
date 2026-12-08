---
layout: default
title: Research
permalink: /research/
---
<p class="eyebrow">Research</p>
# Publications

My work sits between mathematical modelling of infectious diseases and pharmacoepidemiology, with a focus on children's health and real-world evidence.
The most up-to-date list is on [ORCID](https://orcid.org/{{ site.orcid }}).

<div class="btns"><a class="btn primary" href="https://orcid.org/{{ site.orcid }}">ORCID profile</a>
{% if site.google_scholar %}<a class="btn" href="{{ site.google_scholar }}">Google Scholar</a>{% endif %}</div>

{% assign years = site.data.publications | group_by: "year" | sort: "name" | reverse %}
{% for y in years %}
<h2 class="year">{{ y.name }}</h2>
{% for p in y.items %}{% include pub.html p=p %}{% endfor %}
{% endfor %}
