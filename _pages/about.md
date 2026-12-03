---
permalink: /
title: "About Me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

I am a 4th year computer science PhD student at the Courant Institute of Mathematical Sciences, New York University, advised by [Joseph Tassarotti](https://cs.nyu.edu/~jt4767/). I am broadly interested in formal methods. Lately, I have been working at the intersection of programming languages and formal verification in the security and systems domains.

I am also currently working with [KC Sivaramakrishnan](https://kcsrk.info/) on formally verifying the FIDES fine-grained compartmentalisation scheme. As a part of this project, I have been working on capability machines and multi-language security.

I also collaborate with [Shibashis Guha](https://www.tifr.res.in/shibashis.guha/) and [Piyush Srivastava](https://www.tifr.res.in/~piyush.srivastava/) to develop statistical-model-checking techniques to estimate certain LTL objectives for discrete- and continuous-time markov decision processes.

I have also worked with [Thomas Wies](https://cs.nyu.edu/~wies/) and [Eric Koskinen](https://www.erickoskinen.com/#/) on developing an abstract-interpretation analysis for verifying certain temporal properties of recursive, higher-order programs.

<br><br>

{% assign has_preprints = false %}
{% for post in site.publications %}
  {% if post.category == "preprints" %}
    {% assign has_preprints = true %}
    {% break %}
  {% endif %}
{% endfor %}
{% if has_preprints %}
<h1>Preprints</h1>
{% endif %}
{% for post in site.publications reversed %}
  {% if post.category != "preprints" %}
    {% continue %}
  {% endif %}
  {% include archive-single-simple.html %}
{% endfor %}

<h1>Publications</h1>
{% for post in site.publications reversed %}
  {% if post.category != "conferences" %}
    {% continue %}
  {% endif %}
  {% include archive-single-simple.html %}
{% endfor %}