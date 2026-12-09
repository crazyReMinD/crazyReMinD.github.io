---
layout: page
title: 归档
permalink: /archives/
---

{% assign current_year = '' %}
{% for post in site.posts %}
  {% assign year = post.date | date: '%Y' %}
  {% if year != current_year %}
    {% if current_year != '' %}</ul>{% endif %}
    <h2 class="category-name">{{ year }}</h2>
    <ul class="post-list">
    {% assign current_year = year %}
  {% endif %}
  <li><time>{{ post.date | date: "%m-%d" }}</time><a href="{{ post.url | relative_url }}">{{ post.title }}</a></li>
{% endfor %}
{% if current_year != '' %}</ul>{% endif %}
