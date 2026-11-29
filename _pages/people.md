---
layout: page
title: People
permalink: /people/
wide: true
---
<section class="people-section" aria-labelledby="pi-title">
  <h2 id="pi-title">Principal investigator</h2>
  <article class="person-card">
    <img src="{{ '/people/images/headshot_2026.jpg' | relative_url }}" alt="" width="240" height="240">
    <h3><a href="https://engineering.tamu.edu/mechanical/profiles/saripalli-srikanth.html">Dr. Srikanth Saripalli</a></h3>
    <p>Professor, Mechanical Engineering</p>
  </article>
</section>

<section class="people-section" aria-labelledby="profiles-title">
  <h2 id="profiles-title">Lab member profiles</h2>
  <div class="people-grid">
    {% for person in site.people %}
      <article class="person-card">
        {% if person.image %}
          <img src="{{ '/people/images/' | append: person.image | relative_url }}" alt="" width="240" height="240" loading="lazy">
        {% endif %}
        <h3>{% if person.show_profile %}<a href="{{ person.url | relative_url }}">{{ person.title | escape }}</a>{% else %}{{ person.title | escape }}{% endif %}</h3>
      </article>
    {% endfor %}
  </div>
</section>
<p class="archive-links"><a href="{{ '/alumni/' | relative_url }}">Alumni and former students</a></p>
