---
title: Projects
icon: fas fa-diagram-project
order: 2
permalink: /projects/
shell: false
---

<div class="container">
  <header class="page-head">
    <p class="eyebrow">TECHNICAL PORTFOLIO</p>
    <h1>Projects</h1>
    <p>Hands-on cybersecurity work, labs, and investigations.</p>
  </header>

  <div class="grid grid-2">
    {% assign cyber_posts = site.posts | where_exp: "p", "p.categories contains 'cybersecurity'" %}
    {% for item in cyber_posts %}
      {% include card.html item=item %}
    {% endfor %}
  </div>

  <p class="lede">More projects and technical write-ups will be added as they are documented.</p>
</div>
