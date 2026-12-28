---
layout: archive
title: "Sitemap"
permalink: /sitemap/
---

{% include base_path %}

## Pages

- [Home]({{ base_path }}/)
{% for link in site.data.navigation.main %}- [{{ link.title }}]({{ link.url | relative_url }})
{% endfor %}

## News

{% assign sorted_news = site.news | sort: "date" | reverse %}{% for item in sorted_news %}- [{{ item.title }}]({{ base_path }}{{ item.url }})
{% endfor %}
