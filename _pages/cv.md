---
layout: default
permalink: /cv/
title: CV
cv_pdf: /assets/pdf/Sixing-Yang-CV.pdf
nav: true
nav_order: 3
description: Sixing Yang’s education, research, software projects, internships and honors.
---

{% assign profile = site.data.profile %}
{% assign work = site.projects | sort: "importance" %}
{% assign research = work | where: "category", "Research" %}
{% assign software = work | where: "category", "Software" %}
{% assign socials = site.data.socials %}

<article class="vita">
  <header>
    <div class="entry-title">
      <h1>{{ site.title }}</h1>
      <a href="{{ page.cv_pdf | relative_url | bust_file_cache }}" download>Download CV <span aria-hidden="true">↓</span> (PDF)</a>
    </div>
    <div class="vita-links">
      <a href="mailto:{{ socials.email }}">{{ socials.email }}</a>
      <a href="https://github.com/{{ socials.github_username }}">github.com/{{ socials.github_username }}</a>
      <a href="{{ site.url }}{{ site.baseurl }}/">Personal website</a>
    </div>
  </header>
  <section>
    <h2>Education</h2>
    <div class="entry-title"><h3>{{ profile.education.institution }}</h3><span>{{ profile.education.period }}</span></div>
    <p>{{ profile.education.degree }} · GPA {{ profile.education.gpa }}</p>
  </section>
  <section>
    <h2>Research</h2>
    {% for project in research %}
    <div class="entry">
      <div class="entry-title"><h3><a href="{{ project.url | relative_url }}">{{ project.title }}</a></h3><span>{{ project.period }}</span></div>
      <p class="credit">{{ project.institution }} · Advised by {{ project.advisor }}</p>
      {% if project.paper_title %}
      <p class="paper-ref"><cite>{{ project.paper_title }}</cite> · {{ project.role }} · {{ project.paper_status }}</p>
      {% endif %}
      <p>{{ project.cv_summary | default: project.description }}</p>
    </div>
    {% endfor %}
  </section>
  {% if software.size > 0 %}
  <section>
    <h2>Independent software</h2>
    {% for project in software %}
    <div class="entry">
      <div class="entry-title"><h3><a href="{{ project.url | relative_url }}">{{ project.title }}</a></h3><span>{{ project.period }}</span></div>
      <p class="credit">Advised by {{ project.advisor }}</p>
      <p>{{ project.cv_summary | default: project.description }}</p>
    </div>
    {% endfor %}
  </section>
  {% endif %}
  <section class="internships">
    <h2>Internships</h2>
    {% for job in profile.experience %}
    <div class="entry">
      <div class="entry-title"><h3>{{ job.role }}</h3><span>{{ job.period }}</span></div>
      <p class="credit">{% if job.url %}<a href="{{ job.url }}">{{ job.full_name }} ↗</a>{% else %}{{ job.full_name }}{% endif %}</p>
      {% if job.projects == nil %}<p>{{ job.summary }}</p>{% endif %}
      {% for detail in job.details %}<p>{{ detail }}</p>{% endfor %}
      {% for project in job.projects %}
      <div class="job-project">
        <div class="entry-title"><strong>{{ project.title }}</strong><span>{{ project.period }}</span></div>
        <p>{{ project.detail }}</p>
      </div>
      {% endfor %}
    </div>
    {% endfor %}
  </section>
  <section>
    <h2>Honors at Zhejiang University</h2>
    <dl>
      {% for item in profile.honors %}
      <dt>{{ item.year }}</dt>
      <dd>{{ item.award }}</dd>
      {% endfor %}
    </dl>
  </section>
  <section>
    <h2>Technical skills</h2>
    <dl>
      {% for skill in profile.skills %}
      <dt>{{ skill[0] }}</dt>
      <dd>{{ skill[1] }}</dd>
      {% endfor %}
    </dl>
  </section>
  <section>
    <h2>Campus life and interests</h2>
    <dl>
      {% for activity in profile.activities %}
      <dt>{{ activity.period }}</dt>
      <dd>{{ activity.role }}</dd>
      {% endfor %}
      <dt>Interests</dt>
      <dd>{{ profile.interests }}</dd>
    </dl>
  </section>
</article>
