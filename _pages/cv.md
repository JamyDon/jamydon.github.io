---
layout: archive
title: "Curriculum Vitae"
permalink: /cv/
redirect_from:
  - /resume
---

<p class="links-row"><a href="/files/CV.pdf">Download PDF</a><span class="sep">·</span><span class="links-row__note">Updated Dec 2026</span></p>

## Education

<div class="cv-list cv-list--compact">
  {% include cv-entry.html date="2024 - 2027" title="M.S. (Academic) in Computer Science" meta="Peking University" inline_meta=true %}
  {% include cv-entry.html date="2020 - 2024" title="B.S. in Computer Science" meta="Peking University" inline_meta=true %}
</div>

## Publications

<h3 class="cv-subsection-title">Refereed Publications</h3>
{% assign refereed_pubs = site.data.publications | where: "cv_group", "refereed" | sort: "date" | reverse %}
<div class="entry-list cv-publications-list">
{% for pub in refereed_pubs %}
  {% include cv-publication-single.html pub=pub %}
{% endfor %}
</div>

<h3 class="cv-subsection-title">Preprints</h3>
{% assign preprint_pubs = site.data.publications | where: "cv_group", "preprint" | sort: "date" | reverse %}
<div class="entry-list cv-publications-list">
{% for pub in preprint_pubs %}
  {% include cv-publication-single.html pub=pub %}
{% endfor %}
</div>

<p class="cv-footnote">* Equal Contribution.</p>

## Research Experience

<div class="cv-list">
  {% include cv-entry.html date="2026 - Now" title="Peking University" meta="Advisor: Prof. Yunfang Wu" detail="Agentic Knowledge Adaptation" %}
  {% include cv-entry.html date="2026 - 2026" title="University of Illinois Urbana-Champaign" meta="Advisor: Prof. Jiawei Han" detail="Agent Memory · Retrieval-augmented Generation" %}
  {% include cv-entry.html date="2025 - 2026" title="Tencent & Peking University" meta="Advisor: Dr. Weijie Liu & Prof. Yunfang Wu" detail="Agentic Reinforcement Learning · Reasoning-oriented Reinforcement Fine-tuning" %}
  {% include cv-entry.html date="2022 - 2025" title="Peking University" meta="Advisor: Prof. Yunfang Wu" detail="Knowledge Editing · Prompting and In-context Learning · Grammatical Error Correction" %}
</div>

## Honors and Awards

<div class="cv-list cv-list--compact">
  {% include cv-entry.html date="2026" title="Top Reviewer" meta="NeurIPS 2026" %}
  {% include cv-entry.html date="2026" title="Ubiquant Scholarship" meta="Ubiquant" %}
  {% include cv-entry.html date="2026" title="Merit Student" meta="Peking University" %}
  {% include cv-entry.html date="2024" title="Outstanding Graduate" meta="Peking University" %}
  {% include cv-entry.html date="2023" title="Exceptional Award for Academic Innovation (top 1%)" meta="Peking University" %}
  {% include cv-entry.html date="2023" title="Merit Student" meta="Peking University" %}
  {% include cv-entry.html date="2023" title="First prize" meta="The 12th CCF International Conference on Natural Language Processing and Chinese Computing (NLPCC 2023) Shared Task 1: Chinese Grammatical Error Correction" %}
  {% include cv-entry.html date="2022" title="Second place" meta="The 21st China National Conference on Computational Linguistics (CCL 2022) Shared Task Track 4: Multi-reference Multi-source Chinese Learner Text Correction" %}
</div>

## Teaching

<div class="cv-list">
  {% include cv-entry.html date="Spring 2025" title="Teaching Assistant, Introduction to Computing (C)" meta="Peking University" detail="Instructor: Prof. Zhifang Sui & Prof. Yunfang Wu" %}
</div>

## Standardized Tests

<div class="score-list">
  <p class="score-line"><span class="score-line__label">TOEFL iBT</span><span class="score-line__value">111</span><span class="score-line__detail">R 30 · L 28 · S 23 · W 30</span></p>
  <p class="score-line"><span class="score-line__label">GRE</span><span class="score-line__value">336</span><span class="score-line__detail">V 166 · Q 170 · AWA 3.5</span></p>
</div>
