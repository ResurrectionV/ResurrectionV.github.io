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

Neural network parameter generation is a paradigm of producing the trained weights of a target network through a learned generator. It has emerged as a new direction for acquiring model parameters beyond hand-designed algorithms and backpropagation. However, the field still lacks a benchmark that enables comprehensive and standardized comparison across existing methods and provides a systematic understanding of the current state of development. To close this gap, we introduce ParaGen-Bench, the first benchmark for neural network parameter generation, covering image classification, text classification, image segmentation, reasoning, coding, multimodal understanding, and reinforcement learning. It comprises 44,000 trained checkpoints across 41 architectures and 29 datasets, each paired with 50 paraphrased prompts and structured metadata capturing training trajectories and hyperparameters. We conduct a comprehensive evaluation of ten representative methods spanning three paradigms: diffusion-based, hypernetwork-based, and large language model (LLM)-conditioned approaches. Results show that larger and more structurally complex target models exhibit greater performance gaps, parameter errors cause particularly severe downstream degradation in image segmentation and reinforcement learning, and gaps remain between generated and trained LoRA adapters across reasoning, coding, and multimodal tasks. Finally, we propose simple yet effective LLM-instructed parameter generation (LPG), a two-stage baseline that combines structure-aware weight tokenization with prompt-conditioned latent generation.

<figure class="post-fig">
  <img src="/images/blog/paragen-bench/overview.png" alt="Overview of ParaGen-Bench">
  <figcaption>Overview of our proposed benchmark ParaGen-Bench.</figcaption>
</figure>

## ParaGen-Bench

ParaGen-Bench comprises 44,000 trained checkpoints spanning 41 architectures and 29 datasets across seven task domains: image classification, text classification, image segmentation, reinforcement learning, and LoRA adaptation including mathematical reasoning, code generation, and multimodal understanding. Each checkpoint is paired with 50 paraphrased natural-language prompts and structured metadata capturing training trajectories and hyperparameters. This broad coverage enables direct comparison of different methods under the same target models and downstream evaluation.

<figure class="post-fig">
  <img src="/images/blog/paragen-bench/pipeline.png" alt="Construction pipeline of ParaGen-Bench">
  <figcaption>Overview of the construction pipeline and examples.</figcaption>
</figure>

For each architecture&ndash;dataset pair, we first initialize the corresponding metadata entry with the dataset, target architecture, and training configuration. We then train the target model to convergence and continue optimization from the converged checkpoint using a new optimizer and a learning rate selected for that pair. During collection, we record the training hyperparameters, loss and validation trajectories, downstream performance, and parameter statistics for each checkpoint. We collect 200 consecutive checkpoints for image classification, text classification, and image segmentation, and 100 checkpoints for mathematical reasoning, code generation, multimodal understanding, and reinforcement learning.

We perform quality control on both checkpoint pools and prompt annotations. We require the standard deviation of the downstream performance within each collected checkpoint pool to remain below two percentage points of the task metric. For prompts, we remove near-duplicate instructions and randomly sample 10 prompts from each architecture&ndash;dataset pair for human verification.

<figure class="post-fig narrow">
  <img src="/images/blog/paragen-bench/statistics.png" alt="Checkpoint and prompt statistics">
  <figcaption>Statistics of checkpoints and prompts across seven task domains.</figcaption>
</figure>

## Evaluated Methods

We evaluate ten recent representative parameter generation baselines, along with our proposed method LPG, and categorize them into three paradigms.

- **Diffusion-based** methods generate weights through iterative denoising, including P-Diff, RPG, D2NWG, TINA, and LoRAGen.
- **Hypernetwork-based** methods generate weights in a single forward pass, including SANE, HyperTransformer, DnD, and T2L.
- **LLM-conditioned** methods use language-model representations as conditioning inputs, represented by NeuroGen.

## Findings

**Target model size.** Performance gaps increase as target models grow larger, and architectures with mixed layer types show even larger gaps, with several examined methods reaching near-random performance. On targets below 0.3M parameters, most methods generate usable weights close to the trained models. At MobileNetV3 with 4.2M parameters, P-Diff, D2NWG, TINA, SANE, and NeuroGen collapse to near-random accuracy. On the TinyImageNet targets with 11M to 28M parameters, RPG is the only method that produces usable weights, and a large gap to the trained models remains.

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

**Task.** Compared with image classification, text classification, and LoRA adaptation, the evaluated methods produce less reliable parameters for image segmentation and reinforcement learning, where small errors in generated parameters can substantially affect pixel-level predictions or action selection. On VOC2012, every method except RPG collapses on SegFormer and FCN, and all methods fail on DeepLabV3. Generated PPO policies remain close to the trained baselines, whereas DQN shows much larger performance gaps and all methods fail to match the trained policies.

**Training objective.** Better training objectives improve LoRA generation. Reconstructing the full adaptation matrix is more effective than reconstructing the matrices A and B separately, while direct optimization of the downstream task loss provides another effective training objective. T2L reaches 57.83% on GSM8K with Llama against 59.07% trained, and LoRAGen reaches 78.27% on GSM8K with Qwen3 against 77.98% trained.

## Efficiency

<figure class="post-fig narrow">
  <img src="/images/blog/paragen-bench/efficiency.png" alt="Efficiency comparison on Qwen3-1.7B LoRA adaptation">
  <figcaption>Efficiency comparison on Qwen3-1.7B LoRA adaptation.</figcaption>
</figure>

Diffusion-based methods remain competitive in accuracy but cost far more compute per generation. TINA reaches the highest compute at 80.7K GFLOPs and the lowest throughput at 0.04 gen/s. In contrast, hypernetwork-based and LLM-conditioned methods avoid iterative denoising entirely and produce weights in a single forward pass.

## Proposed Baseline: LPG

We propose LLM-instructed parameter generation (LPG), a simple yet effective two-stage baseline. In the first stage, LPG trains a variational autoencoder over structure-aware tokenized weight sequences. In the second stage, a lightweight MLP projector is trained to map prompt embeddings extracted from a frozen LLM into the VAE latent space. LPG achieves performance comparable to existing generation methods and serves as a reference baseline for future work on ParaGen-Bench.

<figure class="post-fig narrow">
  <img src="/images/blog/paragen-bench/ablation.png" alt="Ablation study of LPG">
  <figcaption>Ablation study of our proposed LPG.</figcaption>
</figure>

Removing per-layer tokenization causes the largest drops, with MobileNetV3 on CIFAR-10 falling from 93.24% to 10.00%, confirming that preserving layer structure is critical for architectures with heterogeneous layers.

## Limitations and Future Directions

ParaGen-Bench does not include several specialized domains such as finance, law, and healthcare. We have not evaluated full-parameter generation for billion-scale models. Robustness to noisy, ambiguous, or adversarial instructions remains underexplored. Future exploration should include more domain-specific tasks, develop more effective and efficient training strategies for parameter generation, and strengthen the robustness of conditional parameter generation.

## Citation

```bibtex
@inproceedings{li2027paragenbench,
  title     = {ParaGen-Bench: A Benchmark for Neural Network Parameter Generation},
  author    = {Li, Chenjia and Huang, Ruiquan and Zhang, Yusen and Li, Xi and Wang, Jiaqi},
  booktitle = {International Conference on Learning Representations},
  year      = {2027}
}
```
