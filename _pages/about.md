---
permalink: /
title: "About Me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

Hi, I'm Chenming Tang – a Master's student in [Computer Science](https://cs.pku.edu.cn/English/Home.htm) at [Peking University](https://english.pku.edu.cn/), advised by Prof. [Yunfang Wu](https://cs.pku.edu.cn/info/1083/1705.htm). Before that, I got my Bachelor's degree at [School of EECS](http://eecs.pku.edu.cn/en/), [Peking University](https://english.pku.edu.cn/). My research spans various facets of NLP and generally aims to make NLP models better assistants for human through cost-friendly approaches.

<p class="research-chips" aria-label="Research interests"><span class="research-chip">Knowledge-centric NLP</span><span class="research-chip">Linguistics for LMs</span><span class="research-chip">Personalization</span><span class="research-chip">NLP Applications</span></p>

## Education

<div class="cv-list cv-list--compact">
  {% include cv-entry.html date="2024 - 2027" title="M.S. (Academic) in Computer Science" meta="Peking University" inline_meta=true inline_meta_prominent=true %}
  {% include cv-entry.html date="2020 - 2024" title="B.S. in Computer Science" meta="Peking University" inline_meta=true inline_meta_prominent=true %}
</div>

## Selected Publications

<p class="section-actions"><a href="https://scholar.google.com/citations?user=qQ6PBaMAAAAJ" class="pub-link pub-link--scholar"><i class="fa fa-graduation-cap"></i>Google Scholar</a> <a href="https://jamydon.github.io/publications/" class="pub-link pub-link--scholar"><i class="fa fa-list"></i>Full List</a></p>

{% assign selected_pubs = site.data.publications | where: "home_selected", true | sort: "date" | reverse %}
<div class="musings-list home-publications">
{% for pub in selected_pubs %}
  {% include publication-data-single.html pub=pub %}
{% endfor %}
</div>

## Internship

<div class="cv-list cv-list--compact">
  {% include cv-entry.html date="Jul 2025 - May 2026" title="Research Intern" meta="Tencent HY" inline_meta=true inline_meta_prominent=true %}
</div>

## Selected Honors and Awards

<div class="cv-list cv-list--compact">
  {% include cv-entry.html date="2026" title="Top Reviewer" meta="NeurIPS 2026" inline_meta=true inline_meta_plain=true %}
  {% include cv-entry.html date="2026" title="Ubiquant Scholarship" meta="Ubiquant" inline_meta=true inline_meta_plain=true %}
  {% include cv-entry.html date="2024" title="Outstanding Graduate" meta="Peking University" inline_meta=true inline_meta_plain=true %}
  {% include cv-entry.html date="2023" title="Exceptional Award for Academic Innovation (top 1%)" meta="Peking University" inline_meta=true inline_meta_plain=true %}
</div>

## /etc

<div class="profile-note profile-note--quiet">
  <p>I aim to pursue a career in <strong>academia</strong> rather than industry. I prioritize intellectual freedom over short-term commercial outcomes. I also place a high value on <strong>work-life balance</strong>, as I believe sustainable pace and well-being are essential for durable, creative, and thoughtful research.</p>
  <p>When I am not doing research, I enjoy investment, practice the art of <a href="https://en.wikipedia.org/wiki/Chinese_calligraphy">Chinese calligraphy</a>, and listen to music by <a href="https://en.wikipedia.org/wiki/Antonio_Vivaldi">Vivaldi</a>, <a href="https://en.wikipedia.org/wiki/Johann_Sebastian_Bach">Bach</a>, <a href="https://en.wikipedia.org/wiki/Johannes_Brahms">Brahms</a>, <a href="https://en.wikipedia.org/wiki/Sergei_Rachmaninoff">Rachmaninoff</a>, <em>et al.</em> One of my favorite music works these months is <a href="https://en.wikipedia.org/wiki/Symphony_No._4_(Brahms)">Symphony No. 4 by Brahms</a>.</p>
</div>
