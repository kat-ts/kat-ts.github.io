---
title: Personal
permalink: /personal/
layout: default
---
> 𝒴ℴ𝓊 𝓃ℯℯ𝒹 𝓉ℴ 𝒷ℯ𝓁𝒾ℯ𝓋ℯ 𝒾𝓃 𝓉𝒽𝒾𝓃ℊ𝓈 𝓉𝒽𝒶𝓉 𝒶𝓇ℯ𝓃'𝓉 𝓉𝓇𝓊ℯ. ℋℴ𝓌 ℯ𝓁𝓈ℯ 𝒸𝒶𝓃 𝓉𝒽ℯ𝓎 𝒷ℯ𝒸ℴ𝓂ℯ?

{% assign tags = "app,concert,photoshoot,recording,apparel,blog" | split: "," %}
{% for tag in tags %}
  {% assign tagged = site.entries | where_exp: "entry", "entry.tags contains tag and entry.section == 'personal'" %}
  {% if tagged.size > 0 %}
  <h2>{{ tag | capitalize }}</h2>
  {% for entry in tagged %}
<div class="card">
  <div>
    <div class="title"><a href="{{ entry.url }}">{{ entry.title }}</a></div>
    {% if entry.description %}<div class="desc">{{ entry.description }}</div>{% endif %}
  </div>
  <div class="date">{{ entry.date | date: "%d %b %Y" }}</div>
</div>
  {% endfor %}
  {% endif %}
{% endfor %}