---
title: "ParaGen-Bench: A Benchmark for Neural Network Parameter Generation"
date: 2026-12-22 11:00:00 -0600
permalink: /blog/paragen-bench/
blog: true
excerpt: "44,000 trained checkpoints, 41 architectures, 29 datasets and seven task domains for comparing parameter generation methods under one protocol."
teaser: /images/selected/paragen-bench-overview.png
layout: project
sitemap: true
proj_name: "ParaGen-Bench"
subtitle: "A Benchmark for Neural Network Parameter Generation"
nav_title: "ParaGen-Bench"
authors:
  - name: "Chenjia Li"
    aff: 1
    url: "https://resurrectionv.github.io/"
  - name: "Ruiquan Huang"
    aff: 2
    url: "https://ruiquan5514.github.io/"
  - name: "Yusen Zhang"
    aff: 3
    url: "https://yuszh.com/"
  - name: "Xi Li"
    aff: 4
    url: "https://lixi1994.github.io/"
  - name: "Jiaqi Wang"
    aff: 1
    mark: "✉"
    url: "https://jackqqwang.github.io/"
affiliations:
  - "Auburn University"
  - "University of Kentucky"
  - "Columbia University"
  - "University of Alabama at Birmingham"
aff_colors: ["", "#6fbf73", "#ed4b82", "#ffac33", "#4a90d9"]
author_note: "✉ Corresponding author"
venue_highlight: true
venue: "ICLR 2027"
links:
  - label: "arXiv"
    url: "https://arxiv.org/abs/2612.31592"
    icon: "ai ai-arxiv"
  - label: "Code"
    url: "https://github.com/ResurrectionV/ParaGen-Bench"
    icon: "fab fa-github"
  - label: "Dataset"
    url: "https://huggingface.co/datasets/AnonymousAuthorEE33/ParaGen-Bench"
    emoji: "🤗"
carousel:
  - img: "/images/blog/paragen-bench/overview.png"
    caption: "Overview of our proposed benchmark ParaGen-Bench."
  - img: "/images/blog/paragen-bench/pipeline.png"
    caption: "Overview of the construction pipeline and examples."
  - img: "/images/blog/paragen-bench/statistics.png"
    caption: "Statistics of checkpoints and prompts across seven task domains."
    width: "72%"
---

## Introduction

Neural network parameter generation is a paradigm of producing the trained weights of a target network through a learned generator. It has emerged as a new direction for acquiring model parameters beyond hand-designed algorithms and backpropagation. However, the field still lacks a benchmark that enables comprehensive and standardized comparison across existing methods and provides a systematic understanding of the current state of development.

To close this gap, we introduce ParaGen-Bench, the first benchmark for neural network parameter generation, covering **image classification, text classification, image segmentation, reasoning, coding, multimodal understanding, and reinforcement learning**. It comprises **44,000 trained checkpoints** across **41 architectures** and **29 datasets**, each paired with **50 paraphrased prompts** and structured metadata capturing training trajectories and hyperparameters.

We conduct a comprehensive evaluation of eleven representative methods spanning three paradigms: **diffusion-based**, **hypernetwork-based**, and **large language model (LLM)-conditioned** approaches. Results show that larger and more structurally complex target models exhibit greater performance gaps, parameter errors cause particularly severe downstream degradation in image segmentation and reinforcement learning, and gaps remain between generated and trained LoRA adapters across reasoning, coding, and multimodal tasks. Finally, we propose simple yet effective **LLM-instructed parameter generation (LPG)**, a two-stage baseline that combines structure-aware weight tokenization with prompt-conditioned latent generation.

## Leaderboard

Image and text classification: Top-1 accuracy (%). Image segmentation: mean IoU (%). LoRA adaptation: Pass@1 or accuracy (%). Reinforcement learning: mean episodic return. Each value is the average over the settings of the domain. Bold marks the best result among generation methods. &ndash;: the method does not apply to the domain.

