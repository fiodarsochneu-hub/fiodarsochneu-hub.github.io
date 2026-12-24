---
layout: default
title: Личный дневник и общие записи
permalink: /diary/
---
[← Вернуться на главную (Экономика и Госзакупки)]({{ '/' | relative_url }})

{% capture real_current_month %}{{ "now" | date: "%m.%Y" }}{% endcapture %}

---
### ✍️ Новые записи в блоге (Общие)

{% assign count = 0 %}
{% for post in site.posts %}
  {% unless post.path contains "_posts/other-topics/" or post.path contains "_posts/economy/" or post.path contains "_posts/government-procurement/" or post.path contains "_posts/history/" or post.path contains "_posts/life-story/" %}
* **{{ post.date | date: "%d.%m.%Y" }}** — [{{ post.title }}]({{ post.url | relative_url }})
  {{ post.excerpt }}
    {% assign count = count | plus: 1 %}
    {% if count == 3 %}{% break %}{% endif %}
  {% endunless %}
{% endfor %}

{% assign total_general = 0 %}
{% for post in site.posts %}
  {% unless post.path contains "_posts/other-topics/" or post.path contains "_posts/economy/" or post.path contains "_posts/government-procurement/" or post.path contains "_posts/history/" or post.path contains "_posts/life-story/" %}
    {% assign total_general = total_general | plus: 1 %}
  {% endunless %}
{% endfor %}

{% if total_general == 0 %}
* Пока нет общих записей.
{% endif %}

{% if total_general > 3 %}
<details style="margin-top: 15px; cursor: pointer;">
  <summary style="font-weight: bold; color: #0066cc;">📂 Показать более старые общие записи...</summary>
  
  {% assign skip_count = 0 %}
  {% assign current_month = "" %}
  {% assign inside_details = false %}

  {% for post in site.posts %}
    {% unless post.path contains "_posts/other-topics/" or post.path contains "_posts/economy/" or post.path contains "_posts/government-procurement/" or post.path contains "_posts/history/" or post.path contains "_posts/life-story/" %}
      {% assign skip_count = skip_count | plus: 1 %}
      
      {% if skip_count > 3 %}
        {% capture post_month %}{{ post.date | date: "%m.%Y" }}{% endcapture %}
        
        {% if post_month != current_month %}
          {% if inside_details %}
            </ul>
            </details>
          {% endif %}
          
          {% assign m = post.date | date: "%m" %}
          {% case m %}
            {% when '01' %}{% assign month_name = 'Январь' %}
            {% when '02' %}{% assign month_name = 'Февраль' %}
            {% when '03' %}{% assign month_name = 'Март' %}
            {% when '04' %}{% assign month_name = 'Апрель' %}
            {% when '05' %}{% assign month_name = 'Май' %}
            {% when '06' %}{% assign month_name = 'Июнь' %}
            {% when '07' %}{% assign month_name = 'Июль' %}
            {% when '08' %}{% assign month_name = 'Август' %}
            {% when '09' %}{% assign month_name = 'Сентябрь' %}
            {% when '10' %}{% assign month_name = 'Октябрь' %}
            {% when '11' %}{% assign month_name = 'Ноябрь' %}
            {% when '12' %}{% assign month_name = 'Декабрь' %}
          {% endcase %}
          
          {% if post_month == real_current_month %}
            {% assign open_attribute = "open" %}
          {% else %}
            {% assign open_attribute = "" %}
          {% endif %}
          
          <details {{ open_attribute }} style="margin-left: 15px; margin-top: 10px; cursor: pointer;">
            <summary style="font-weight: bold; color: #333333; margin-bottom: 5px;">📅 {{ month_name }} {{ post.date | date: "%Y" }} г.</summary>
            <ul style="list-style-type: disc; padding-left: 20px; margin-top: 5px;">
          
          {% assign current_month = post_month %}
          {% assign inside_details = true %}
        {% endif %}

        <li style="margin-bottom: 5px;">
          <strong>{{ post.date | date: "%d.%m.%Y" }}</strong> — <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
        </li>
      {% endif %}
    {% endunless %}
  {% endfor %}

  {% if inside_details %}
    </ul>
    </details>
  {% endif %}
</details>
{% endif %}

{% include category_section.html title="Жизненные истории" folder="_posts/life-story/" empty_text="Пока нет записей в разделе «Жизненные истории»." %}

***

### [facebook](https://facebook.com)
### [youtube](https://youtube.com)
