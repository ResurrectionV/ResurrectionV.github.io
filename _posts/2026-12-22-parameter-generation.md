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
- **Finding 3. The larger the target model size, the larger the performance gap.** We found that on SST-2, TINA reaches 81.35 against 81.77 for the trained model on a Transformer with 0.79M parameters, but 64.18 against 84.40 on BERT-tiny with 3.2M parameters.

These findings point to three directions for future work.

- **Train with the task loss.** A generator trained only to reconstruct parameters does not see the drop in Finding 1. Training with the downstream task loss is one way to address it.
- **Choose a better generation target.** For LoRA, the matrices A and B are not unique for the same weight update. Future methods could generate a representation of the update that removes this ambiguity.
- **Model the structure of the target network.** Closing the gap in Finding 3 may require generators that model the layer structure of the target network.

<div class="read-more"><a class="button is-rounded is-dark" href="/blog/paragen-bench/">Read more about ParaGen-Bench</a></div>

## Step 2: Scaling LoRA Generation

Next, we are curious whether a scaling law appears in LoRA generation from few-shot examples. Generative models for text and images keep improving with more training data, but existing LoRA generators are trained on only a few hundred adapters or tasks.

To study this question, we first build the training data at scale. A task is a small set of labeled examples, and each task has one LoRA adapter trained on it. For vision, a task is a 10-class classification problem drawn from CIFAR-100 or Tiny-ImageNet. We train **100,000 adapters** for each of six dataset-backbone pairs. For language, a task is 100 examples drawn from one dataset. We train **10,000 adapters** for each of 14 datasets, covering commonsense reasoning, math, SQL, and Python.

With these adapter banks, we propose <a href="/blog/stage/">STAGE</a>, a conditional Flow Matching framework that generates a LoRA adapter directly from a few support examples, one image per class for vision and 10 examples for language, without gradient-based adapter fitting at deployment.

{% include proj-carousel.html slides=page.car_stage %}

We have three insights.

- **Insight 1. More adapters help, but not equally in vision and language.** For image classification, accuracy increases from the 1K to the 100K bank in all six dataset-backbone settings. For text, the largest improvements occur between 200 and 1,000 adapters per dataset, and further scaling yields comparatively small changes.
- **Insight 2. A few examples are enough to generate a useful adapter.** With one image per class, generated adapters improve over the frozen classifier by up to 13.4 points on CIFAR-100 and 9.9 points on Tiny-ImageNet. With 10 examples, they improve over the base model on all 14 text datasets, by 31.7 points on e-SNLI and 21.9 points on WikiSQL.
- **Insight 3. Generated adapters can beat adapters trained on the task.** On 12 of 14 text datasets, the generated adapter outperforms a LoRA trained directly on 100 examples of the same task. Full SFT is still higher on all datasets.

These insights point to four directions for future work.

- **Generalization beyond the bank.** On text datasets outside generator training, transfer is positive but not uniform. Gains are small on five multiple-choice datasets and mixed on math, Python, and SQL. Future work could improve transfer to datasets outside the bank.
- **Task-level adaptation for text.** In our text benchmark, a task is a random sample of one dataset, and adaptation is at the level of the dataset. Future work could define text tasks that differ within one dataset, as class sets do in vision.
- **Better candidate selection.** A gap remains between the adapter selected with the support set and the best of the generated candidates. Better selection from a few examples can narrow it.
- **Deeper layers and lower cost.** Future work could extend adaptation to deeper vision layers and reduce the costs of bank construction and sampling.

<div class="read-more"><a class="button is-rounded is-dark" href="/blog/stage/">Read more about STAGE</a></div>

## Step 3: What Works and What Comes Next

After building a benchmark and scaling LoRA generation, we feel this is a good time to pause and take a careful look at LoRA parameter generation. What works now, and what should come next?

To answer this, we systematically investigate **five typical LoRA generation methods** across both task-level and context-level settings, evaluating their performance and efficiency against **five created baselines**.

{% include proj-carousel.html slides=page.car_analysis %}

We have four insights.

- **Insight 1. LoRA generation works on seen tasks, at a lower cost.** Task-level LoRA generation approaches task-specific SFT performance on seen tasks at substantially lower adaptation costs. Context-level generation achieves performance comparable to context distillation in most settings.
- **Insight 2. Generalization to unseen tasks is limited.** Generators trained on 220 SNI tasks show limited and inconsistent generalization on 36 unseen SNI tasks and 10 unseen benchmarks.
- **Insight 3. More diverse training tasks help.** Training on more diverse task combinations improves generalization to unseen tasks. On tasks built from eight DBpedia classes, both T2L and LoRAGen improve as the training tasks cover more of the task space.
- **Insight 4. Downstream performance is not enough.** Downstream performance does not fully reflect whether a generated LoRA follows the task condition it is given. Task-condition following should be taken into consideration when we evaluate LoRA generation.

These insights point to two directions for future work.

- **Generalization to unseen tasks.** Future methods should improve generalization to unseen tasks to reach performance comparable to task-specific SFT.
- **Evaluation beyond task performance.** LoRA generation methods should also be assessed on other dimensions, such as task-condition following.

<div class="read-more"><a class="button is-rounded is-dark" href="/blog/lora-generation/">Read more about the analysis</a></div>

## Summary

The three works follow one line. ParaGen-Bench makes parameter generation methods comparable and shows where the gaps are. STAGE shows that scaling task&ndash;adapter supervision is a promising direction for closing them. The analysis clarifies what existing LoRA generation methods can achieve, and points future research to generalization to unseen tasks and to evaluation dimensions beyond downstream task performance, such as task-condition following.

## Acknowledgement

Thanks to all co-authors for their contributions: <a href="https://sajidahmed12.github.io/">Md Sajid Ahmed</a>, <a href="https://jackqqwang.github.io/">Jiaqi Wang</a>, <a href="https://yuszh.com/">Yusen Zhang</a>, <a href="https://ruiquan5514.github.io/">Ruiquan Huang</a>, <a href="https://lixi1994.github.io/">Xi Li</a>, and <a href="https://www.cs.columbia.edu/~zhouyu/">Zhou Yu</a>.