{% assign lb = site.data.paragen_leaderboard %}
<div class="lb-wrap">
<table class="lb-table" id="paragen-lb">
  <thead>
    <tr><th data-type="text">Method</th><th data-type="text">Type</th><th data-type="text">Condition</th>{% for c in lb.columns %}<th data-type="num">{{ c }}</th>{% endfor %}</tr>
    <tr class="lb-ref"><td>{{ lb.reference.name }}</td><td>&ndash;</td><td>&ndash;</td>{% for v in lb.reference.scores %}<td>{{ v }}</td>{% endfor %}</tr>
  </thead>
  <tbody>
    {% for m in lb.methods %}<tr><td class="lb-name">{{ m.name }}</td><td><span class="lb-type lb-{{ m.type | slugify }}">{{ m.type }}</span></td><td>{{ m.cond }}</td>{% for v in m.scores %}{% if v == nil %}<td data-v="">&ndash;</td>{% else %}<td data-v="{{ v }}">{{ v }}</td>{% endif %}{% endfor %}</tr>
    {% endfor %}
  </tbody>
</table>
</div>
<script>
(function () {
  var t = document.getElementById('paragen-lb'), body = t.tBodies[0], heads = t.tHead.rows[0].cells;
  for (var c = 3; c < heads.length; c++) { var best = -Infinity, cell = null; Array.prototype.forEach.call(body.rows, function (r) { var v = r.cells[c].getAttribute('data-v'); if (v !== '' && +v > best) { best = +v; cell = r.cells[c]; } }); if (cell) cell.classList.add('lb-best'); }
  Array.prototype.forEach.call(heads, function (h, c) {
    h.addEventListener('click', function () {
      var num = h.getAttribute('data-type') === 'num', dir = h.classList.contains('lb-desc') ? 1 : -1; if (!num && !h.classList.contains('lb-asc')) dir = 1;
      Array.prototype.forEach.call(heads, function (x) { x.classList.remove('lb-asc', 'lb-desc'); }); h.classList.add(dir === 1 ? 'lb-asc' : 'lb-desc');
      var rows = Array.prototype.slice.call(body.rows);
      rows.sort(function (a, b) {
        if (!num) return dir * a.cells[c].textContent.localeCompare(b.cells[c].textContent);
        var x = a.cells[c].getAttribute('data-v'), y = b.cells[c].getAttribute('data-v');
        if (x === '' && y === '') return 0; if (x === '') return 1; if (y === '') return -1; return dir * (x - y);
      });
      rows.forEach(function (r) { body.appendChild(r); });
    });
  });
})();
</script>

<div class="proj-banner"><h1 class="title is-1 proj-name">ParaGen-Bench Dataset</h1></div>

ParaGen-Bench comprises 44,000 trained checkpoints spanning 41 architectures and 29 datasets across seven task domains: image classification, text classification, image segmentation, reinforcement learning, and LoRA adaptation including mathematical reasoning, code generation, and multimodal understanding. Each checkpoint is paired with 50 paraphrased natural-language prompts and structured metadata capturing training trajectories and hyperparameters. This broad coverage enables direct comparison of different methods under the same target models and downstream evaluation.

<figure class="post-fig">
  <img src="/images/blog/paragen-bench/overview.png" alt="Overview of ParaGen-Bench">
  <figcaption>Overview of our proposed benchmark ParaGen-Bench.</figcaption>
</figure>

**Construction pipeline.** For each architecture&ndash;dataset pair, we first initialize the corresponding metadata entry with the dataset, target architecture, and training configuration. We then train the target model to convergence and continue optimization from the converged checkpoint using a new optimizer and a learning rate selected for that pair. During collection, we record the training hyperparameters, loss and validation trajectories, downstream performance, and parameter statistics for each checkpoint. We collect 200 consecutive checkpoints for image classification, text classification, and image segmentation, and 100 checkpoints for mathematical reasoning, code generation, multimodal understanding, and reinforcement learning. Each architecture&ndash;dataset pair is then annotated with a prompt set.

<figure class="post-fig">
  <img src="/images/blog/paragen-bench/pipeline.png" alt="Construction pipeline of ParaGen-Bench">
  <figcaption>Overview of the construction pipeline and examples.</figcaption>
