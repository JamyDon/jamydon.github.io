---
title: "Contact"
permalink: /contact/
author_profile: true
---

My official name is **Chenming Tang**, while you can also call me my English name **Jamy Don** if you feel it difficult to pronounce my official name smoothly.

<div class="contact-list">
  <div class="contact-list__item">
    <a href="#" class="pub-link pub-link--contact email-link" data-u="tangchernmyun" data-d="gmail.com"><i class="fa fa-envelope"></i>Gmail</a>
    <span class="contact-list__detail email-detail" data-u="tangchernmyun" data-d="gmail.com">&#116;&#97;&#110;&#103;&#99;&#104;&#101;&#114;&#110;&#109;&#121;&#117;&#110;&#64;&#103;&#109;&#97;&#105;&#108;&#46;&#99;&#111;&#109;</span>
  </div>
  <div class="contact-list__item">
    <a href="#" class="pub-link pub-link--contact email-link" data-u="tangchenming" data-d="stu.pku.edu.cn"><i class="fa fa-envelope"></i>PKU Email</a>
    <span class="contact-list__detail email-detail" data-u="tangchenming" data-d="stu.pku.edu.cn">&#116;&#97;&#110;&#103;&#99;&#104;&#101;&#110;&#109;&#105;&#110;&#103;&#64;&#115;&#116;&#117;&#46;&#112;&#107;&#117;&#46;&#101;&#100;&#117;&#46;&#99;&#110;</span>
  </div>
</div>

<script>
(function() {
  var links = document.querySelectorAll(".email-link");
  links.forEach(function(el) {
    var addr = el.getAttribute("data-u") + "@" + el.getAttribute("data-d");
    el.setAttribute("href", "mai" + "lto:" + addr);
  });
  var details = document.querySelectorAll(".email-detail");
  details.forEach(function(el) {
    var addr = el.getAttribute("data-u") + "@" + el.getAttribute("data-d");
    el.textContent = addr;
  });
})();
</script>
