---
title: "Towards AI for Model Weight Generation: Where Are We Now and What Comes Next?"
date: 2026-12-22 12:00:00 -0600
permalink: /blog/parameter-generation/
redirect_from:
  - /blog/research-overview/
blog: true
excerpt: "How three works connect: a unified benchmark for parameter generation, scaling LoRA generation with large adapter banks, and an analysis of what works and what comes next."
teaser: /images/selected/paragen-bench-overview.png
layout: project
subtitle: "Towards AI for Model Weight Generation: Where Are We Now and What Comes Next?"
nav_title: "Parameter Generation"
authors:
  - name: "Chenjia Li"
    url: "https://resurrectionv.github.io/"
affiliation: "RIDER Lab, Department of Computer Science and Software Engineering, Auburn University"
show_date: true
use_carousel: true
car_paragen:
  - img: "/images/blog/paragen-bench/overview-a.png"
    caption: "<b>ParaGen-Bench covers <u>seven task domains</u>. Each model comes with metadata that records its <u>training information</u> and <u>model parameter information</u>.</b>"
  - img: "/images/blog/paragen-bench/overview-b.png"
    caption: "<b>Starting from a <u>base template</u> and the <u>metadata</u>, we use an LLM to collect <u>14,250 prompts</u>. We also record the <u>training trajectories</u> with 44,000 checkpoints.</b>"
  - img: "/images/blog/paragen-bench/pipeline.png"
    caption: "<b>To build the benchmark, we (1) choose a <u>training dataset</u>, (2) choose a <u>target architecture</u>, (3) set up the <u>training configuration</u>, and (4) train the model and collect its <u>metadata</u>. Finally, we give the metadata to an LLM to <u>augment the prompts</u>.</b>"
  - img: "/images/blog/paragen-bench/statistics.png"
    caption: "<b>Statistics of checkpoints and prompts across seven task domains.</b>"
    width: "72%"
car_stage:
  - img: "/images/blog/stage/scaling-stacked.png"
    caption: "<b><u>Scaling the LoRA bank</u> improves LoRA generation, (a) from 1K to 100K adapters for image classification and (b) from 200 to 1K adapters for text generation.</b>"
  - img: "/images/blog/stage/pipeline.png"
    caption: "<b>STAGE has four steps. (1) Build a <u>task-specific LoRA bank</u>, (2) pair each adapter with its <u>task condition</u>, (3) train a <u>conditional Flow Matching</u> model, and (4) scale at test time by generating N adapters and <u>selecting the best of N</u> with the support examples.</b>"
  - img: "/images/blog/stage/bank-scaling.png"
    caption: "<b>Performance of generated adapters as the <u>LoRA bank grows</u>. (a) Image classification keeps improving up to 100K adapters. (b) Text generation improves most from 200 to 1K adapters.</b>"
car_analysis:
  - img: "/images/blog/lora-generation/efficiency-task.png"
    caption: "<b>(a) The cost of <u>training one generator</u>, as a percentage of the cost of training a LoRA for every task with SFT. (b) After training, the FLOPs needed to <u>generate one adapter</u>, compared with the FLOPs needed to train one with SFT.</b>"
  - img: "/images/blog/lora-generation/density.png"
    caption: "<b>Each task picks some of <u>eight DBpedia classes</u>, and the model answers yes if a text belongs to one of them. (a) <u>Accuracy on 20 unseen tasks</u> as the number of training tasks grows. (b) The <u>percentage of generated adapters</u> that get all eight class decisions right.</b>"
  - img: "/images/blog/lora-generation/condition.png"
    caption: "<b>We generate an adapter from the <u>right task description (matched)</u>, the <u>description of another task (mismatched)</u>, or <u>random text</u>. The scores of T2L and DnD barely change, and stay close to the <u>average of all training adapters</u> (dashed line).</b>"
---

<figure class="post-fig">
  <img src="/images/blog/parameter-generation/training-vs-generation.png" alt="Conventional training and parameter generation">
  <figcaption><b>Conventional training fits the weights of a network with labeled data and backpropagation. Parameter generation produces the weights directly from a task description or a few data samples.</b></figcaption>
</figure>

Generative models can now produce text, images, and video from a simple natural language instruction. But it is still unknown whether neural network parameters can be treated as a new data modality and reliably generated from a natural language description or a few data samples. For example, can we simply ask *"Build a cat vs. dog classifier"* and get a CNN that tells cats from dogs, without gradient-based optimization? We believe now is a good time to explore neural network parameter generation, and we ask the following research questions.

