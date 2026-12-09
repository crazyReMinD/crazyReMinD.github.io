---
layout: categories
title: 分类
permalink: /categories/
---

{% assign sorted_categories = site.categories | sort %}
{% for category in sorted_categories %}
<section class="category-group" id="{{ category[0] }}">
  <h2 class="category-name">{{ category[0] }}</h2>
  <ul class="post-list">
    {% for post in category[1] %}
    <li><time>{{ post.date | date: "%Y-%m-%d" }}</time><a href="{{ post.url | relative_url }}">{{ post.title }}</a></li>
    {% endfor %}
  </ul>
</section>
{% endfor %}
