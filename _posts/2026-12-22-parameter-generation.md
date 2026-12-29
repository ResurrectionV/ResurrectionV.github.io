---
title: "Neural Network Parameter Generation: How Far Is AI from Understanding AI?"
date: 2026-12-22 12:00:00 -0600
permalink: /blog/parameter-generation/
redirect_from:
  - /blog/research-overview/
blog: true
excerpt: "How three works connect: a unified benchmark for parameter generation, scaling LoRA generation with large adapter banks, and an analysis of what works and what comes next."
teaser: /images/selected/paragen-bench-overview.png
layout: project
subtitle: "Neural Network Parameter Generation: How Far Is AI from Understanding AI?"
nav_title: "Parameter Generation"
authors:
  - name: "Chenjia Li"
    url: "https://resurrectionv.github.io/"
affiliation: "RIDER Lab, Department of Computer Science and Software Engineering, Auburn University"
show_date: true
use_carousel: true
car_methods:
  - img: "/images/blog/methods/loragen.png"
    caption: "<b>LoRAGen</b> (diffusion-based) encodes LoRA parameters into a latent space with an autoencoder and generates the latent with a diffusion model conditioned on a task description. Figure from <a href=\"https://openreview.net/forum?id=mrafO7aTYj\">Huang et al., 2026</a>."
  - img: "/images/blog/methods/t2l.png"
    caption: "<b>T2L</b> (hypernetwork-based) trains a hypernetwork that generates LoRA adaptation matrices from a task description in a single forward pass. Figure from <a href=\"https://openreview.net/forum?id=zWskCdu3QA\">Charakorn et al., 2025</a>."
  - img: "/images/blog/methods/neurogen.png"
    caption: "<b>NeuroGen</b> (LLM-conditioned) uses a large language model to generate the parameters of a target network. Figure from <a href=\"https://arxiv.org/abs/2505.12470\">Wang et al., 2025a</a>."
  - img: "/images/blog/methods/shine.png"
    caption: "<b>SHINE</b> (context-level) maps a context to a LoRA in a single pass, and the LoRA then answers questions without the context in the prompt. Figure from <a href=\"https://arxiv.org/abs/2602.06358\">Liu et al., 2026</a>."
car_paragen:
  - img: "/images/blog/paragen-bench/overview.png"
    caption: "Overview of our proposed benchmark ParaGen-Bench."
  - img: "/images/blog/paragen-bench/pipeline.png"
    caption: "Overview of the construction pipeline and examples."
  - img: "/images/blog/paragen-bench/statistics.png"
    caption: "Statistics of checkpoints and prompts across seven task domains."
    width: "72%"
car_stage:
  - img: "/images/blog/stage/scaling.png"
    caption: "Scaling task-specific adapter banks. (a) Image classification: increasing the task-specific LoRA bank from 1K to 100K adapters per dataset&ndash;backbone pair improves the accuracy of generated adapters. (b) Text generation: scaling the task-specific adapter bank from 200 to 1K adapters per dataset similarly improves downstream task adaptation."
  - img: "/images/blog/stage/pipeline.png"
    caption: "Overview of the four-step pipeline for STAGE."
  - img: "/images/blog/stage/bank-scaling.png"
    caption: "Effect of scaling LoRA banks on generated-adapter performance. Left: image classification tasks. Right: 5 text datasets."
car_analysis:
  - img: "/images/blog/lora-generation/efficiency-task.png"
    caption: "Task-level adaptation efficiency. (a) Total training FLOPs as the number of SNI tasks increases, normalized by the cost of training one task-specific LoRA per task with SFT. (b) Marginal FLOPs required to adapt to one new task after generator training."
  - img: "/images/blog/lora-generation/density.png"
    caption: "Effect of training-task density on generalization. Generators are trained on increasing numbers of tasks defined by combinations of eight DBpedia classes and evaluated on 20 unseen tasks."
  - img: "/images/blog/lora-generation/condition.png"
    caption: "Effect of conditioning inputs on unseen-task performance. Performance on 36 unseen SNI tasks under matched task descriptions, mismatched task descriptions, and random text."
---

Generative models can now produce text, images, and video from a simple natural language instruction. This makes us wonder whether neural network parameters can be treated as a new data modality and generated in the same way. For example, instead of training a cat-vs-dog classifier end to end, can we simply ask "give me a cat-vs-dog classifier" and get a CNN that tells cats from dogs?

This is the goal of neural network parameter generation, a paradigm of producing the trained weights of a target network through a learned generator. It has emerged as a new direction for acquiring model parameters beyond hand-designed algorithms and backpropagation.

More broadly, we have the following questions about parameter generation and weight space learning.

- *Can parameter generative models reach the level that generative models have reached for text and images?*
- *Can a LoRA be generated from a natural language description or a few data samples, and turn a large model into a task-specific expert?*
- *Can the ability of LLMs be used to understand parameters and the weight space, and make parameters more interpretable?*