- *Can parameter generative models reach the level that generative models have reached for text and images?*
- *Can a LoRA be generated from a natural language description or a few data samples, and turn a large model into a task-specific expert?*
- *Can the ability of LLMs be used to understand parameters and the weight space, and make parameters more interpretable?*

To answer these questions, we have carried out three studies. (1) We first build a benchmark that makes existing methods comparable. (2) We then study how to scale LoRA generation with large banks of trained adapters. (3) Finally, we analyze what current LoRA generation methods can already achieve and what comes next.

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
    - **LLM-conditioned** methods either use language-model representations as conditioning inputs or use the reasoning capability of LLMs to read and write the target weights directly, including NeuroGen (<a href="https://arxiv.org/abs/2505.12470">Wang et al., 2025a</a>) and Weight-Space Programming (WSP) (<a href="https://rikiyat.github.io/blog/weight-space-programming/">Takehi et al., 2026</a>).
- **Context-level** generation encodes a context into adapter weights, allowing the model to answer questions about it without the context in the prompt, including Generative Adapter (<a href="https://arxiv.org/abs/2411.05877">Chen et al., 2025</a>) and SHINE (<a href="https://arxiv.org/abs/2602.06358">Liu et al., 2026</a>).

<figure class="post-fig">
  <img src="/images/blog/parameter-generation/existing-methods.png" alt="Task-level and context-level parameter generation">
  <figcaption><b>Task-level generation produces the weights of a target network from a task description or data samples. Context-level generation encodes a context into adapter weights, and the model then answers questions without the context in the prompt.</b></figcaption>
</figure>

## Step 1: A Unified Benchmark

Recently, a number of impactful and pioneering works on parameter generation have appeared, spanning diffusion-based, hypernetwork-based, and LLM-conditioned approaches. A key challenge is that each method is trained on its own data and studied under different target architectures, task domains, and evaluation protocols, which makes direct comparison difficult. To make these methods comparable, we build <a href="/blog/paragen-bench/">ParaGen-Bench</a>, the first benchmark for neural network parameter generation, with **44,000 trained checkpoints** across **41 architectures** and **29 datasets** in seven task domains.

{% include proj-carousel.html slides=page.car_paragen %}

With eleven methods under the same setting, we have three findings.

- **Finding 1. Different domains show different gaps and different causes.**
    - **In image classification**, diverse layer types and BatchNorm statistics make the weights harder to generate, and five methods drop to near-random accuracy on MobileNetV3.
    - **In text classification**, the layer types are more uniform, and the generated weights are closer to the trained models.
    - **In image segmentation**, a small error in the generated weights is amplified into pixel-wise errors, which leads to lower performance and larger variation in performance.
    - **In reinforcement learning**, a small error in the generated weights changes the actions the agent takes, and these wrong actions add up over an episode, resulting in a low total reward.
    - **In LoRA adaptation**, adapters are easier to generate than full model parameters, but they become harder to generate as the number of LoRA tasks grows.
- **Finding 2. LoRA generation needs a tailored objective function.** LoRAGen trains the generator to match the direction and the strength of the full weight update Δ<b><i>W</i></b> = <b><i>BA</i></b>. This is more effective than minimizing the difference between generated and target LoRA adapters on <b><i>A</i></b> and <b><i>B</i></b> separately.
- **Finding 3. The larger the target model size, the larger the performance gap.** On SST-2, TINA reaches 81.35 and 64.18 against 81.77 and 84.40 for the trained models, on a 0.79M Transformer and a 3.2M BERT-tiny.

These findings point to three directions for future work.

- **Train with the task loss.** A generator trained only to reconstruct parameters does not see the drop in Finding 1. Training with the downstream task loss is one way to address it.
- **Choose a better generation target.** For LoRA, the matrices A and B are not unique for the same weight update. Future methods could generate a representation of the update that removes this ambiguity.
- **Model the structure of the target network.** Closing the gap in Finding 3 may require generators that model the layer structure of the target network.

<div class="read-more"><a class="button is-rounded is-dark" href="/blog/paragen-bench/">Read more about ParaGen-Bench</a></div>

## Step 2: Scaling LoRA Generation

Next, we are curious whether a scaling law appears in LoRA generation. To explore this, we build LoRA adapters at scale. We sample 100 examples from a dataset and train one LoRA adapter on them, and each adapter is one task. In this way, we train **100,000 adapters** for each of six vision dataset-backbone pairs and **10,000 adapters** for each of 14 language datasets. With these adapters, we propose <a href="/blog/stage/">STAGE</a>, a Flow Matching based method that generates a LoRA adapter from a few examples.

