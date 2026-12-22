---
permalink: /blog/
title: "Blog"
author_profile: false
---

<style>
  .blog-row { display: flex; gap: 1.2em; align-items: center; margin: 0 0 1.6em 0; }
  .blog-img { flex: 0 0 30%; background: #fff; border: 1px solid rgba(128,128,128,0.3); border-radius: 6px; aspect-ratio: 16 / 9; overflow: hidden; }
  .blog-img img { width: 100%; height: 100%; object-fit: contain; display: block; }
  .blog-text { flex: 1; line-height: 1.45; }
  .blog-title { font-weight: bold; font-size: 1.05em; }
  .blog-meta { font-size: 0.9em; opacity: 0.85; }
  @media (max-width: 600px) { .blog-row { flex-direction: column; align-items: stretch; } .blog-img { flex: none; } }
</style>

{% assign blog_posts = site.posts | where: "blog", true %}
{% for post in blog_posts %}
<div class="blog-row">
  {% if post.teaser %}<a class="blog-img" href="{{ post.url }}"><img src="{{ post.teaser }}" alt=""></a>{% endif %}
  <div class="blog-text">
    <a class="blog-title" href="{{ post.url }}">{{ post.title }}</a><br>
    <span class="blog-meta">{{ post.date | date: "%B %-d, %Y" }}</span><br>
    <span class="blog-meta">{{ post.excerpt | strip_html }}</span>
  </div>
</div>
{% endfor %}
