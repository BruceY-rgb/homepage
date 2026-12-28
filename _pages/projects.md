---
layout: default
title: Projects
permalink: /projects/
description: Sixing Yang’s projects in humanoid robotics, neural surrogates, tool use in AI agents, brain imaging and collaborative coding.
nav: true
nav_order: 1
---

{% assign work = site.projects | sort: 'importance' %}

<h1>Projects</h1>

{% assign categories = work | map: "category" | uniq %}
{% for category in categories %}

<section class="chapter" aria-label="{{ category }}">
  <h2>{{ category }}</h2>
  {% assign group = work | where: "category", category %}
  {% for project in group %}
  <a class="study" href="{{ project.url | relative_url }}">
    <img width="176" height="112" src="{{ project.illustration | prepend: '/assets/img/' | append: '.svg' | relative_url }}" alt="">
    <div>
      <h3>{{ project.title }} <span aria-hidden="true">↗</span></h3>
      <p class="credit">{{ project.institution }} · {{ project.period }}</p>
      <p>{{ project.description }}</p>
    </div>
  </a>
  {% endfor %}
</section>
{% endfor %}
