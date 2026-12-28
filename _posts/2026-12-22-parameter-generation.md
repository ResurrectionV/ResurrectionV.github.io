---
title: "Neural Network Parameter Generation: How Far Is AI from Understanding AI?"
date: 2026-12-22 12:00:00 -0600
permalink: /blog/parameter-generation/
redirect_from:
  - /blog/research-overview/
blog: true
excerpt: "What a parameter generator should deliver, what existing methods are trained on, and what three studies tell us about how far the field is."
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

## 1. The Question

A trained network is the output of an optimization run. Every new task repeats that run. Neural network parameter generation asks whether the run can be replaced: a generator takes a description of the task, or a few examples, and outputs the weights directly.

To do this, one model has to know what the weights of another model should be for a given task. This is what we mean by AI understanding AI, and parameter generation is a concrete way to measure it.

If this works, a generator should deliver three things.

- **Quality.** The generated weights perform close to weights obtained by training on the same task.
- **Cost.** Producing weights for one more task is cheaper than training on it.
- **Generalization.** The generator produces useful weights for tasks it was not trained on, and the weights depend on the task it is given.

We use these three criteria throughout this page. Sections 2 and 3 look at what existing methods are and what they are trained on. Sections 4 to 6 report what we measured. Section 7 returns to the three criteria.

## 2. What Methods Exist?

Existing methods differ first in how the generator produces weights. We group them by generation mechanism only, without considering the type of condition.

- **Diffusion-based** methods generate weights by iterative denoising: P-Diff, RPG, D2NWG, TINA, and LoRAGen.
- **Hypernetwork-based** methods generate weights in a single forward pass: SANE, HyperTransformer, DnD, and T2L.
- **LLM-conditioned** methods rely on a large language model. NeuroGen uses the representations of a language model as the conditioning signal. Weight-space programming (WSP) goes further: the language model reads and writes the weights of the target network directly, and no generator is trained.

The mechanism is only one axis. Two methods in the same family can generate different things from different inputs, so we also ask what each method generates and what it is conditioned on.

- **What is generated.** A full network, a subset of its parameters, a LoRA adapter for a task, or a LoRA adapter that stores one context passage (Generative Adapter, SHINE).
- **What the generator is conditioned on.** Nothing, a text description of the task, data samples from the task, or the context itself.

## 3. What Are These Methods Trained On?

A generator learns from examples of weights, so the next question is where those examples come from. The table below lists how each method is trained and what it takes as input.

| Method | Family | Generates | Trained on | Condition |
|---|---|---|---|---|
| P-Diff | Diffusion | A selected subset of parameters, or a small full network | Checkpoints of one trained network, through an autoencoder and latent diffusion | None |
| RPG | Diffusion | Full networks | Checkpoints of one trained network, tokenized layer by layer | None |
| D2NWG | Diffusion | Full networks | Latents of trained weights paired with an embedding of their dataset | Data samples |
| TINA | Diffusion | Personalized classifiers | Task-specific models fine-tuned from one generic model | Task description |
| LoRAGen | Diffusion | LoRA adapters | Task LoRA adapters, supervised on the full update &Delta;W = BA | Task description |
| SANE | Hypernetwork | Full networks | Model zoos, with masked reconstruction and a contrastive loss | None (samples from the learned embedding space) |
| HyperTransformer | Hypernetwork | Small CNNs | No checkpoints; the query-set loss of few-shot episodes | Labeled support set |
| DnD | Hypernetwork | LoRA adapters | LoRA checkpoints randomly paired with batches of prompts from the same dataset | Unlabeled prompts |
| T2L | Hypernetwork | LoRA adapters | Pre-trained LoRA adapters, or the downstream loss directly | Task description |
| NeuroGen | LLM-conditioned | Full networks and LoRA adapters | Trained checkpoints, then task instructions and data samples | Instruction and data samples |
| WSP | LLM-conditioned | Full networks and LoRA adapters | Nothing; the language model writes the weights and receives summary statistics | Task and architecture specification |

Three observations follow from this table.

**The training data is narrow.** Many methods learn from checkpoints collected around one trained solution of one task. Such checkpoints differ only by local variation from optimization, so a generator can score well by reproducing them.

**The targets are not comparable.** In the original papers, P-Diff generates two normalization layers of a ResNet-18 or a small ConvNet, TINA a 2-layer CNN with 5,370 parameters, and HyperTransformer the last layer of a 4-layer CNN, while RPG generates full networks and T2L and DnD generate LoRA adapters of language models. A result on one target says little about another.

