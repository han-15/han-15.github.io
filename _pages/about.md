---
layout: home
permalink: /
title: ""
excerpt: ""
redirect_from:
  - /new-home/
  - /about/
  - /about.html
---

<section class="hero" aria-labelledby="name">
  <div class="hero-text">
    <h1 id="name">Shu Han</h1>
    <p class="hero-role">
      Ph.D. Student <br>
      University of Wisconsin–Madison
    </p>
    <p>
      I am a first-year Ph.D. student at the University of Wisconsin–Madison,
      advised by <a href="https://engineering.wisc.edu/directory/profile/xiaopeng-li/">Prof. Xiaopeng Li</a>.
      Before that, I received my B.E. in Software Engineering from Wuhan University, where I worked with
      <a href="https://scholar.google.com/citations?user=SAUCVsEAAAAJ&hl=en">Prof. Gui-Song Xia</a> and
      <a href="https://levenberg.github.io/">Prof. Huai Yu</a>, and was a research intern at AIR, Tsinghua University
      with <a href="https://sites.google.com/view/fromandto">Prof. Hao Zhao</a>.
    </p>
    <p class="interests-label" id="interests-label">Research Interests</p>
    <ul class="interests" aria-labelledby="interests-label">
      <li>World Modeling</li>
      <li>Embodied AI</li>
      <li>Robotics</li>
      <li>Autonomous Driving</li>
    </ul>
    <ul class="contact">
      {% if site.author.email %}
      <li><a href="mailto:{{ site.author.email }}">
        <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M3 5h18a1 1 0 0 1 1 1v12a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1V6a1 1 0 0 1 1-1zm1 2.4V17h16V7.4l-8 5.3-8-5.3zM5.2 7 12 11.5 18.8 7H5.2z"/></svg>
        Email</a></li>
      {% endif %}
      {% if site.author.googlescholar %}
      <li><a href="{{ site.author.googlescholar }}">
        <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 3 1 9l11 6 9-4.9V17h2V9L12 3zM5 13.2v4L12 21l7-3.8v-4L12 17l-7-3.8z"/></svg>
        Google Scholar</a></li>
      {% endif %}
      {% if site.author.github %}
      <li><a href="https://github.com/{{ site.author.github }}">
        <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 .5C5.73.5.5 5.73.5 12c0 5.08 3.29 9.39 7.86 10.91.58.11.79-.25.79-.56v-2c-3.2.7-3.87-1.37-3.87-1.37-.52-1.33-1.28-1.69-1.28-1.69-1.04-.71.08-.7.08-.7 1.15.08 1.76 1.18 1.76 1.18 1.03 1.76 2.69 1.25 3.35.96.1-.75.4-1.25.73-1.54-2.55-.29-5.24-1.28-5.24-5.69 0-1.26.45-2.29 1.18-3.09-.12-.29-.51-1.46.11-3.05 0 0 .97-.31 3.17 1.18a11 11 0 0 1 5.77 0c2.2-1.49 3.17-1.18 3.17-1.18.63 1.59.23 2.76.11 3.05.74.8 1.18 1.83 1.18 3.09 0 4.42-2.69 5.39-5.26 5.68.41.36.78 1.06.78 2.14v3.17c0 .31.21.68.8.56A11.5 11.5 0 0 0 23.5 12C23.5 5.73 18.27.5 12 .5z"/></svg>
        GitHub</a></li>
      {% endif %}
    </ul>
  </div>
  <img class="hero-photo" src="{{ '/images/avatar.jpg' | relative_url }}" alt="Photo of Shu Han" width="220" height="220">
</section>

<section id="publications" class="section">
  <div class="section-head">
    <h2>Selected Publications</h2>
    <span class="section-note">* Equal contribution</span>
  </div>
  <ol class="pubs">
    {% for p in site.data.publications %}
    {% assign authors = p.authors | replace: "*", "<sup>*</sup>" | replace: "Shu Han", '<span class="me">Shu Han</span>' %}
    <li class="pub">
      {% if p.image %}
      <figure class="pub-thumb">
        <img src="{{ '/images/' | append: p.image | relative_url }}" alt="{{ p.title | split: ':' | first }} figure" loading="lazy">
      </figure>
      {% endif %}
      <div class="pub-body">
        <h3>{{ p.title }}</h3>
        <p class="pub-authors">{{ authors }}</p>
        {% if p.venue %}<p class="pub-venue">{{ p.venue }}</p>{% endif %}
        {% if p.links.size > 0 %}
        <p class="pub-links">
          {% for l in p.links %}<a href="{{ l.url }}">{{ l.name }}</a>{% endfor %}
        </p>
        {% endif %}
      </div>
    </li>
    {% endfor %}
  </ol>
</section>

<section id="experience" class="section">
  <div class="section-head"><h2>Research Experience</h2></div>
  <ul class="rows">
    {% for e in site.data.timeline.experience %}
    <li class="row">
      <img class="row-logo" src="{{ '/images/' | append: e.logo | relative_url }}" alt="" loading="lazy">
      <div class="row-main">
        <h3>{{ e.role }}</h3>
        <p><a href="{{ e.url }}">{{ e.org }}</a></p>
        <p class="row-sub">Advisor{% if e.advisors.size > 1 %}s{% endif %}:
          {% for a in e.advisors %}<a href="{{ a.url }}">{{ a.name }}</a>{% unless forloop.last %}, {% endunless %}{% endfor %}
        </p>
        {% if e.topics %}
        <ul class="row-topics" aria-label="Topics">
          {% for t in e.topics %}<li>{{ t }}</li>{% endfor %}
        </ul>
        {% endif %}
      </div>
      <span class="row-date">{{ e.date }}</span>
    </li>
    {% endfor %}
  </ul>
</section>

<section id="education" class="section">
  <div class="section-head"><h2>Education</h2></div>
  <ul class="rows">
    {% for e in site.data.timeline.education %}
    <li class="row">
      <img class="row-logo" src="{{ '/images/' | append: e.logo | relative_url }}" alt="" loading="lazy">
      <div class="row-main">
        <h3>{{ e.degree }}</h3>
        <p class="row-major">{{ e.major }}</p>
        <p><a href="{{ e.url }}">{{ e.org }}</a></p>
        {% if e.detail != "" %}<p class="row-sub">{{ e.detail }}</p>{% endif %}
      </div>
      <span class="row-date">{{ e.date }}</span>
    </li>
    {% endfor %}
  </ul>
</section>

<section class="visitors" aria-label="Visitor map">
  <script type="text/javascript" id="mapmyvisitors" src="https://mapmyvisitors.com/map.js?cl=c4c8cf&w=300&t=tt&d=zSEhmIfr3YpV77ZTwzKllyteVaCbfpPC20MieKREKPE&co=fcfcfb&ct=5f6368&cmo=b5121b&cmn=e8590c"></script>
</section>
