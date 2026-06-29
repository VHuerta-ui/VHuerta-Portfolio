---
layout: default
title: Blog
permalink: /blog/
---

# Blog

Below are the latest posts.

{% for post in site.posts %}
- [{{ post.title }}]({{ post.url | relative_url }}) — {{ post.date | date: "%B %-d, %Y" }}
{% endfor %}