To explore these questions, we have carried out three studies. (1) We first build a benchmark that makes existing methods comparable. (2) We then study how to scale LoRA generation with large banks of trained adapters. (3) Finally, we analyze what current LoRA generation methods can already achieve and what comes next.

<div class="series">
  <a href="/blog/paragen-bench/"><span class="step">Step 1 &middot; Benchmark</span><span class="name">ParaGen-Bench</span><span class="desc">A benchmark for neural network parameter generation.</span><span class="authors"><b>Chenjia Li</b>, Ruiquan Huang, Yusen Zhang, Xi Li, Jiaqi Wang</span><span class="venue">ICLR 2027</span></a>
  <a href="/blog/stage/"><span class="step">Step 2 &middot; Scaling</span><span class="name">STAGE</span><span class="desc">Scaling task-specific LoRA generation from few-shot examples.</span><span class="authors">Md Sajid Ahmed*, <b>Chenjia Li</b>*, Jiaqi Wang, Ruiquan Huang</span><span class="venue">ICLR 2027</span></a>
  <a href="/blog/lora-generation/"><span class="step">Step 3 &middot; Analysis</span><span class="name">LoRA Parameter Generation</span><span class="desc">What works and what comes next.</span><span class="authors"><b>Chenjia Li</b>, Zhou Yu, Yusen Zhang, Jiaqi Wang</span><span class="venue review">Under review</span></a>
</div>
<p class="series-note">* Equal contribution</p>

## Existing Methods

Existing methods fall into two settings.

- **Task-level** generation produces the weights of a target network from a task description or data samples.
    - **Diffusion-based** methods generate weights through iterative denoising, including P-Diff (<a href="https://arxiv.org/abs/2402.13144">Wang et al., 2024</a>), RPG (<a href="https://openreview.net/forum?id=65llKR17s4">Wang et al., 2025b</a>), D2NWG (<a href="https://arxiv.org/abs/2402.18153">Soro et al., 2025</a>), TINA (<a href="https://openreview.net/forum?id=Sg4OTjUPgB">Li et al., 2025</a>), and LoRAGen (<a href="https://openreview.net/forum?id=mrafO7aTYj">Huang et al., 2026</a>).
    - **Hypernetwork-based** methods generate weights in a single forward pass, including SANE (<a href="https://arxiv.org/abs/2406.09997">Sch&uuml;rholt et al., 2024</a>), HyperTransformer (<a href="https://arxiv.org/abs/2201.04182">Zhmoginov et al., 2022</a>), DnD (<a href="https://openreview.net/forum?id=fTkBZLxBzV">Liang et al., 2025</a>), and T2L (<a href="https://openreview.net/forum?id=zWskCdu3QA">Charakorn et al., 2025</a>).
    - **LLM-conditioned** methods either use language-model representations as conditioning inputs or use the reasoning capability of LLMs to read and write the target weights directly, including NeuroGen (<a href="https://arxiv.org/abs/2505.12470">Wang et al., 2025a</a>) and WSP (<a href="https://rikiyat.github.io/blog/weight-space-programming/">Takehi et al., 2026</a>).
- **Context-level** generation encodes a context into adapter weights, allowing the model to answer questions about it without the context in the prompt, including Generative Adapter (<a href="https://arxiv.org/abs/2411.05877">Chen et al., 2025</a>) and SHINE (<a href="https://arxiv.org/abs/2602.06358">Liu et al., 2026</a>).

{% include proj-carousel.html slides=page.car_methods %}

## Step 1: A Unified Benchmark

Recently, a number of impactful and pioneering works on parameter generation have appeared, spanning diffusion-based, hypernetwork-based, and LLM-conditioned approaches. For example, T2L, DnD, and LoRAGen all generate LoRA adapters. T2L is trained on adapters for Super-Natural Instructions (<a href="https://arxiv.org/abs/2204.07705">Wang et al., 2022</a>) tasks, with one adapter per task. DnD is trained on many checkpoints collected during the fine-tuning of each dataset. LoRAGen is trained on adapters for FLAN (<a href="https://arxiv.org/abs/2109.01652">Wei et al., 2022</a>) tasks from LoRAHub (<a href="https://arxiv.org/abs/2307.13269">Huang et al., 2023</a>). A key challenge is that these methods are trained on different datasets and prepare the target parameters in different ways. Their results are not directly comparable.

To make these methods comparable, we build <a href="/blog/paragen-bench/">ParaGen-Bench</a>, the first benchmark for neural network parameter generation. It comprises **44,000 trained checkpoints** across **41 architectures** and **29 datasets** in seven task domains. All methods are tested on the same target models with the same downstream evaluation.

{% include proj-carousel.html slides=page.car_paragen %}

With eleven methods under the same setting, we have three insights.

