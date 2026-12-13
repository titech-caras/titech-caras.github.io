---
title: 修士論文
layout: text
permalink: /theses-master.html
---

## 修士論文
{% for thesis in site.data.theses-master %}
  {% if thesis.term %}<hr>
  <h4>{{ thesis.term }}</h4>
  {% else %}<ul style="list-style-type: none"><li>
  <b>{{ thesis.title }}</b><br>
  <span class="text-muted">{{ thesis.name }}</span>
  </li></ul>{% endif %}
{% endfor %}