</figure>

**Data analysis.** The benchmark contains 10,000 (22.7%) checkpoints for image classification, 14,000 (31.8%) for text classification, 7,000 (15.9%) for image segmentation, 2,400 (5.5%) for mathematical reasoning, 8,400 (19.1%) for code generation, 1,600 (3.6%) for multimodal understanding, and 600 (1.4%) for reinforcement learning. The corresponding prompt annotations are 2,500 (17.5%), 3,500 (24.6%), 1,750 (12.3%), 1,200 (8.4%), 4,200 (29.5%), 800 (5.6%), and 300 (2.1%), respectively. Each architecture&ndash;dataset pair is associated with 50 natural-language prompts, resulting in 14,250 prompt annotations across 285 architecture&ndash;dataset pairs.

<figure class="post-fig narrow">
  <img src="/images/blog/paragen-bench/statistics.png" alt="Checkpoint and prompt statistics">
  <figcaption>Statistics of checkpoints and prompts across seven task domains.</figcaption>
</figure>

<div class="proj-banner"><h1 class="title is-1 proj-name">Experimental Results</h1></div>

## Evaluated Methods

We evaluate ten recent representative parameter generation baselines and one weight-space programming (WSP) baseline with GPT-6 Astra, along with our proposed method LPG, and categorize the eleven baselines into three paradigms.

- **Diffusion-based** methods generate weights through iterative denoising, including P-Diff (<a href="https://arxiv.org/abs/2402.13144">Wang et al., 2024</a>), RPG (<a href="https://openreview.net/forum?id=65llKR17s4">Wang et al., 2025b</a>), D2NWG (<a href="https://arxiv.org/abs/2402.18153">Soro et al., 2025</a>), TINA (<a href="https://openreview.net/forum?id=Sg4OTjUPgB">Li et al., 2025</a>), and LoRAGen (<a href="https://openreview.net/forum?id=mrafO7aTYj">Huang et al., 2026</a>).
- **Hypernetwork-based** methods generate weights in a single forward pass, including SANE (<a href="https://arxiv.org/abs/2406.09997">Sch&uuml;rholt et al., 2024</a>), HyperTransformer (<a href="https://arxiv.org/abs/2201.04182">Zhmoginov et al., 2022</a>), DnD (<a href="https://openreview.net/forum?id=fTkBZLxBzV">Liang et al., 2025</a>), and T2L (<a href="https://openreview.net/forum?id=zWskCdu3QA">Charakorn et al., 2025</a>).
- **LLM-conditioned** methods either use language-model representations as conditioning inputs or use the reasoning capability of LLMs to read and write the target weights directly, including NeuroGen (<a href="https://arxiv.org/abs/2505.12470">Wang et al., 2025a</a>) and WSP (<a href="https://rikiyat.github.io/blog/weight-space-programming/">Takehi et al., 2026</a>).

## Results on Image and Text Classification

<figure class="post-fig">
  <img src="/images/blog/paragen-bench/table-classification.png" alt="Full parameter generation on image and text classification">
  <figcaption>Full parameter generation on image and text classification. Top-1 accuracy (%), mean &plusmn; std over 5 training seeds and 10 generations per seed. T1: diffusion-based, T2: hypernetwork-based, T3: LLM-conditioned. n.s.: not scalable. &#10007;: structurally incompatible.<br><br><b>Existing methods show two consistent limitations: (1) performance gaps increase on larger target models, and (2) architectures with more diverse layer types are more difficult to generate.</b></figcaption>
</figure>

## Results on Image Segmentation

<figure class="post-fig">
  <img src="/images/blog/paragen-bench/table-segmentation.png" alt="Parameter generation on image segmentation">
  <figcaption>Parameter generation on image segmentation. Mean IoU (%), mean &plusmn; std over 5 training seeds and 10 generations per seed.<br><br><b>Small parameter errors can lead to large performance drops in image segmentation. At similar parameter scales, segmentation shows substantially larger gaps than classification.</b></figcaption>
