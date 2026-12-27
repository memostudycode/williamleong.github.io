---
layout: about
title: about
permalink: /
subtitle: Computer Science undergraduate at <a href='https://www.zzuli.edu.cn/'>Zhengzhou University of Light Industry</a>. AMD ROCm Certified Associate.

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>Zhengzhou, Henan, China</p>

selected_papers: false # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: true # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: true
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

<div class="homepage-preview" markdown="1">
  <div class="homepage-ambient" aria-hidden="true">
    <svg class="homepage-ambient__night" viewBox="0 0 1000 1000" preserveAspectRatio="none" focusable="false">
      <circle class="ambient-star ambient-star--one" cx="115" cy="120" r="2" />
      <circle class="ambient-star ambient-star--two" cx="340" cy="260" r="1.5" />
      <circle class="ambient-star ambient-star--three" cx="825" cy="170" r="2" />
      <circle class="ambient-star ambient-star--four" cx="710" cy="510" r="1.5" />
      <circle class="ambient-star ambient-star--five" cx="205" cy="700" r="1.5" />
      <path class="ambient-moon" d="M886 85a35 35 0 1 0 37 48 29 29 0 0 1-37-48Z" />
    </svg>
    <svg class="homepage-ambient__day" viewBox="0 0 1000 1000" preserveAspectRatio="none" focusable="false">
      <path class="ambient-branch" d="M0 780c65 30 95 78 120 150m-79-109c32-1 48-15 58-43m-31 70c30 2 50-8 66-32m-53 77c31 5 54-3 74-23" />
      <path class="ambient-branch" d="M1000 170c-66 28-95 76-120 145m78-104c-31-1-47-15-57-42m31 69c-30 2-50-8-66-32m52 76c-30 5-53-3-73-23" />
      <path class="ambient-leaf" d="M79 818c-22-21-26-42-21-61 20 4 38 18 42 45-5 8-12 13-21 16Zm38 26c-4-27 4-46 20-58 13 16 17 38 4 62-8 3-16 2-24-4Zm-17-80c2-26 14-43 34-50 9 19 6 41-13 61-9 0-16-3-21-11Z" />
      <path class="ambient-leaf" d="M920 207c22-21 26-42 21-61-20 4-38 18-42 45 5 8 12 13 21 16Zm-38 26c4-27-4-46-20-58-13 16-17 38-4 62 8 3 16 2 24-4Zm17-80c-2-26-14-43-34-50-9 19-6 41 13 61 9 0 16-3 21-11Z" />
    </svg>
  </div>

Hi, I'm **William Leong**. I study Computer Science with a focus on embedded systems. I'm also the founder and CEO of [Eureka Lab](https://github.com/EurekaLabHQ/Eureka_Lab_Portfolio), where we build tools for developers.

[Explore my experience and organizations →]({{ '/experience/' | relative_url }})

**What I'm working on.** While reading Sebastian Raschka's _Build a Large Language Model (From Scratch)_, I wanted to see how the steps fit together in a working training tool. That led me to Eureka TrainKit. I'm also exploring how hardware choices affect machine learning workloads, from GPU acceleration to decentralized computing.

**Writing and community.** I share technical notes on my [blog]({{ '/blog/' | relative_url }}) and [LinkedIn](https://www.linkedin.com/in/william-leong-2b2aa0444/recent-activity/all/). I joined the GitHub Developer Program with KeyShield and signed the MLCommons Individual Contributor License Agreement.

**Selected projects**
{% assign trainkit_project = site.projects | where: "title", "Eureka TrainKit" | first %}
{% assign accelguard_project = site.projects | where: "title", "AccelGuard" | first %}
{% assign keyshield_project = site.projects | where: "title", "KeyShield" | first %}
{% assign tritobol_project = site.projects | where: "title", "Tritobol" | first %}
{% assign webscout_project = site.projects | where: "title", "WebScout" | first %}
{% assign meridian_project = site.projects | where: "title", "Meridian" | first %}
<div class="project-filters" role="group" aria-label="Filter projects by category">
  <button class="project-filter is-active" type="button" data-project-filter="all" aria-pressed="true">All</button>
  <button class="project-filter" type="button" data-project-filter="ai-ml" aria-pressed="false">AI &amp; ML</button>
  <button class="project-filter" type="button" data-project-filter="security" aria-pressed="false">Security</button>
  <button class="project-filter" type="button" data-project-filter="systems" aria-pressed="false">Systems</button>
</div>
<div class="project-card-grid">
  <article class="project-card" data-project-category="ai-ml">
    <h3><a href="{{ trainkit_project.url | relative_url }}">Eureka TrainKit</a></h3>
    <p>Configure and run training experiments from a terminal or a web dashboard.</p>
    <span class="project-card-category">AI &amp; ML</span>
  </article>
  <article class="project-card" data-project-category="systems">
    <h3><a href="{{ accelguard_project.url | relative_url }}">AccelGuard</a></h3>
    <p>Check for hardware and software compatibility issues before running a machine learning workload.</p>
    <span class="project-card-category">Systems</span>
  </article>
  <article class="project-card" data-project-category="security">
    <h3><a href="{{ keyshield_project.url | relative_url }}">KeyShield</a></h3>
    <p>Scan staged changes for exposed API keys before a Git commit.</p>
    <span class="project-card-category">Security</span>
  </article>
  <article class="project-card" data-project-category="ai-ml">
    <h3><a href="{{ tritobol_project.url | relative_url }}">Tritobol</a></h3>
    <p>Trim repeated text from LLM prompts to fit a token budget. I led the team at Kiroween 2026.</p>
    <span class="project-card-category">AI &amp; ML</span>
  </article>
  <article class="project-card" data-project-category="ai-ml">
    <h3><a href="{{ webscout_project.url | relative_url }}">WebScout</a></h3>
    <p>Answer questions with passages quoted directly from web pages.</p>
    <span class="project-card-category">AI &amp; ML</span>
  </article>
  <article class="project-card" data-project-category="systems">
    <h3><a href="{{ meridian_project.url | relative_url }}">Meridian</a></h3>
    <p>Explore decentralized infrastructure for machine learning. In development.</p>
    <span class="project-card-category">Systems</span>
  </article>
</div>
<p class="project-filter-status" aria-live="polite" aria-atomic="true"></p>

See [all projects]({{ '/projects/' | relative_url }}), [GitHub contributions by account]({{ '/repositories/' | relative_url }}) and my [CV]({{ '/cv/' | relative_url }}).

**Looking ahead.** I hope to pursue graduate study in machine learning. If you're experimenting with training tools or GPU computing, I'd love to hear what you're building.
</div>

<script defer src="{{ '/assets/js/homepage.js' | relative_url }}"></script>
