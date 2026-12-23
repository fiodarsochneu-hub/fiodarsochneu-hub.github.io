---
layout: default
title: Метки записей
permalink: /tags/
---

<h2>Все записи по меткам</h2>
<p><a href="{{ '/' | relative_url }}">← Вернуться на главную</a></p>

{% for tag in site.tags %}
  {% assign tag_name = tag[0] %}
  {% assign posts_list = tag[1] %}

  <h3 id="{{ tag_name | url_encode }}" style="margin-top: 25px; border-bottom: 1px solid #eee; padding-bottom: 5px;">
    #{{ tag_name }} ({{ posts_list.size }})
  </h3>
  <ul>
    {% for post in posts_list %}
      <li>
        <strong>{{ post.date | date: "%d.%m.%Y" }}</strong> — 
        <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
      </li>
    {% endfor %}
  </ul>
{% endfor %}
