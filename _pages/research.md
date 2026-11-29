---
layout: page
title: Research
permalink: /research/
description: Projects in autonomous ground and aerial systems, from sensor calibration to field deployment.
wide: true
---
{% assign projects = site.research | sort: 'date' | reverse %}
{% assign go = site.data.publications | where: 'dataset_title', 'The Great Outdoors (GO)' %}
{% assign projects = go | concat: projects %}
{% include project-grid.html projects=projects %}
<p class="archive-links"><a href="{{ '/research_past/' | relative_url }}">Past research projects</a></p>
