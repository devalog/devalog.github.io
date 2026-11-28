---
layout: page
title: "Blog"
permalink: /blog/
redirect_from:
  - /books/
  - /tech/
---

<div class="post-list">
  <!-- Pinned posts first -->
  {% assign pinned_posts = site.posts | where: "pinned", true %}
  {% for post in pinned_posts %}
    <a class="pinned-arrow" href="{{ post.url }}">{{ post.title | markdownify | remove: '<p>' | remove: '</p>' | strip }} ➡️</a>
  {% endfor %}

  <!-- All other posts -->
{% for post in site.posts %}
  {% if post.pinned != true %}
    <article>
      <small>
        Published: {{ post.date | date_to_string }}
        {% if post.updated %}
        <br><span class="updated-date">Updated: {{ post.updated | date_to_string }}</span>
        {% endif %}
      </small>
      <div class="post-title-row">
        <h2><a href="{{ post.url }}">{{ post.title | markdownify | remove: '<p>' | remove: '</p>' }}</a></h2>
        {% if post.tags.size > 0 %}
        <span class="post-tags">
          {% for tag in post.tags %}<a class="tag-chip" href="{{ site.baseurl }}/archive/#{{ tag | slugize }}">{{ tag }}</a>{% endfor %}
        </span>
        {% endif %}
      </div>
      <p>{{ post.excerpt }}</p>
    </article>
  {% endif %}
{% endfor %}
</div>
