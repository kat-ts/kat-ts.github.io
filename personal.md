---
title: Personal
permalink: /personal/
layout: default
quote: You need to believe in things that aren't true. How else can they become?
---
{% include divider.html %}

{% assign tags = "app,concert,photoshoot,recording,apparel,blog" | split: "," %}
{% for tag in tags %}
  {% assign tagged = site.entries | where: "web-tags", tag | where: "web-section", "personal" %}
  {% if tagged.size > 0 %}
  <h2>{{ tag | capitalize }}</h2>
  {% for entry in tagged %}
  <div class="card">
    <div class="title"><a href="{{ entry.url }}">{{ entry.title }}</a></div>
    {% if entry.description %}<div class="desc">{{ entry.description }}</div>{% endif %}
    <div class="date">{{ entry.date | date: "%d %b %Y" }}</div>
  </div>
  {% endfor %}
  {% endif %}
{% endfor %}

{% include divider.html %}
