---
layout: default
title: Home
---
<section class="hero">
  <img src="{{ '/assets/images/avatar.png' | relative_url }}" alt="Aida Perramon Malavez">
  <div>
    <p class="eyebrow">Welcome</p>
    <h1>Hi, I'm Aida.</h1>
    <p class="tagline">Physicist-turned-epidemiologist. Postdoctoral researcher at Erasmus MC, Rotterdam, working on causal inference and real-world evidence.</p>
    <div class="btns">
      <a class="btn primary" href="{{ '/research/' | relative_url }}">My research</a>
      <a class="btn" href="https://orcid.org/{{ site.orcid }}">ORCID</a>
      <a class="btn" href="{{ site.linkedin }}">LinkedIn</a>
      <a class="btn" href="mailto:{{ site.email }}">Email</a>
    </div>
  </div>
</section>

## About

I have a PhD (cum laude) in Applied and Computational Physics and a multidisciplinary background in bioinformatics and biostatistics. My research spans public health, from epidemiological modelling and forecasting to causal inference and real-world evidence generation. As a postdoctoral researcher at Erasmus MC, I work on methodological causal inference within the [IHI-GREG project](https://ihi-greg.eu/project/), generating real-world evidence for medicine and medical device evaluation across Europe.

During my PhD with the BIOCOM-SC group at the Universitat Politècnica de Catalunya, I studied paediatric respiratory viruses in Catalonia, from epidemic forecasting to the effectiveness of immunisation programmes. I love science communication, teaching and writing, and outside the office you will usually find me with a book, or a pencil and a notebook for poems and stories.

<div class="chips">
  <span class="chip">Causal inference</span><span class="chip">Real-world evidence</span><span class="chip">Infectious disease modelling</span>
  <span class="chip">Pharmacoepidemiology</span><span class="chip">Paediatric public health</span>
</div>

## Experience and education

<ul class="timeline">
  <li><span class="when">Dec 2025 – now</span><span><strong>Postdoctoral researcher</strong>, Erasmus MC, Rotterdam (IHI-GREG)</span></li>
  <li><span class="when">Jun – Nov 2025</span><span><strong>Data scientist</strong>, Catalan Healthcare Institute (ICS), Barcelona</span></li>
  <li><span class="when">2021 – 2025</span><span><strong>PhD cum laude, Applied and Computational Physics</strong>, UPC Barcelona (BIOCOM-SC). Supervisors: Clara Prats and Antoni Soriano-Arandes; defended July 2025</span></li>
  <li><span class="when">2025</span><span><strong>MSc Bioinformatics and Biostatistics</strong>, UB and UOC</span></li>
  <li><span class="when">2021</span><span><strong>MSc Computational Biomedical Engineering</strong>, UPF</span></li>
  <li><span class="when">2020</span><span><strong>BSc Engineering Physics</strong>, UPC</span></li>
</ul>

<div class="section-head"><h2>Selected publications</h2><a href="{{ '/research/' | relative_url }}">All publications →</a></div>
{% for p in site.data.publications %}{% if p.featured %}{% include pub.html p=p %}{% endif %}{% endfor %}

<div class="section-head"><h2>Latest from the blog</h2><a href="{{ '/blog/' | relative_url }}">All posts →</a></div>
{% for post in site.posts limit:3 %}
<div class="post-item"><p class="pub-meta">{{ post.date | date: "%-d %B %Y" }}</p>
<h3><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h3></div>
{% endfor %}
