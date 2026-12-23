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
  .about-text a, a.blue { color: #1f6fd0; text-decoration: none; }
  .about-text a:hover, a.blue:hover { text-decoration: underline; }
  .pub-group { font-size: 1.05em; margin: 1.2em 0 0.7em 0; border-bottom: none; }
  .pub { margin: 0 0 1.1em 0; line-height: 1.45; }
  .pub-title { font-weight: bold; }
  .pub-meta { font-size: 0.9em; opacity: 0.85; }
  .news-list, .exp-list { list-style: none; padding-left: 0; }
  .news-list li, .exp-list li { display: flex; margin-bottom: 0.5em; }
  .news-date, .exp-date { flex: 0 0 7.5em; font-size: 0.9em; opacity: 0.75; }
  .news-list li > span + span, .exp-list li > span + span { flex: 1; }
  .news-list { max-height: 300px; overflow-y: scroll; padding-right: 0.5em; }
  .sel-row { display: flex; gap: 1.2em; align-items: center; margin: 0 0 1.4em 0; }
  .sel-img { flex: 0 0 30%; position: relative; background: #fff; border: 1px solid rgba(128,128,128,0.3); border-radius: 6px; aspect-ratio: 16 / 9; overflow: hidden; }
  .sel-img img { width: 100%; height: 100%; object-fit: contain; display: block; }
  .sel-badge { position: absolute; top: 0; left: 0; background: #1f6fd0; color: #fff; font-size: 0.68em; font-weight: bold; padding: 0.15em 0.55em; border-radius: 5px 0 5px 0; }
  .sel-text { flex: 1; line-height: 1.45; }
  .ov-flow { display: flex; align-items: stretch; gap: 0.5em; margin: 0.6em 0 0.4em 0; }
  .ov-card { flex: 1 1 0; display: flex; flex-direction: column; border: 1px solid rgba(128,128,128,0.35); border-radius: 8px; padding: 0.6em 0.7em 0.7em 0.7em; text-decoration: none !important; color: inherit; background: #fff; transition: border-color .15s, box-shadow .15s; }
  .ov-card:hover { border-color: #1f6fd0; box-shadow: 0 2px 10px rgba(31,111,208,0.18); }
  .ov-step { font-size: 0.72em; font-weight: bold; letter-spacing: 0.05em; text-transform: uppercase; color: #1f6fd0; }
  .ov-img { display: block; aspect-ratio: 16 / 9; margin: 0.4em 0; overflow: hidden; }
  .ov-img img { width: 100%; height: 100%; object-fit: contain; display: block; }
  .ov-name { font-weight: bold; font-size: 0.95em; line-height: 1.25; color: #222; }
  .ov-q { font-size: 0.82em; line-height: 1.3; color: #555; margin-top: 0.2em; }
  .ov-arrow { align-self: center; font-size: 1.6em; color: #1f6fd0; flex: 0 0 auto; }
  .ov-more { margin: 0.5em 0 1.2em 0; }
  @media (max-width: 700px) { .ov-flow { flex-direction: column; } .ov-arrow { transform: rotate(90deg); } }
  .sel-btn { display: inline-block; font-size: 0.8em; padding: 0.1em 0.7em; margin: 0.35em 0.4em 0 0; border: 1px solid #1f6fd0; border-radius: 4px; color: #1f6fd0; text-decoration: none; }
  .sel-btn:hover { background: #1f6fd0; color: #fff; text-decoration: none; }
  @media (max-width: 600px) { .sel-row { flex-direction: column; align-items: stretch; } .sel-img { flex: none; } }
</style>

About
======
{: #about}

Hi, I am Chenjia Li, a Ph.D. student in [Computer Science and Software Engineering](https://eng.auburn.edu/csse/) at [Auburn University](https://www.auburn.edu/), working under the guidance of Prof. [Jiaqi Wang](https://jackqqwang.github.io/) on parameter generation and weight space learning. I hold a [Master's degree in Computer Science](https://www.cs.jhu.edu/academic-programs/graduate-studies/masters-computer-science/) from [Johns Hopkins University](https://www.jhu.edu/), where I worked with Prof. [Mathias Unberath](https://mathiasunberath.github.io/) and [Yiqing Shen](https://yiqingshen.com/) on multimodal visual reasoning over digital twin representations. Previously, I earned a Bachelor's degree from [Rutgers University–New Brunswick](https://newbrunswick.rutgers.edu/) with a triple major in Computer Science, Mathematics, and Statistics.
{: .about-text}

News
======
{: #news}

<ul class="news-list">
  <li><span class="news-date">Dec 2026</span><span>Two papers were accepted to <strong>ICLR 2027</strong>. 🎆</span></li>
  <li><span class="news-date">Oct 2026</span><span><a href="https://arxiv.org/abs/2511.17481">Counterfactual World Models via Digital Twin-conditioned Video Diffusion</a> was accepted to the <strong>WACV 2027 Workshop (LVR)</strong>.</span></li>
  <li><span class="news-date">Aug 2026</span><span>Our video reasoning dataset paper (RVTBench) was published in <strong>Scientific Data</strong>.</span></li>
  <li><span class="news-date">Jun 2026</span><span><a href="https://doi.org/10.1007/s11263-026-02903-2">Reasoning Segmentation for Images and Videos: A Survey</a> was published in <strong>IJCV</strong>.</span></li>
  <li><span class="news-date">Jun 2026</span><span><a href="https://arxiv.org/abs/2511.14100">Text-Driven Reasoning Video Editing via Reinforcement Learning on Digital Twin Representations</a> appeared in <strong>CVPR 2026 Findings</strong>.</span></li>
  <li><span class="news-date">Jan 2026</span><span>Started my Ph.D. at Auburn University, joining the Rider Lab advised by Prof. <a class="blue" href="https://jackqqwang.github.io/">Jiaqi Wang</a>.</span></li>
  <li><span class="news-date">Jul 2025</span><span>Our paper <a href="https://arxiv.org/abs/2503.21056">Online Reasoning Video Segmentation with Just-in-Time Digital Twins</a> was selected for an <strong>oral presentation at ICCV 2025</strong>.</span></li>
  <li><span class="news-date">Jul 2025</span><span><a href="https://arxiv.org/abs/2507.16718">Temporally-Constrained Video Reasoning Segmentation and Automated Benchmark Construction</a> was accepted to <strong>MedAGI 2025</strong> as an oral.</span></li>
  <li><span class="news-date">Jun 2025</span><span><a href="https://arxiv.org/abs/2503.21056">Online Reasoning Video Segmentation with Just-in-Time Digital Twins</a> was accepted to <strong>ICCV 2025</strong>.</span></li>
  <li><span class="news-date">Jun 2025</span><span><a href="https://arxiv.org/abs/2503.21054">Operating Room Workflow Analysis via Reasoning Segmentation over Digital Twins</a> was accepted to <strong>MICCAI 2025</strong>.</span></li>
  <li><span class="news-date">Sep 2024</span><span>Joined the <a class="blue" href="https://arcade.cs.jhu.edu/">ARCADE Lab</a> at Johns Hopkins University, supervised by Prof. <a class="blue" href="https://mathiasunberath.github.io/">Mathias Unberath</a> and mentored by <a class="blue" href="https://yiqingshen.com/">Yiqing Shen</a>.</span></li>
</ul>

Research Overview
======
{: #overview}

<div class="ov-flow">
  <a class="ov-card" href="/blog/paragen-bench/">
    <span class="ov-step">1 &middot; Benchmark</span>
    <span class="ov-img"><img src="/images/selected/paragen-bench-overview.png" alt="ParaGen-Bench"></span>
    <span class="ov-name">ParaGen-Bench</span>
    <span class="ov-q">Are existing methods comparable?</span>
  </a>
  <span class="ov-arrow">&rarr;</span>
  <a class="ov-card" href="/blog/stage/">
    <span class="ov-step">2 &middot; Scaling</span>
    <span class="ov-img"><img src="/images/selected/stage-pipeline.png" alt="STAGE"></span>
    <span class="ov-name">STAGE</span>
    <span class="ov-q">How to scale LoRA generation?</span>
  </a>
  <span class="ov-arrow">&rarr;</span>
  <a class="ov-card" href="/blog/lora-generation/">
    <span class="ov-step">3 &middot; Analysis</span>
    <span class="ov-img"><img src="/images/selected/lora-generation-density.png" alt="LoRA Parameter Generation"></span>
    <span class="ov-name">What Works and What Comes Next</span>
    <span class="ov-q">What can current methods achieve?</span>
  </a>
</div>
<div class="ov-more"><a class="sel-btn" href="/blog/parameter-generation/">Neural Network Parameter Generation: read the full story &rarr;</a></div>

Selected Work
======
{: #selected}

<div class="sel-row">
  <a class="sel-img" href="/blog/paragen-bench/"><span class="sel-badge">ICLR 2027</span><img src="/images/selected/paragen-bench-overview.png" alt="ParaGen-Bench overview"></a>
  <div class="sel-text">
    <a class="pub-title" href="https://arxiv.org/abs/2612.31592">ParaGen-Bench: A Benchmark for Neural Network Parameter Generation</a><br>
    <span class="pub-meta"><strong>Chenjia Li</strong>, Ruiquan Huang, Yusen Zhang, Xi Li, Jiaqi Wang</span><br>
    <span class="pub-meta"><em>ICLR 2027</em></span><br>
    <a class="sel-btn" href="https://arxiv.org/abs/2612.31592">Paper</a><a class="sel-btn" href="https://github.com/ResurrectionV/ParaGen-Bench">Code</a><a class="sel-btn" href="https://huggingface.co/datasets/AnonymousAuthorEE33/ParaGen-Bench">Data</a><a class="sel-btn" href="/blog/paragen-bench/">Blog</a>
  </div>
</div>

<div class="sel-row">
  <a class="sel-img" href="/blog/stage/"><span class="sel-badge">ICLR 2027</span><img src="/images/selected/stage-pipeline.png" alt="STAGE four-step pipeline"></a>
  <div class="sel-text">
    <a class="pub-title" href="https://arxiv.org/abs/2612.32024">STAGE: Scaling Task-Specific LoRA Generation from Few-Shot Examples</a><br>
    <span class="pub-meta">Md Sajid Ahmed*, <strong>Chenjia Li</strong>*, Jiaqi Wang, Ruiquan Huang</span><br>
    <span class="pub-meta"><em>ICLR 2027</em> &middot; * Equal contribution</span><br>
    <a class="sel-btn" href="https://arxiv.org/abs/2612.32024">Paper</a><a class="sel-btn" href="/blog/stage/">Blog</a>
  </div>
</div>

<div class="sel-row">
  <a class="sel-img" href="/blog/lora-generation/"><span class="sel-badge">Under review</span><img src="/images/selected/lora-generation-density.png" alt="Effect of training-task density on generalization"></a>
  <div class="sel-text">
    <a class="pub-title" href="https://arxiv.org/abs/2612.32552">LoRA Parameter Generation: What Works and What Comes Next</a><br>
    <span class="pub-meta"><strong>Chenjia Li</strong>, Zhou Yu, Yusen Zhang, Jiaqi Wang</span><br>
    <span class="pub-meta"><em>Under review</em></span><br>
    <a class="sel-btn" href="https://arxiv.org/abs/2612.32552">Paper</a><a class="sel-btn" href="https://github.com/ResurrectionV/LoRAGenAnalysis">Code</a><a class="sel-btn" href="/blog/lora-generation/">Blog</a>
  </div>
</div>

Publications
======
{: #publications}

{% assign publications = site.publications | sort: "date" | reverse %}
{% assign groups = "preprints|Preprints,conferences|Conference Papers,journals|Journal Articles" | split: "," %}
{% for group in groups %}
{% assign parts = group | split: "|" %}
{% assign members = publications | where: "category", parts[0] %}
{% if members.size > 0 %}
<h2 class="pub-group">{{ parts[1] }}</h2>
{% for publication in members %}
<div class="pub">
  {% if publication.paperurl %}<a class="pub-title" href="{{ publication.paperurl }}">{{ publication.title }}</a>{% else %}<span class="pub-title">{{ publication.title }}</span>{% endif %}<br>
  <span class="pub-meta">{{ publication.authors }}</span><br>
  <span class="pub-meta"><em>{{ publication.venue_short }}</em>{% if publication.paperurl %} &middot; <a href="{{ publication.paperurl }}">Paper</a>{% endif %}{% if publication.arxivurl and publication.arxivurl != publication.paperurl %} &middot; <a href="{{ publication.arxivurl }}">arXiv</a>{% endif %}{% if publication.codeurl %} &middot; <a href="{{ publication.codeurl }}">Code</a>{% endif %}{% if publication.dataurl %} &middot; <a href="{{ publication.dataurl }}">Data</a>{% endif %}{% if publication.bibtexurl %} &middot; <a href="{{ publication.bibtexurl }}">BibTeX</a>{% endif %}{% if publication.note %}<br>{{ publication.note }}{% endif %}</span>
</div>
{% endfor %}
{% endif %}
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

Service
======
{: #service}

**Journal Reviewer**

Pattern Recognition &middot; TPAMI

**Conference Reviewer**

KDD 2026 &middot; AAAI 2026
