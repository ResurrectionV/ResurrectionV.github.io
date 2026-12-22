---
permalink: /
author_profile: true
redirect_from:
  - /about/
  - /about.html
  - /publications/
  - /cv/
  - /resume
  - /portfolio/
---

<style>
  .page__content h1[id] { scroll-margin-top: 5em; }
  .about-text a { color: #1f6fd0; text-decoration: none; }
  .about-text a:hover { text-decoration: underline; }
  html[data-theme="dark"] .about-text a { color: #6db3ff; }
  .pub { margin: 0 0 1.1em 0; line-height: 1.45; }
  .pub-title { font-weight: bold; }
  .pub-meta { font-size: 0.9em; opacity: 0.85; }
  .news-list, .exp-list { list-style: none; padding-left: 0; }
  .news-list li, .exp-list li { display: flex; margin-bottom: 0.5em; }
  .news-date, .exp-date { flex: 0 0 7.5em; font-size: 0.9em; opacity: 0.75; }
  .news-list li > span + span, .exp-list li > span + span { flex: 1; }
</style>

About
======
{: #about}

Hi, I am Chenjia Li, a Ph.D. student in [Computer Science and Software Engineering](https://eng.auburn.edu/csse/) at [Auburn University](https://www.auburn.edu/), working under the guidance of Prof. [Jiaqi Wang](https://jackqqwang.github.io/index.html#publications) on parameter generation and weight space learning. I hold a [Master's degree in Computer Science](https://www.cs.jhu.edu/academic-programs/graduate-studies/masters-computer-science/) from [Johns Hopkins University](https://www.jhu.edu/), where I worked with Prof. [Mathias Unberath](https://mathiasunberath.github.io/) and [Yiqing Shen](https://yiqingshen.com/) on multimodal visual reasoning over digital twin representations. Previously, I earned a Bachelor's degree from [Rutgers University–New Brunswick](https://newbrunswick.rutgers.edu/) with a triple major in Computer Science, Mathematics, and Statistics.
{: .about-text}

News
======
{: #news}

<ul class="news-list">
  <li><span class="news-date">Jul 2025</span><span>Our paper <a href="https://arxiv.org/abs/2503.21056">Online Reasoning Video Segmentation with Just-in-Time Digital Twins</a> was selected for an <strong>oral presentation at ICCV 2025</strong>.</span></li>
  <li><span class="news-date">Jul 2025</span><span><a href="https://arxiv.org/abs/2507.16718">Temporally-Constrained Video Reasoning Segmentation and Automated Benchmark Construction</a> was accepted to <strong>MedAGI 2025</strong> as an oral.</span></li>
  <li><span class="news-date">Jun 2025</span><span><a href="https://arxiv.org/abs/2503.21056">Online Reasoning Video Segmentation with Just-in-Time Digital Twins</a> was accepted to <strong>ICCV 2025</strong>.</span></li>
  <li><span class="news-date">Jun 2025</span><span><a href="https://arxiv.org/abs/2503.21054">Operating Room Workflow Analysis via Reasoning Segmentation over Digital Twins</a> was accepted to <strong>MICCAI 2025</strong>.</span></li>
  <li><span class="news-date">Sep 2024</span><span>Joined the <strong>ARCADE Lab</strong> at Johns Hopkins University, supervised by Prof. Mathias Unberath and mentored by Yiqing Shen.</span></li>
</ul>

Publications
======
{: #publications}

{% if site.author.googlescholar %}A full list is on my [Google Scholar profile]({{ site.author.googlescholar }}).{% endif %}

{% assign publications = site.publications | sort: "date" | reverse %}
{% for publication in publications %}
<div class="pub">
  <a class="pub-title" href="{{ publication.paperurl }}">{{ publication.title }}</a><br>
  <span class="pub-meta">{{ publication.authors }}</span><br>
  <span class="pub-meta"><em>{{ publication.venue_short }}</em> &middot; <a href="{{ publication.paperurl }}">Paper</a> &middot; <a href="{{ publication.bibtexurl }}">BibTeX</a></span>
</div>
{% endfor %}

Experience
======
{: #experience}

**Education**

<ul class="exp-list">
  <li><span class="exp-date">2026 &ndash; present</span><span>Ph.D. in Computer Science and Software Engineering, Auburn University (expected 2029)</span></li>
  <li><span class="exp-date">2025</span><span>M.S.E. in Computer Science, Johns Hopkins University</span></li>
  <li><span class="exp-date">2023</span><span>B.S. in Computer Science, Mathematics, and Statistics, Rutgers University&ndash;New Brunswick</span></li>
</ul>

**Research**

<ul class="exp-list">
  <li><span class="exp-date">2026 &ndash; present</span><span>PhD Student, Auburn University. Parameter generation and weight space learning. Advisor: Jiaqi Wang.</span></li>
  <li><span class="exp-date">2024 &ndash; 2025</span><span>Graduate Researcher, ARCADE Lab, Johns Hopkins University. Visual reasoning over digital twin representations: reasoning segmentation, video editing and retrieval. Advisor: Mathias Unberath; mentor: Yiqing Shen.</span></li>
  <li><span class="exp-date">2023</span><span>Research Assistant, Art and AI Laboratory, Rutgers University. Diffusion and generative models. Advisor: Ahmed Elgammal.</span></li>
  <li><span class="exp-date">2022</span><span>Research Assistant, Rutgers University. Textual analysis and natural language processing. Advisor: Michael LuValle.</span></li>
</ul>
