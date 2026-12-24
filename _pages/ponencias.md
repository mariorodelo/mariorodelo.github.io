---
layout: page
permalink: /ponencias/
title: Ponencias
description: Ponencias, conferencias y paneles en congresos y eventos académicos.
nav: true
nav_order: 2
---

<style>
  .pon { padding: 0.7rem 0; border-bottom: 1px solid var(--global-divider-color); }
  .pon-titulo { font-weight: 500; }
  .pon-tipo { color: var(--global-theme-color); }
  .pon-anio { margin-top: 2.2rem; }
</style>

{% assign anio = "" %}
{% for p in site.data.ponencias %}
{% if p.anio != anio %}{% assign anio = p.anio %}
<h2 class="pon-anio">{{ anio }}</h2>
{% endif %}
<div class="pon"><div class="pon-titulo">{{ p.titulo }}</div><div><span class="pon-tipo">{{ p.tipo }}.</span> {{ p.evento }}</div>{% if p.con %}<div>Con {{ p.con }}</div>{% endif %}</div>
{% endfor %}
