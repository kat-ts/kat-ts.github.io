---
title: Blog
permalink: /blog/
layout: default
quote: Small, beautiful events are what life is all about.
---
{% include divider.html %}

{% for post in site.posts %}
<div class="card">
  <div class="title"><a href="{{ post.url }}">{{ post.title }}</a></div>
  {% if post.description %}<div class="desc">{{ post.description }}</div>{% endif %}
  <div class="date">{{ post.date | date: "%d %b %Y" }}</div>
</div>
{% endfor %}

{% include divider.html %}
