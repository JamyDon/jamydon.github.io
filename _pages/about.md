---
permalink: /
title: "Chenming Tang"
hide_title: true
redirect_from: 
  - /about/
  - /about.html
---

<div class="hero">
  <img class="hero__avatar" src="/images/CNTower.jpg" alt="Chenming Tang">
  <div class="hero__body">
    <h1 class="hero__name">Chenming Tang</h1>
    <p class="hero__bio">I am a Master's student in <a href="https://cs.pku.edu.cn/English/Home.htm">Computer Science</a> at <a href="https://english.pku.edu.cn/">Peking University</a>, advised by Prof. <a href="https://cs.pku.edu.cn/info/1083/1705.htm">Yunfang Wu</a>. Before that, I got my Bachelor's degree at <a href="http://eecs.pku.edu.cn/en/">School of EECS</a>, <a href="https://english.pku.edu.cn/">Peking University</a>. My research spans various facets of NLP and generally aims to make NLP models better assistants for human through cost-friendly approaches.</p>
    <p class="hero__interests"><span class="hero__label">Research interests</span> Knowledge-centric NLP · Linguistics for LMs · Personalization · NLP Applications</p>
    <p class="links-row">
      <a href="https://scholar.google.com/citations?user=qQ6PBaMAAAAJ">Google Scholar</a><span class="sep">·</span><a href="https://github.com/JamyDon">GitHub</a><span class="sep">·</span><a href="https://twitter.com/chenming_tang">X</a><span class="sep">·</span><a href="/contact/">Contact</a>
    </p>
  </div>
</div>

## Education

<div class="cv-list">
  {% include cv-entry.html date="2024 - 2027" title="M.S. (Academic) in Computer Science" meta="Peking University" inline_meta=true %}
  {% include cv-entry.html date="2020 - 2024" title="B.S. in Computer Science" meta="Peking University" inline_meta=true %}
</div>

## Selected Publications

<p class="links-row"><a href="https://scholar.google.com/citations?user=qQ6PBaMAAAAJ">Google Scholar</a><span class="sep">·</span><a href="/publications/">Full list</a></p>

{% assign selected_pubs = site.data.publications | where: "home_selected", true | sort: "date" | reverse %}
<div class="entry-list home-publications">
{% for pub in selected_pubs %}
  {% include publication-data-single.html pub=pub compact=true %}
{% endfor %}
</div>

## Internship

<div class="cv-list">
  {% include cv-entry.html date="Jul 2025 - May 2026" title="Research Intern" meta="Tencent HY" inline_meta=true %}
</div>

## Selected Honors and Awards

<div class="cv-list">
  {% include cv-entry.html date="2026" title="Top Reviewer" meta="NeurIPS 2026" inline_meta=true %}
  {% include cv-entry.html date="2026" title="Ubiquant Scholarship" meta="Ubiquant" inline_meta=true %}
  {% include cv-entry.html date="2024" title="Outstanding Graduate" meta="Peking University" inline_meta=true %}
  {% include cv-entry.html date="2023" title="Exceptional Award for Academic Innovation (top 1%)" meta="Peking University" inline_meta=true %}
</div>

## /etc

<div class="etc-note">
  <p>I aim to pursue a career in <strong>academia</strong> rather than industry. I prioritize intellectual freedom over short-term commercial outcomes. I also place a high value on <strong>work-life balance</strong>, as I believe sustainable pace and well-being are essential for durable, creative, and thoughtful research.</p>
  <p>When I am not doing research, I enjoy investment, practice the art of <a href="https://en.wikipedia.org/wiki/Chinese_calligraphy">Chinese calligraphy</a>, and listen to music by <a href="https://en.wikipedia.org/wiki/Antonio_Vivaldi">Vivaldi</a>, <a href="https://en.wikipedia.org/wiki/Johann_Sebastian_Bach">Bach</a>, <a href="https://en.wikipedia.org/wiki/Johannes_Brahms">Brahms</a>, <a href="https://en.wikipedia.org/wiki/Sergei_Rachmaninoff">Rachmaninoff</a>, <em>et al.</em> One of my favorite music works these months is <a href="https://en.wikipedia.org/wiki/Symphony_No._4_(Brahms)">Symphony No. 4 by Brahms</a>.</p>
</div>
