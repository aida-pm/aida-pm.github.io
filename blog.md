---
layout: default
title: Blog
permalink: /blog/
---
<p class="eyebrow">Blog</p>
# Personal views

{% for post in site.posts %}
<div class="post-item">
  <p class="pub-meta">{{ post.date | date: "%-d %B %Y" }}{% if post.tags %} · {{ post.tags | join: ", " }}{% endif %}</p>
  <h3><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h3>
  <p>{{ post.excerpt | strip_html | truncatewords: 35 }}</p>
</div>
{% endfor %}