**The supervision differs.** Most methods reconstruct stored weights. HyperTransformer and one variant of T2L optimize the downstream loss through the generated weights. The two are rarely compared on the same target.

Each method is therefore evaluated on its own targets, with its own data, under its own protocol. The published numbers do not tell us which method is better, or how far any of them is from training.

## 4. Where Do Current Methods Stand?

To answer this, the methods have to be run on the same targets. We built <a href="/blog/paragen-bench/">ParaGen-Bench</a> for this purpose. It contains **44,000 trained checkpoints** across **41 architectures** and **29 datasets** in seven task domains, each paired with **50 paraphrased prompts**. We evaluate eleven baselines on it under one protocol: ten trained generators and WSP.

{% include proj-carousel.html slides=page.car_paragen %}

The table below compares the trained model with the best trained generator and with WSP in each domain (average over the settings of the domain).

| Domain | Trained model | Best trained generator | WSP (GPT-6 Astra) |
|---|---|---|---|
| LoRA adaptation | 59.10 | 58.15 (LoRAGen) | 49.22 |
| Text classification | 71.30 | 70.03 (RPG) | 68.03 |
| Image classification | 70.37 | 62.33 (RPG) | 19.88 |
| Image segmentation (mIoU) | 69.79 | 45.87 (RPG) | 38.72 |
| Reinforcement learning (return) | 75.33 | 36.90 (NeuroGen) | 92.52 |

**Trained generators are close to trained models on LoRA adapters and text classification, and far from them on segmentation and reinforcement learning.** Four patterns explain the differences.

- **Target size.** On targets below 0.3M parameters most methods generate usable weights. On TinyImageNet targets with 11M to 28M parameters, RPG is the only trained generator that does.
- **Target structure.** BERT-tiny (3.2M) and MobileNetV3 (4.2M) have similar sizes, yet SANE reaches 78.12% on the first and 11.72% on the second. Depthwise convolutions and BatchNorm statistics make a target harder than its size suggests.
- **Task.** RPG retains 62.32% of the trained performance on SegFormer and 87.34% on ConvNeXt-Tiny at a similar parameter count. A small error in the weights changes many pixel labels at once, or changes which action a DQN agent ranks first.
- **Training objective.** For LoRA, reconstructing the full update &Delta;W works better than reconstructing A and B separately, and optimizing the downstream loss directly is another effective objective.

**Writing weights without a trained generator already works on small targets.** WSP exceeds the trained policies on reinforcement learning, where the targets have 0.005M to 0.01M parameters, and comes close on text classification. It falls to 19.88 on image classification.

<div class="read-more"><a class="button is-rounded is-dark" href="/blog/paragen-bench/">Read more about ParaGen-Bench</a></div>

## 5. Is the Amount of Training Data the Bottleneck?

Section 3 showed that generators are trained on few examples of weights: a few hundred checkpoints, or about a thousand tasks. Section 4 showed that LoRA adapters are the target where generation is closest to training. We therefore ask a scaling question on this target: if a generator sees far more fitted adapters, does it generate better ones?

<a href="/blog/stage/">STAGE</a> tests this. It is a conditional Flow Matching generator that takes a few support examples and outputs a LoRA adapter, with no gradient-based fitting at deployment. For image classification we fit up to **100,000 adapters per dataset&ndash;backbone pair** and train the same generator on banks of 1K, 10K, and 100K adapters, keeping the inference budget fixed.

{% include proj-carousel.html slides=page.car_stage %}

**More fitted adapters give better generated adapters.** Accuracy increases from the 1K to the 100K bank in all six dataset&ndash;backbone settings. On 14 language datasets, the largest gains appear between 200 and 1,000 adapters per dataset. The benefit varies with the task and the backbone.

This result is about scale within a dataset. It does not yet say what happens on a task outside the training set, which is the third criterion.

<div class="read-more"><a class="button is-rounded is-dark" href="/blog/stage/">Read more about STAGE</a></div>

## 6. What Has the Generator Learned?

Good accuracy on training tasks can come from two sources: the generator has learned how a task maps to weights, or it reproduces weights it has seen. Accuracy on seen tasks cannot separate the two. In <a href="/blog/lora-generation/">our analysis</a> we examine **five LoRA generation methods** at the task level and the context level against **five baselines**, and ask three questions.

**Is generation as good and cheaper on seen tasks?** Yes. Task-level generation reaches the performance of task-specific supervised fine-tuning on seen tasks, and context-level generation is comparable to context distillation, at substantially lower adaptation cost.

