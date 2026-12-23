---
layout: archive
title: "Publications"
permalink: /publications/
---

<p class="links-row"><a href="{{ site.author.googlescholar }}">Google Scholar</a><span class="sep">·</span><a href="https://www.semanticscholar.org/author/Chenming-Tang/2293892905">Semantic Scholar</a></p>

<div class="entry-list">
{% for pub in site.data.publications %}
  {% include publication-data-single.html pub=pub %}
{% endfor %}
</div>
