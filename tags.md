---
layout: default
title: Метки записей
permalink: /tags/
---

<h2 id="page-title">Все записи по меткам</h2>
<p>
  <a href="{{ '/' | relative_url }}">← Вернуться на главную</a>
  <span id="show-all-wrap" style="display: none; margin-left: 15px;">

    | <a href="{{ '/tags/' | relative_url }}" onclick="showAllTags(); return false;">Показать все метки</a>
  </span>
</p>

{% capture tag_names %}{% for tag in site.tags %}{{ tag[0] }}|{% endfor %}{% endcapture %}
{% assign sorted_tag_names = tag_names | split: '|' | sort %}

{% for item in sorted_tag_names %}
  {% assign tag_name = item | strip %}
  {% if tag_name != '' %}
    {% assign tag_slug = tag_name | url_encode %}
    {% assign posts_list = site.tags[tag_name] %}

    <div class="tag-section" id="{{ tag_slug }}" data-tag-name="{{ tag_name }}">
      <h3 style="margin-top: 25px; border-bottom: 1px solid #eee; padding-bottom: 5px;">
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
    </div>
  {% endif %}
{% endfor %}

<script>
  function filterByHash() {
    const hash = window.location.hash.substring(1);
    const sections = document.querySelectorAll('.tag-section');
    const titleEl = document.getElementById('page-title');
    const showAllWrap = document.getElementById('show-all-wrap');

    if (!hash) {
      showAllTags();
      return;
    }

    let found = false;
    sections.forEach(sec => {
      if (sec.id === hash) {
        sec.style.display = 'block';
        titleEl.textContent = 'Записи по метке: #' + sec.getAttribute('data-tag-name');
        found = true;
      } else {
        sec.style.display = 'none';
      }
    });

    if (found) {
      showAllWrap.style.display = 'inline';
    } else {
      showAllTags();
    }
  }

  function showAllTags() {
    document.querySelectorAll('.tag-section').forEach(sec => sec.style.display = 'block');
    document.getElementById('page-title').textContent = 'Все записи по меткам';
    document.getElementById('show-all-wrap').style.display = 'none';
    if (window.location.hash) {
      history.replaceState(null, null, window.location.pathname);
    }
  }

  window.addEventListener('DOMContentLoaded', filterByHash);
  window.addEventListener('hashchange', filterByHash);
</script>
