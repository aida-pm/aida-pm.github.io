---
layout: default
title: Home
---
<section class="hero">
  <img src="{{ '/assets/images/avatar.png' | relative_url }}" alt="Aida Perramon Malavez">
  <div>
    <p class="eyebrow">Welcome</p>
    <h1>Hi, I'm Aida.</h1>
    <p class="tagline">Physics engineer with a touch of (pharmaco)epidemiology. Postdoc at Erasmus MC, {{ site.location }}.</p>
    <div class="btns">
      <a class="btn primary" href="{{ '/research/' | relative_url }}">My research</a>
      <a class="btn" href="https://orcid.org/{{ site.orcid }}">ORCID</a>
      <a class="btn" href="{{ site.linkedin }}">LinkedIn</a>
      <a class="btn" href="mailto:{{ site.email }}">Email</a>
    </div>
  </div>
</section>

## About

I am a postdoctoral researcher at Erasmus MC, working on real-world evidence generation for medicine and medical device evaluation across Europe within the [GREG project](https://ihi-greg.eu/project/). I did my PhD in Applied and Computational Physics with the BIOCOM-SC group at the Universitat Politècnica de Catalunya, modelling how SARS-CoV-2 affected children and reshaped the dynamics of other respiratory viruses, in collaboration with the paediatric group COPEDICAT. Along the way I stumbled into the causal world of pharmacoepidemiology.

I love science communication, teaching and writing. Outside the office I usually have a book, or a pencil and a notebook for poems and stories, in hand.

<div class="chips">
  <span class="chip">Infectious disease modelling</span><span class="chip">Pharmacoepidemiology</span>
  <span class="chip">Real-world evidence</span><span class="chip">Paediatric public health</span><span class="chip">Causal inference</span>
</div>

## Academic background

<ul class="timeline">
  <li><span class="when">2025 – now</span><span><strong>Postdoctoral researcher</strong>, Erasmus MC, Rotterdam</span></li>
  <li><span class="when">2020 – 2025</span><span><strong>PhD, Applied and Computational Physics</strong>, UPC Barcelona (BIOCOM-SC). Supervisors: Clara Prats and Antoni Soriano-Arandes; defended July 2025</span></li>
  <li><span class="when">Before</span><span><strong>Degree in Physics Engineering</strong>, UPC Barcelona</span></li>
</ul>

<div class="section-head"><h2>Selected publications</h2><a href="{{ '/research/' | relative_url }}">All publications →</a></div>
{% for p in site.data.publications %}{% if p.featured %}{% include pub.html p=p %}{% endif %}{% endfor %}

<div class="section-head"><h2>Latest from the blog</h2><a href="{{ '/blog/' | relative_url }}">All posts →</a></div>
{% for post in site.posts limit:3 %}
<div class="post-item"><p class="pub-meta">{{ post.date | date: "%-d %B %Y" }}</p>
<h3><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h3></div>
{% endfor %}
