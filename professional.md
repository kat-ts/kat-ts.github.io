---
title: Professional
permalink: /professional/
layout: default
quote: Nur tun, was ich will und woll'n, was ich tu.
---
{% include divider.html %}
<p class="prof-links">
  <a href="/assets/pdfs/kat_ts_cv.pdf" download aria-label="CV">
    <svg xmlns="http://www.w3.org/2000/svg" viewBox="1 1 18 18" height="18px" width="18px" fill="currentColor"><path d="M4.5,17q-0.62,0-1.06-0.44T3,15.5V4.5Q3,3.88 3.44,3.44T4.5,3h11q0.62,0 1.06,0.44T17,4.5v6.67l-2.6,2.58l-1.75-1.77L9.46,15.17L11.29,17H4.5ZM9,10.75h5V9.25H9v1.5ZM9,7.5h5V6H9V7.5ZM14.4,18l-2.81-2.83l1.06-1.06l1.75,1.77l3.54-3.54L19,13.4L14.4,18ZM7.28,10.54Q7.5,10.32 7.5,10T7.29,9.47T6.75,9.25T6.22,9.46T6,10t0.21,0.54t0.53,0.22t0.54-0.21Zm0-3.25Q7.5,7.07 7.5,6.75T7.29,6.22T6.75,6T6.22,6.21T6,6.75T6.21,7.28T6.75,7.5T7.28,7.29Z"/></svg>
    <span class="link-text">CV</span>
  </a>
  <a href="https://linkedin.com/in/ekaterina-tsypkaikina" aria-label="LinkedIn">
    <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 16 18" height="18px" width="18px" fill="currentColor" fill-rule="evenodd"><g transform="translate(1,1) scale(0.6)"><path d="M2 0h20a2 2 0 0 1 2 2v20a2 2 0 0 1-2 2H2a2 2 0 0 1-2-2V2a2 2 0 0 1 2-2zm18.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433a2.062 2.062 0 1 1 0-4.125 2.062 2.062 0 0 1 0 4.125zM7.119 20.452H3.555V9h3.564v11.452z"/></g></svg>
    <span class="link-text">LinkedIn</span>
  </a>
</p>

{% include divider.html %}

{% assign tags = "event,achievement" | split: "," %}
{% for tag in tags %}
  {% assign tagged = site.entries | where: "web-tags", tag | where: "web-section", "professional" %}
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
