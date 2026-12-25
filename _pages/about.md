---
permalink: /
title: "Chenming Tang"
description: "Master's student in Computer Science at Peking University, working on Computational Linguistics and Natural Language Processing."
hide_title: true
redirect_from:
  - /about/
  - /about.html
---

<div class="hero">
  <div class="hero__top">
    <div class="hero__media">
      <img class="hero__photo" src="{{ '/images/CNTower.jpg' | relative_url }}" alt="Chenming Tang">
    </div>
    <div class="hero__intro">
      <h1 class="hero__name">Chenming Tang</h1>
      <p>Master's student @ Peking University</p>
      <p>Computational Linguistics (CL) &amp; Natural Language Processing (NLP)</p>
      <p class="hero__interests">Knowledge-centric NLP · Linguistics for LMs · Personalization · NLP Applications</p>
      <div class="links-row">
        <a href="{{ site.author.googlescholar }}">Google Scholar</a><span class="sep">·</span><a href="https://github.com/{{ site.author.github }}">GitHub</a><span class="sep">·</span><a href="https://twitter.com/{{ site.author.twitter }}">X</a><span class="sep">·</span><a href="{{ '/contact/' | relative_url }}">Contact</a>
      </div>
    </div>
  </div>
</div>

## Bio

I am a Master's student in [Computer Science](https://cs.pku.edu.cn/English/Home.htm) at [Peking University](https://english.pku.edu.cn/), advised by Prof. [Yunfang Wu](https://cs.pku.edu.cn/info/1083/1705.htm). Before that, I got my Bachelor's degree at [School of EECS](http://eecs.pku.edu.cn/en/), [Peking University](https://english.pku.edu.cn/). My research spans various facets of NLP and generally aims to make NLP models better assistants for human through cost-friendly approaches.

## Education

<div class="cv-list cv-list--compact">
  {% for item in site.data.cv.education %}
    {% include cv-entry.html date=item.date title=item.title meta=item.meta inline_meta=true %}
  {% endfor %}
</div>

## Selected Publications

<p class="links-row"><a href="{{ site.author.googlescholar }}">Google Scholar</a><span class="sep">·</span><a href="{{ '/publications/' | relative_url }}">Full list</a></p>

{% assign selected_pubs = site.data.publications | where: "home_selected", true | sort: "date" | reverse %}
<div class="entry-list home-publications">
{% for pub in selected_pubs %}
  {% include publication-data-single.html pub=pub compact=true %}
{% endfor %}
</div>

## Selected Honors and Awards

<div class="cv-list cv-list--compact">
  {% assign home_honors = site.data.cv.honors | where: "home_selected", true %}
  {% for item in home_honors %}
    {% include cv-entry.html date=item.date title=item.title meta=item.meta inline_meta=true %}
  {% endfor %}
</div>

## /etc

<div class="etc-note">
  <p>I aim to pursue a career in <strong>academia</strong> rather than industry. I prioritize intellectual freedom over short-term commercial outcomes. I also place a high value on <strong>work-life balance</strong>, as I believe sustainable pace and well-being are essential for durable, creative, and thoughtful research.</p>
  <p>When I am not doing research, I enjoy investment, practice the art of <a href="https://en.wikipedia.org/wiki/Chinese_calligraphy">Chinese calligraphy</a>, and listen to music by <a href="https://en.wikipedia.org/wiki/Antonio_Vivaldi">Vivaldi</a>, <a href="https://en.wikipedia.org/wiki/Johann_Sebastian_Bach">Bach</a>, <a href="https://en.wikipedia.org/wiki/Johannes_Brahms">Brahms</a>, <a href="https://en.wikipedia.org/wiki/Sergei_Rachmaninoff">Rachmaninoff</a>, <em>et al.</em> One of my favorite music works these months is <a href="https://en.wikipedia.org/wiki/Symphony_No._4_(Brahms)">Symphony No. 4 by Brahms</a>.</p>
</div>
