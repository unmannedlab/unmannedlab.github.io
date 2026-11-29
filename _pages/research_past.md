---
layout: page
title: Past Research
permalink: /research_past/
wide: true
---
{% assign projects = site.research_past | sort: 'date' | reverse %}
{% include project-grid.html projects=projects %}
<p class="archive-links"><a href="{{ '/research/' | relative_url }}">All research projects</a></p>
