---
layout: default
title: About
permalink: /
profile:
  image: sixing-yang.webp
---

{% assign work = site.projects | sort: 'importance' %}
{% assign profile = site.data.profile %}
{% assign nexiq = profile.experience | where: "company", "NexIQ" | first %}

<section class="intro" aria-labelledby="name">
  <img class="portrait" src="{{ page.profile.image | prepend: '/assets/img/' | relative_url | bust_file_cache }}" width="768" height="1024" fetchpriority="high" alt="Sixing Yang">
  <div class="identity">
    <h1 id="name">{{ site.title }}</h1>
    <p class="affiliation">Computer Science <span class="join">at </span><a href="https://www.zju.edu.cn/english/">Zhejiang University</a></p>
  </div>
  <div class="bio">
    <p>I’m an undergraduate studying reinforcement learning, robotics and AI agents. I expect to graduate in June&nbsp;2027.</p>
    <p>How do small errors build up over many steps? I’ve explored this question in <a href="{{ '/projects/motion-retargeting/' | relative_url }}">humanoid motion tracking</a> and <a href="{{ '/projects/s3p/' | relative_url }}">S3P</a>, a model for predicting how physical systems evolve.</p>
    <p>I also study how <a href="{{ '/projects/tool-use/' | relative_url }}">agents use evidence from tools</a>. At <a href="{{ nexiq.url }}">{{ nexiq.company }}</a> in Singapore, I help build agents that investigate retail data.</p>
    <div class="contact-links">
      <a href="mailto:{{ site.data.socials.email }}"><svg viewBox="0 0 24 24" aria-hidden="true"><rect x="2" y="4.5" width="20" height="15" rx="2"/><path d="m3 6 9 7 9-7"/></svg>Email</a>
      <a href="https://github.com/{{ site.data.socials.github_username }}"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M9 21v-3c-3 .8-4-.8-5-2m11 5v-4c0-1-.3-1.6-.8-2 3.3-.3 6.3-1.7 6.3-6C20.5 7.4 20 6 19 5c.3-1 .2-2.4-.3-3.2-1.4.1-3 1-4 1.7a13 13 0 0 0-5.4 0c-1-.7-2.6-1.6-4-1.7C4.8 2.6 4.7 4 5 5 4 6 3.5 7.4 3.5 9c0 4.3 3 5.7 6.3 6-.5.4-.8 1-.8 2v1"/></svg>GitHub</a>
      <a href="{{ '/cv/' | relative_url }}"><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M14 2H5v20h14V7l-5-5v5h5M9 12h6M9 16h6"/></svg>CV</a>
    </div>
  </div>
</section>

<section class="chapter" aria-labelledby="selected">
  <div class="section-heading">
    <h2 id="selected">Selected research</h2>
    <a href="{{ '/projects/' | relative_url }}">All projects <span aria-hidden="true">→</span></a>
  </div>
  {% for project in work %}
  {% if project.category == 'Research' %}
  <a class="study" href="{{ project.url | relative_url }}">
    <img width="176" height="112" src="{{ project.illustration | prepend: '/assets/img/' | append: '.svg' | relative_url }}" alt="" loading="lazy">
    <div>
      <h3>{{ project.title }} <span aria-hidden="true">↗</span></h3>
      <p class="credit">{{ project.institution }}</p>
      <p>{{ project.description }}</p>
    </div>
  </a>
  {% endif %}
  {% endfor %}
</section>

<section class="chapter" aria-labelledby="industry">
  <div class="section-heading">
    <h2 id="industry">Industry experience</h2>
    <a href="{{ '/cv/' | relative_url }}">Full CV <span aria-hidden="true">→</span></a>
  </div>
  {% for job in profile.experience %}
  <div class="entry">
    <div class="entry-title">
      <h3>{% if job.url %}<a href="{{ job.url }}">{{ job.company }} <span aria-hidden="true">↗</span></a>{% else %}{{ job.company }}{% endif %}</h3>
      <span>{{ job.period }}</span>
    </div>
    <p class="credit">{{ job.role }}</p>
    <p>{{ job.summary }}</p>
  </div>
  {% endfor %}
</section>

<section class="chapter" aria-labelledby="writing">
  <div class="section-heading">
    <h2 id="writing">Selected writing</h2>
    <a href="{{ site.blog_url }}">Blog <span aria-hidden="true">↗</span></a>
  </div>
  {% for post in profile.writing %}
  <div class="entry-title">
    <a href="{{ post.path | prepend: site.blog_url }}">{{ post.title }} <span aria-hidden="true">↗</span></a>
    <span>{{ post.date | date: "%b %Y" }}</span>
  </div>
  {% endfor %}
  <p>These posts are in Chinese. <a href="{{ site.blog_url }}rss.xml">Subscribe via RSS</a></p>
</section>

<p class="invitation">For research and collaboration, email me at <a href="mailto:{{ site.data.socials.email }}">{{ site.data.socials.email }}</a>.</p>
