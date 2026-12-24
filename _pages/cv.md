---
layout: page
permalink: /cv/
title: Hoja de Vida
description: Contador Público, Economista y Magíster en Tributación. Barranquilla, Colombia.
nav: true
nav_order: 4
---

{% assign hv = site.data.hoja_de_vida %}

<style>
  .hv-fila { display: flex; gap: 1.25rem; padding: 0.7rem 0; border-bottom: 1px solid var(--global-divider-color); }
  .hv-fecha { flex: 0 0 8.5rem; font-weight: 500; color: var(--global-theme-color); }
  .hv-titulo { font-weight: 500; }
  .hv-fila ul { margin: 0.3rem 0 0; padding-left: 1.2rem; }
  .hv-seccion { margin-top: 2.2rem; }
  @media (max-width: 576px) { .hv-fila { flex-direction: column; gap: 0.1rem; } .hv-fecha { flex: none; } }
</style>

<p>{{ hv.perfil }}</p>
<p>Ver también: <a href="{{ '/publications/' | relative_url }}">Publicaciones</a> · <a href="{{ '/ponencias/' | relative_url }}">Ponencias</a> · <a href="https://scienti.minciencias.gov.co/cvlac/visualizador/generarCurriculoCv.do?cod_rh=0000055413">CvLAC completo</a></p>

{% assign secciones = "experiencia|Experiencia,educacion|Educación,reconocimientos|Reconocimientos,formacion|Formación complementaria" | split: "," %}
{% for s in secciones %}
{% assign par = s | split: "|" %}
{% assign clave = par[0] %}
{% assign filas = hv[clave] %}
<h2 class="hv-seccion">{{ par[1] }}</h2>
{% for e in filas %}
<div class="hv-fila"><div class="hv-fecha">{{ e.fecha }}</div><div><div class="hv-titulo">{{ e.titulo }}</div><div>{{ e.lugar }}</div>{% if e.detalles %}<ul>{% for d in e.detalles %}<li>{{ d }}</li>{% endfor %}</ul>{% endif %}</div></div>
{% endfor %}
{% endfor %}