</figure>

## Results on LoRA Adaptation and Reinforcement Learning

<figure class="post-fig">
  <img src="/images/blog/paragen-bench/table-lora-rl.png" alt="Parameter generation on LoRA adaptation and reinforcement learning">
  <figcaption>Parameter generation on LoRA adaptation and reinforcement learning. Math (GSM8K) and coding (HumanEval) report Pass@1 (%). Multimodal understanding (ScienceQA, MMMU) reports accuracy (%). RL reports mean episodic return.<br><br><b>LoRA generation remains effective across reasoning and multimodal tasks, while reinforcement learning is substantially more sensitive to parameter generation errors.</b></figcaption>
</figure>

## Results on Cross-Task Generalization

<figure class="post-fig">
  <img src="/images/blog/paragen-bench/table-cross-task.png" alt="Cross-task generalization">
  <figcaption>Cross-task generalization on CIFAR-10 Binary Pairs, Mini-ImageNet 10-way, and CIFAR-10 Binary Subset. Top-1 accuracy (%) averaged over 10 sampled weights and 3 random seeds.<br><br><b>Cross-task generalization appears when the generation target has fewer parameters and the conditioning is dense.</b></figcaption>
</figure>

## Results on Efficiency

<figure class="post-fig narrow">
  <img src="/images/blog/paragen-bench/efficiency.png" alt="Efficiency comparison on Qwen3-1.7B LoRA adaptation">
  <figcaption>Efficiency comparison on Qwen3-1.7B LoRA adaptation. FLOPs (G): compute per adapter. Latency (ms): wall-clock time. Throughput (gen/s): adapters generated per second.<br><br><b>Diffusion-based methods remain competitive in accuracy but cost far more compute per generation. In contrast, hypernetwork-based and LLM-conditioned methods avoid iterative denoising entirely and produce weights in a single forward pass.</b></figcaption>
</figure>

## Proposed Baseline: LPG

We propose LLM-instructed parameter generation (LPG), a simple yet effective two-stage baseline. In the first stage, LPG trains a variational autoencoder over structure-aware tokenized weight sequences. In the second stage, a lightweight MLP projector is trained to map prompt embeddings extracted from a frozen LLM into the VAE latent space. LPG achieves performance comparable to existing generation methods and serves as a reference baseline for future work on ParaGen-Bench.

<figure class="post-fig narrow">
  <img src="/images/blog/paragen-bench/ablation.png" alt="Ablation study of LPG">
  <figcaption>Ablation study of our proposed LPG.</figcaption>
</figure>

Each component plays an effective role across target models, and all three are necessary for LPG on the parameter generation tasks.

## Findings

We identify three main findings across the benchmark from three perspectives.

- **Task perspective.** Compared with image classification, text classification, and LoRA adaptation, the evaluated methods produce less reliable parameters for image segmentation and reinforcement learning, where small errors in generated parameters can substantially affect pixel-level predictions or action selection.
- **Training perspective.** Better training objectives improve LoRA generation: reconstructing the full adaptation matrix is more effective than reconstructing the matrices A and B separately, while direct optimization of the downstream task loss provides another effective training objective.
- **Target model size perspective.** Performance gaps increase as target models grow larger, and architectures with mixed layer types show even larger gaps, with several examined methods reaching near-random performance.

## Limitations and Future Directions

ParaGen-Bench does not include several specialized domains such as finance, law, and healthcare. We have not evaluated full-parameter generation for billion-scale models. Robustness to noisy, ambiguous, or adversarial instructions remains underexplored. Future exploration should include more domain-specific tasks, develop more effective and efficient training strategies for parameter generation, and strengthen the robustness of conditional parameter generation.

## BibTeX

```bibtex
@inproceedings{li2027paragenbench,
  title     = {ParaGen-Bench: A Benchmark for Neural Network Parameter Generation},
  author    = {Li, Chenjia and Huang, Ruiquan and Zhang, Yusen and Li, Xi and Wang, Jiaqi},
  booktitle = {International Conference on Learning Representations},
  year      = {2027}
}
```
