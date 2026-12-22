---
title: "ParaGen-Bench: A Benchmark for Neural Network Parameter Generation"
date: 2026-12-22
permalink: /blog/paragen-bench/
blog: true
author_profile: false
read_time: false
share: false
comments: false
related: false
excerpt: "44,000 trained checkpoints, 41 architectures, 29 datasets and seven task domains for comparing parameter generation methods under one protocol."
teaser: /images/selected/paragen-bench-overview.png
---

<style>
  .post-meta { font-size: 0.9em; opacity: 0.85; margin-bottom: 0.3em; }
  .post-btn { display: inline-block; font-size: 0.85em; padding: 0.15em 0.8em; margin: 0.4em 0.4em 0.8em 0; border: 1px solid #1f6fd0; border-radius: 4px; color: #1f6fd0; text-decoration: none; }
  .post-btn:hover { background: #1f6fd0; color: #fff; text-decoration: none; }
  .post-fig { margin: 1.2em 0 1.4em 0; text-align: center; }
  .post-fig img { max-width: 100%; background: #fff; border: 1px solid rgba(128,128,128,0.3); border-radius: 6px; padding: 8px; box-sizing: border-box; }
  .post-fig.narrow img { max-width: 72%; }
  .post-fig figcaption { font-size: 0.85em; opacity: 0.85; margin-top: 0.4em; }
  .post-table { font-size: 0.9em; margin: 1em auto 1.4em auto; display: table; width: auto; }
  .post-table th, .post-table td { padding: 0.3em 0.9em; text-align: right; }
  .post-table thead, .post-table thead tr, .post-table thead th { background: transparent !important; color: inherit !important; }
  .post-table th { border-bottom: 2px solid rgba(128,128,128,0.6); }
  .post-table td { border-bottom: 1px solid rgba(128,128,128,0.25); }
  .pagination { display: none; }
  .post-table th:first-child, .post-table td:first-child { text-align: left; }
  @media (max-width: 600px) { .post-fig.narrow img { max-width: 100%; } }
</style>

<div class="post-meta"><strong>Chenjia Li</strong>, Ruiquan Huang, Yusen Zhang, Xi Li, Jiaqi Wang</div>
<div class="post-meta"><em>ICLR 2027</em></div>
<a class="post-btn" href="https://arxiv.org/abs/2612.31592">Paper</a><a class="post-btn" href="https://github.com/ResurrectionV/ParaGen-Bench">Code</a><a class="post-btn" href="https://huggingface.co/datasets/AnonymousAuthorEE33/ParaGen-Bench">Data</a>

Neural network parameter generation trains a generator that outputs the weights of a target network directly, instead of obtaining them by gradient descent. Many methods have been proposed, but each was studied on its own target architectures, tasks, conditioning inputs and evaluation protocol, so their numbers cannot be compared. ParaGen-Bench puts them on the same targets and the same downstream evaluation.

<figure class="post-fig">
  <img src="/images/blog/paragen-bench/overview.png" alt="Overview of ParaGen-Bench">
  <figcaption>Overview of ParaGen-Bench: seven task domains, 285 architecture&ndash;dataset pairs with structured metadata, 14,250 prompts and 44,000 checkpoints.</figcaption>
</figure>

## What is in the benchmark

ParaGen-Bench contains **44,000 trained checkpoints** across **41 architectures** and **29 datasets** in seven task domains: image classification, text classification, image segmentation, mathematical reasoning, code generation, multimodal understanding and reinforcement learning. Mathematical reasoning, code generation and multimodal understanding are LoRA adapters of language and vision-language models; the other four domains are full networks.

Each of the 285 architecture&ndash;dataset pairs comes with:

- a pool of checkpoints collected after the model has converged (200 for classification and segmentation, 100 for the other domains);
- metadata recording the training configuration, the loss and validation trajectories, and the downstream performance of every checkpoint;
- 50 paraphrased natural-language prompts describing the task and the target architecture, split 30 / 10 / 10 into train, validation and test.

<figure class="post-fig">
  <img src="/images/blog/paragen-bench/pipeline.png" alt="Construction pipeline of ParaGen-Bench">
  <figcaption>Construction pipeline: pick a dataset and a target architecture, fix the training configuration, record metadata while collecting checkpoints, then expand a base prompt template into a prompt set with an LLM.</figcaption>
</figure>

Two checks keep the pools usable as generation targets. Every target model is trained to convergence before collection starts, and the downstream performance inside each pool must have a standard deviation below two percentage points. Near-duplicate prompts are removed, and ten prompts per pair are checked by hand.

<figure class="post-fig narrow">
  <img src="/images/blog/paragen-bench/statistics.png" alt="Checkpoint and prompt statistics">
  <figcaption>Share of checkpoints (left) and prompts (right) in each task domain.</figcaption>
</figure>

## What we evaluated

We ran ten methods from three families, plus our own baseline:

- **Diffusion-based:** P-Diff, RPG, D2NWG, TINA, LoRAGen
- **Hypernetwork-based:** SANE, HyperTransformer, DnD, T2L
- **LLM-conditioned:** NeuroGen

Every number is a mean and standard deviation over 5 training seeds and 10 generations per seed.

## What we found

**Larger targets and mixed layer types are where methods break.** On targets below 0.3M parameters most methods generate weights close to the trained models. At MobileNetV3 (4.2M) five of the methods fall to near-random accuracy, and on TinyImageNet targets of 11M to 28M parameters only RPG still produces usable weights. Size is not the only factor: BERT-tiny (3.2M) and MobileNetV3 (4.2M) are close in size, yet SANE reaches 78.12% on the first and 11.72% on the second. MobileNetV3 mixes depthwise convolutions with BatchNorm statistics, and a generator that normalizes every value the same way does not recover them.

<table class="post-table">
  <thead><tr><th>Top-1 accuracy (%)</th><th>CIFAR-10, MobileNetV3 (4.2M)</th><th>TinyImageNet, ResNet-18 (11.3M)</th></tr></thead>
  <tbody>
    <tr><td>Trained model</td><td>94.38</td><td>49.85</td></tr>
    <tr><td>RPG</td><td>89.80</td><td>43.99</td></tr>
    <tr><td>LPG</td><td>90.32</td><td>0.50</td></tr>
    <tr><td>P-Diff</td><td>10.57</td><td>0.50</td></tr>
    <tr><td>SANE</td><td>11.72</td><td>0.50</td></tr>
  </tbody>
</table>

**Segmentation and reinforcement learning are sensitive to small weight errors.** On VOC2012 every method except RPG collapses on SegFormer and FCN, and all of them fail on DeepLabV3. RPG keeps 62.32% of the trained performance on SegFormer, against 87.34% on a classifier of similar size. In reinforcement learning, generated PPO policies stay close to the trained ones, while generated DQN policies do not match the trained policy with any method: a small error in the Q-values changes which action ranks first.

**LoRA adapters are easier to generate, and the training objective matters.** At comparable parameter counts, generated LoRA adapters come much closer to trained ones than generated full networks do. T2L reaches 57.83% on GSM8K with Llama against 59.07% trained, and LoRAGen reaches 78.27% with Qwen3 against 77.98% trained. Both avoid reconstructing the factors A and B separately: LoRAGen supervises the full update &Delta;W = BA, and T2L trains with the downstream task loss.

## Cost of generating one adapter

<figure class="post-fig narrow">
  <img src="/images/blog/paragen-bench/efficiency.png" alt="Efficiency comparison on Qwen3-1.7B LoRA adaptation">
  <figcaption>FLOPs, latency and throughput for generating one Qwen3-1.7B LoRA adapter (log scale).</figcaption>
</figure>

Diffusion-based methods are competitive in accuracy but pay for iterative denoising: TINA needs 80.7K GFLOPs per adapter and produces 0.04 adapters per second. Methods that generate in a single forward pass sit around 180 to 230 GFLOPs and 14 to 16 adapters per second.

## LPG: a simple reference baseline

We also propose **LLM-instructed parameter generation (LPG)**, a two-stage baseline. Stage 1 trains a VAE over weights that are tokenized layer by layer, with positional embeddings for layer, module, tensor and chunk. Stage 2 freezes the VAE decoder and an LLM, and trains only a small MLP that maps the LLM's embedding of the prompt into the VAE latent space.

<figure class="post-fig narrow">
  <img src="/images/blog/paragen-bench/ablation.png" alt="Ablation study of LPG">
  <figcaption>Removing per-layer tokenization, the padding mask, or the BatchNorm transform from LPG.</figcaption>
</figure>

Per-layer tokenization matters most: without it, MobileNetV3 on CIFAR-10 drops from 93.24% to 10.00%. LPG is comparable to existing methods on small and mid-sized targets, and like most of them it does not scale to the TinyImageNet and VOC2012 targets.

## Limitations

The benchmark does not cover specialized domains such as finance, law and healthcare. Full-parameter generation for billion-scale models was not evaluated. Robustness to noisy, ambiguous or adversarial prompts is not studied.

## Citation

```bibtex
@inproceedings{li2027paragenbench,
  title     = {ParaGen-Bench: A Benchmark for Neural Network Parameter Generation},
  author    = {Li, Chenjia and Huang, Ruiquan and Zhang, Yusen and Li, Xi and Wang, Jiaqi},
  booktitle = {International Conference on Learning Representations},
  year      = {2027}
}
```
