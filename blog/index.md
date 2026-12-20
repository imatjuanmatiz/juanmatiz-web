---
layout: page
title: "Blog de Juan Pablo Matiz, conferencista en IA y logística"
permalink: /blog/
seo:
  description: "Blog de Juan Pablo Matiz, conferencista de IA aplicada a logística y transporte. Notas de este sitio, El Dato Logístico y el archivo de ATIEMPPO."
---

<section class="page-hero">
  <div class="wrapper-narrow">
    <p class="post-kicker">Publicaciones</p>
    <h1 class="page-title-long">Blog de Juan Pablo Matiz sobre logística e IA</h1>
    <p class="page-subtitle">Escritura actual y archivo. Este sitio personal funciona como hub. Mi escritura más activa hoy vive en El Dato Logístico, en el laboratorio editorial de Atiemppo y en el trabajo que acompaña mis conferencias.</p>
  </div>
</section>

<section class="page-content">
  <div class="wrapper-narrow">

    {% if site.posts.size > 0 %}
    <section class="blog-recent" aria-labelledby="notas-recientes">
      <h2 id="notas-recientes">Notas recientes</h2>
      {% for post in site.posts limit:2 %}
      <article class="blog-entry">
        {% if post.image %}
        <a class="blog-thumbnail" href="{{ post.url | relative_url }}" tabindex="-1" aria-hidden="true">
          <img src="{{ post.image | relative_url }}" alt="" width="{{ post.image_width }}" height="{{ post.image_height }}" decoding="async">
        </a>
        {% endif %}
        <div>
          <p class="post-meta">{% if post.display_date %}{{ post.display_date }}{% else %}{{ post.date | date: "%d %b %Y" }}{% endif %} · {{ post.author | default: site.author.name }}</p>
          <h3 class="post-list-title"><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h3>
          <p class="post-excerpt">{{ post.description | default: post.excerpt | strip_html }}</p>
        </div>
      </article>
      {% endfor %}
    </section>
    {% endif %}

    <div class="cards-grid" style="margin-bottom:40px">
      <div class="card">
        <div class="card-icon blue"><i data-lucide="newspaper"></i></div>
        <h3>El Dato Logístico</h3>
        <p>Newsletter y archivo editorial sobre transporte, costos, señales de mercado, datos e IA aplicada.</p>
        <p><a href="https://www.eldatologistico.com/authors/juan-pablo-matiz" target="_blank" rel="noopener">Abrir publicaciones</a></p>
      </div>
      <div class="card">
        <div class="card-icon dark"><i data-lucide="flask-conical"></i></div>
        <h3>Blog de Atiemppo</h3>
        <p>Notas sobre productos, agentes, automatizaciones, implementación y proyectos vivos conectados con logística e IA.</p>
        <p><a href="https://atiemppo.com/blog/" target="_blank" rel="noopener">Ir al blog</a></p>
      </div>
      <div class="card">
        <div class="card-icon gold"><i data-lucide="mic"></i></div>
        <h3>Conferencias de logística</h3>
        <p>Temas, experiencias y notas de Juan Pablo Matiz como conferencista en logística, transporte, datos e IA aplicada.</p>
        <p><a href="/conferencias/">Ver conferencias</a> · <a href="https://atiemppo.com/blog/conferencias/" target="_blank" rel="noopener">Blog de conferencias en ATIEMPPO</a></p>
      </div>
    </div>

    {% if site.posts.size > 2 %}
    <h2 style="margin-bottom:10px">Archivo en este sitio</h2>
    <p style="color:var(--text-secondary);margin-bottom:28px">Aquí quedan publicaciones anteriores y piezas que ayudan a entender la trayectoria detrás de lo que estoy construyendo hoy.</p>

    <ul class="post-list">
      {% for post in site.posts offset:2 %}
      <li class="post-list-item">
        <h3 class="post-list-title"><a href="{{ post.url }}">{{ post.title }}</a></h3>
        <p class="post-meta">{% if post.display_date %}{{ post.display_date }}{% else %}{{ post.date | date: "%d %b %Y" }}{% endif %} · {{ post.author | default: site.author.name }}</p>
        <p class="post-excerpt">{{ post.description | default: post.excerpt | strip_html }}</p>
      </li>
      {% endfor %}
    </ul>
    {% endif %}
  </div>
</section>
