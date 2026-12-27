---
layout: page
permalink: /repositories/
title: repositories
description: I use three GitHub accounts. Here’s what I contributed through each one, including work in team and upstream repositories.
nav: true
nav_order: 4
---

<nav aria-label="Jump to GitHub account" class="d-flex flex-wrap">
  {% for account in site.data.repositories.accounts %}
    <a class="mr-3 mb-2" href="#{{ account.username }}">@{{ account.username }}</a>
  {% endfor %}
</nav>

{% for account in site.data.repositories.accounts %}
<section class="mt-4" aria-labelledby="{{ account.username }}">
  <h2 id="{{ account.username }}" style="scroll-margin-top: 6rem">
    <a href="https://github.com/{{ account.username }}">@{{ account.username }}</a>
  </h2>
  <p>{{ account.focus }}</p>
  {% for item in account.contributions %}
    {% assign repo_url = item.repo | prepend: 'https://github.com/' %}
    <article class="border-top py-3">
      <h3 class="h5 text-break"><a href="{{ repo_url }}">{{ item.repo }}</a></h3>
      <p class="mb-1">{{ item.text | escape }}</p>
      {% for link in item.links %}
        <a href="{{ repo_url }}/{{ link[1] }}">{{ link[0] | escape }}</a>{% unless forloop.last %} · {% endunless %}
      {% endfor %}
    </article>
  {% endfor %}
</section>
{% endfor %}
