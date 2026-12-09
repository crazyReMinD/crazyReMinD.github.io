---
layout: tags
title: 标签
permalink: /tags/
---

{% assign sorted_tags = site.tags | sort %}
{% for tag in sorted_tags %}
<section class="category-group" id="{{ tag[0] | slugify }}">
  <h2 class="category-name">{{ tag[0] }}</h2>
  <ul class="post-list">
    {% for post in tag[1] %}
    <li><time>{{ post.date | date: "%Y-%m-%d" }}</time><a href="{{ post.url | relative_url }}">{{ post.title }}</a></li>
    {% endfor %}
  </ul>
</section>
{% endfor %}
