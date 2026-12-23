---
title: "Contact"
permalink: /contact/
---

My official name is **Chenming Tang**, while you can also call me my English name **Jamy Don** if you feel it difficult to pronounce my official name smoothly.

<div class="contact-list">
  <p class="contact-list__item">
    <span class="contact-list__label">Gmail</span>
    <a href="#" class="email-link" data-u="tangchernmyun" data-d="gmail.com">&#116;&#97;&#110;&#103;&#99;&#104;&#101;&#114;&#110;&#109;&#121;&#117;&#110;&#64;&#103;&#109;&#97;&#105;&#108;&#46;&#99;&#111;&#109;</a>
  </p>
  <p class="contact-list__item">
    <span class="contact-list__label">PKU Email</span>
    <a href="#" class="email-link" data-u="tangchenming" data-d="stu.pku.edu.cn">&#116;&#97;&#110;&#103;&#99;&#104;&#101;&#110;&#109;&#105;&#110;&#103;&#64;&#115;&#116;&#117;&#46;&#112;&#107;&#117;&#46;&#101;&#100;&#117;&#46;&#99;&#110;</a>
  </p>
</div>

<script>
(function() {
  /* Assemble addresses at runtime to keep them out of static HTML. */
  document.querySelectorAll(".email-link").forEach(function(el) {
    var addr = el.getAttribute("data-u") + "@" + el.getAttribute("data-d");
    el.setAttribute("href", "mai" + "lto:" + addr);
    el.textContent = addr;
  });
})();
</script>
