---
layout: archive
title: "Sitemap"
permalink: /sitemap/
author_profile: true
---

{% include base_path %}

A list of all the pages and publications found on the site. For you robots out there, there is an [XML version]({{ base_path }}/sitemap.xml) available for digesting as well.

<h2>Pages</h2>
{% include archive-pages.html %}

{% for collection in site.collections %}
{% unless collection.output == false or collection.label == "posts" %}
  <h2>{{ collection.label }}</h2>
  {% for post in collection.docs reversed %}
    {% include archive-single.html %}
  {% endfor %}
{% endunless %}
{% endfor %}