- **Insight 1. The gap depends on the task.** On text classification, the best generator reaches 70.03 against 71.30 for trained models. On image segmentation it is 45.87 against 69.79, and on reinforcement learning most generators get negative scores. A small error in the parameters is enough to break pixel-level predictions or action selection.
- **Insight 2. The training objective matters for LoRA.** Reconstructing the full adaptation matrix is more effective than reconstructing the matrices A and B separately.
- **Insight 3. The gap grows with the target model.** Performance gaps increase as target models grow larger. The structure of the model also matters. SANE reaches 78.12 on BERT-tiny and 11.72 on MobileNetV3, two models of similar size.

These insights point to three directions for future work.

- **Train with the task loss.** A generator trained only to reconstruct parameters does not see the drop in Insight 1. Training with the downstream task loss is one way to address it.
- **Choose a better generation target.** For LoRA, the matrices A and B are not unique for the same weight update. Future methods could generate a representation of the update that removes this ambiguity.
- **Model the structure of the target network.** Closing the gap in Insight 3 may require generators that model the layer structure of the target network.

<div class="read-more"><a class="button is-rounded is-dark" href="/blog/paragen-bench/">Read more about ParaGen-Bench</a></div>

## Step 2: Scaling LoRA Generation

Several recent works generate a LoRA adapter for a new task without per-task training. But these generators are trained on a few hundred checkpoints or about a thousand tasks, and the benchmark shows that gaps remain between generated and trained LoRA adapters. It is unclear whether previously optimized task adapters can serve as supervision at a much larger scale, and how generation changes as this supervision grows.

To study this, we introduce <a href="/blog/stage/">STAGE</a>, a conditional Flow Matching framework that generates LoRA adapters directly from support examples without gradient-based adapter fitting at deployment. For image classification, we construct up to **100,000 fitted adapters per dataset-backbone pair**, and compare bank sizes of 1K, 10K, and 100K.

{% include proj-carousel.html slides=page.car_stage %}

We identify three main findings.

- **Scaling perspective.** At a fixed generation budget, support-selected accuracy increases from the 1K to the 100K bank in all six dataset-backbone settings.
- **Image classification.** With only a few support images, generated adapters improve official-split accuracy over the frozen classifier by up to approximately 13.4 and 9.9 percentage points on CIFAR-100 and Tiny-ImageNet.
- **Text generation.** A text generator evaluated on 14 language-generation datasets reaches accuracy gains of 31.7 and 21.9 percentage points on e-SNLI and WikiSQL.

Based on these results, we suggest two directions for future work.

- **Larger adapter banks.** Fitted adapters can serve as reusable training data. The largest banks we build have 100K adapters per dataset-backbone pair for image classification and 1K adapters per dataset for text generation. Whether the gain continues beyond these sizes remains open.
- **Where scaling helps.** The benefit of a larger bank varies with the task and the backbone. Knowing which tasks benefit could guide which adapters to collect.

<div class="read-more"><a class="button is-rounded is-dark" href="/blog/stage/">Read more about STAGE</a></div>

## Step 3: What Works and What Comes Next

LoRA generation has recently emerged as an approach to language model adaptation, producing LoRA adapters in a single forward pass without per-task training. But what existing LoRA generation methods can and cannot achieve is still not well understood.

We systematically investigate **five typical LoRA generation methods** across both task-level and context-level settings, evaluating their performance and efficiency against **five created baselines**.

{% include proj-carousel.html slides=page.car_analysis %}

We identify four main findings.

- **Seen tasks.** Task- and context-level LoRA generation achieve performance comparable to task-specific SFT on seen tasks and to context distillation at substantially lower adaptation costs.
- **Unseen tasks.** Current LoRA generation methods show limited generalization to unseen tasks.
- **Training-task density.** Training on more diverse task combinations can improve generalization to unseen tasks.
- **Task-condition following.** Task-condition following should be taken into consideration when we evaluate LoRA generation.

Based on these results, we suggest two directions for future work.

- **Generalization to unseen tasks.** Future methods should improve generalization to unseen tasks to reach performance comparable to task-specific SFT.
- **Evaluation beyond task performance.** LoRA generation methods should also be assessed on other dimensions, such as task-condition following.

<div class="read-more"><a class="button is-rounded is-dark" href="/blog/lora-generation/">Read more about the analysis</a></div>

## Summary

The three works follow one line. ParaGen-Bench makes parameter generation methods comparable and shows where the gaps are. STAGE shows that scaling task&ndash;adapter supervision is a promising direction for closing them. The analysis clarifies what existing LoRA generation methods can achieve, and points future research to generalization to unseen tasks and to evaluation dimensions beyond downstream task performance, such as task-condition following.

## Acknowledgement

Thanks to all co-authors for their contributions: <a href="https://sajidahmed12.github.io/">Md Sajid Ahmed</a>, <a href="https://jackqqwang.github.io/">Jiaqi Wang</a>, <a href="https://yuszh.com/">Yusen Zhang</a>, <a href="https://ruiquan5514.github.io/">Ruiquan Huang</a>, <a href="https://lixi1994.github.io/">Xi Li</a>, and <a href="https://www.cs.columbia.edu/~zhouyu/">Zhou Yu</a>.
