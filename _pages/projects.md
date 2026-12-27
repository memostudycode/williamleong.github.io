---
layout: page
title: projects
permalink: /projects/
description: Selected projects and open-source contributions, grouped by the GitHub account I used.
nav: true
nav_order: 3
---

All three usernames are mine. For projects that span accounts, see [my contributions by account]({{ '/repositories/' | relative_url }}).

<div class="projects">
  {% assign groups = site.data.repositories.accounts | map: 'username' | push: 'other' %}
  {% for group in groups %}
    {% assign entries = site.projects | where: 'category', group | sort: 'importance' %}
    {% if entries.size > 0 %}
      <h2 class="category" id="{{ group }}">
        {% if group == 'other' %}Other projects{% else %}<a href="{{ '/repositories/' | relative_url }}#{{ group }}">@{{ group }}</a>{% endif %}
      </h2>
      <div class="row row-cols-1 row-cols-md-3">
        {% for project in entries %}
          {% include projects.liquid %}
        {% endfor %}
      </div>
    {% endif %}
  {% endfor %}
</div>