{% include proj-carousel.html slides=page.car_stage %}

We have three findings.

- **Finding 1. More adapters improve LoRA generation.** In vision, performance keeps improving all the way from 1K to 100K adapters, but in language most of the improvement already comes between 200 and 1K adapters per dataset.
- **Finding 2. A few examples are enough to generate a useful adapter.** They improve the frozen classifier by up to 13.4 points with one image per class, and the base model on all 14 language datasets with 10 examples.
- **Finding 3. Generated adapters can outperform adapters trained on the same task.** They outperform LoRA adapters trained on 100 examples on 12 of 14 language datasets, but a gap to full-dataset training remains.

These findings point to four directions for future work.

- **Generalization beyond the bank.** On text datasets outside generator training, transfer is positive but not uniform. Gains are small on five multiple-choice datasets and mixed on math, Python, and SQL. Future work could improve transfer to datasets outside the bank.
- **Task-level adaptation for text.** In our text benchmark, a task is a random sample of one dataset, and adaptation is at the level of the dataset. Future work could define text tasks that differ within one dataset, as class sets do in vision.
- **Better candidate selection.** A gap remains between the adapter selected with the support set and the best of the generated candidates. Better selection from a few examples can narrow it.
- **Deeper layers and lower cost.** Future work could extend adaptation to deeper vision layers and reduce the costs of bank construction and sampling.

<div class="read-more"><a class="button is-rounded is-dark" href="/blog/stage/">Read more about STAGE</a></div>

## Step 3: What Works and What Comes Next

After building a benchmark and scaling LoRA generation, we feel this is a good time to pause and take a careful look at LoRA parameter generation. **What works now, and what should come next?** To answer this, we systematically investigate **five representative LoRA generation methods** across both task-level and context-level settings, evaluating their performance and efficiency against **five strong baselines**.

{% include proj-carousel.html slides=page.car_analysis %}

We have four findings.

- **Finding 1. LoRA generation works on seen tasks, but the gap grows with more tasks.** Generated adapters are comparable to SFT on 20 seen tasks at a lower adaptation cost, but fall far below SFT on 220 SNI tasks. Context-level generation achieves performance comparable to context distillation in most settings.
- **Finding 2. Generalization to unseen tasks is limited.** On unseen tasks, generated adapters improve over the base model, but the gap to task-specific LoRA adapters is much larger than on seen tasks.
- **Finding 3. More diverse training tasks improve generalization.** On tasks built from eight DBpedia classes, both T2L and LoRAGen improve on unseen tasks as the training tasks cover more of the task space.
- **Finding 4. Evaluation should consider task-condition following.** Generated adapters improve performance over the base model, but the adapters generated from different task conditions differ little from each other.

These findings point to five directions for future work.

- **More diverse training tasks.** Scaling the number of training tasks is one way to improve generalization.
- **Loss functions designed for LoRA generation.** One example is a distributional loss that learns a distribution over adapters for each task.
- **Less shortcut learning.** The target adapters can be trained to make their updates less related to the behaviors shared across tasks.
- **LLMs for understanding the parameter space.** The reasoning ability of LLMs could be used to read LoRA weights and explain what they encode.
- **Encoders designed for LoRA.** An encoder for LoRA weights should be designed around the properties of LoRA, such as its low-rank structure.

<div class="read-more"><a class="button is-rounded is-dark" href="/blog/lora-generation/">Read more about the analysis</a></div>

## Summary

The three works follow one line. ParaGen-Bench makes parameter generation methods comparable and shows where the gaps are. STAGE shows that scaling task&ndash;adapter supervision is a promising direction for closing them. The analysis clarifies what existing LoRA generation methods can achieve, and points future research to generalization to unseen tasks and to evaluation dimensions beyond downstream task performance, such as task-condition following.

## Acknowledgement

Thanks to all co-authors for their contributions: <a href="https://sajidahmed12.github.io/">Md Sajid Ahmed</a>, <a href="https://jackqqwang.github.io/">Jiaqi Wang</a>, <a href="https://yuszh.com/">Yusen Zhang</a>, <a href="https://ruiquan5514.github.io/">Ruiquan Huang</a>, <a href="https://lixi1994.github.io/">Xi Li</a>, and <a href="https://www.cs.columbia.edu/~zhouyu/">Zhou Yu</a>.