**Does it transfer to unseen tasks?** Only to a limited degree. Generators trained on 220 SNI tasks show limited and inconsistent gains on 36 unseen SNI tasks and 10 unseen benchmarks. The benchmark shows the same pattern with distance: DnD and T2L trained on math and code datasets match supervised fine-tuning on an unseen math dataset (SVAMP: 88.67 and 85.00 against 85.67), but on an unseen commonsense dataset (ECQA) T2L reaches 47.13 against 72.70 and DnD falls below the base model.

**Does the output depend on the condition?** It depends on the setting. When one generator is trained on four distinct tasks with small full-parameter targets, the prompt decides which model is generated: LPG reaches 74.79% with the correct prompt, 11.44% with a mismatched prompt, and 26.55% with random text. On unseen LoRA tasks we run the same comparison between matched descriptions, mismatched descriptions, and random text, and a generator does not always follow its condition. Downstream accuracy alone does not reveal this, so condition following has to be evaluated separately.

{% include proj-carousel.html slides=page.car_analysis %}

One factor does improve transfer. When the training tasks are built from combinations of the same underlying classes and the number of combinations grows, accuracy on unseen combinations rises. **Generalization improves with the density of training tasks, not only with their number.**

<div class="read-more"><a class="button is-rounded is-dark" href="/blog/lora-generation/">Read more about the analysis</a></div>

## 7. How Far Is AI from Understanding AI?

We return to the three criteria of Section 1.

- **Quality: reached for LoRA adapters on seen tasks, not for full networks.** The gap is largest for segmentation, reinforcement learning, and larger targets.
- **Cost: reached.** Training one generator on 15 LoRA datasets takes 1.3 to 4.1 GPU-hours, against 11.87 GPU-hours for training one adapter per dataset, and each further adapter costs one generation. Among generators, diffusion-based methods cost far more per generation than single-pass methods.
- **Generalization: not reached.** Transfer to unseen tasks is limited, and a generator does not always follow the condition it is given.

A generator that understood the task would produce useful weights for tasks it has not seen, and its output would change with the condition. On both tests, current generators fall short. In this sense AI is still far from understanding AI.

These answers point to the following open problems.

- **Scaling across tasks.** Larger banks help within a dataset. Whether the same holds across tasks depends on how densely the training tasks cover the task space.
- **Evaluation beyond accuracy.** A generator should be tested on whether its output changes with the condition, in addition to downstream performance.
- **Targets that are sensitive to parameter errors.** Segmentation and reinforcement learning need objectives that account for how errors in weights affect the output.
- **Language models that understand weights.** WSP trains no generator and is already the best method on small policies. How far a language model can read and write larger targets is open.

<!-- TODO(user): own observations and directions go here. -->

## Papers

<div class="series">
  <a href="/blog/paragen-bench/"><span class="step">Section 4</span><span class="name">ParaGen-Bench</span><span class="desc">A benchmark for neural network parameter generation.</span><span class="authors"><b>Chenjia Li</b>, Ruiquan Huang, Yusen Zhang, Xi Li, Jiaqi Wang</span><span class="venue">ICLR 2027</span></a>
  <a href="/blog/stage/"><span class="step">Section 5</span><span class="name">STAGE</span><span class="desc">Scaling task-specific LoRA generation from few-shot examples.</span><span class="authors">Md Sajid Ahmed*, <b>Chenjia Li</b>*, Jiaqi Wang, Ruiquan Huang</span><span class="venue">ICLR 2027</span></a>
  <a href="/blog/lora-generation/"><span class="step">Section 6</span><span class="name">LoRA Parameter Generation</span><span class="desc">What works and what comes next.</span><span class="authors"><b>Chenjia Li</b>, Zhou Yu, Yusen Zhang, Jiaqi Wang</span><span class="venue review">Under review</span></a>
</div>
<p class="series-note">* Equal contribution</p>

## Acknowledgement

Thanks to all co-authors for their contributions: <a href="https://sajidahmed12.github.io/">Md Sajid Ahmed</a>, <a href="https://jackqqwang.github.io/">Jiaqi Wang</a>, <a href="https://yuszh.com/">Yusen Zhang</a>, <a href="https://ruiquan5514.github.io/">Ruiquan Huang</a>, <a href="https://lixi1994.github.io/">Xi Li</a>, and <a href="https://www.cs.columbia.edu/~zhouyu/">Zhou Yu</a>.
