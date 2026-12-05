---
title: "How Commitment Tuning Trains Reasoning Models Without Rationales"
description: "Google's commitment tuning and GARL let models learn step-by-step reasoning from question-answer pairs alone. Escape cold start without annotated traces."
pubDate: 2026-12-05T18:30:00
heroImage: "https://images.unsplash.com/photo-1674027444485-cec3da58eef4?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai", "tutorials", "developer", "google"]
noindex: false
---

Training a reasoning model usually needs two stages. First, supervised fine-tuning on carefully written step-by-step traces teaches the model the format. Then reinforcement learning from verifiable rewards improves accuracy. That recipe works, but it fails when clean reasoning traces do not exist or when the model almost never gets the answer right at the start.

Google Research published commitment tuning on 4 December 2026. The method uses a single parameter called commitment. It lets a model learn complex reasoning from question-answer pairs alone. No annotated rationales are required. The resulting algorithm, Gradient-Amplified RL (GARL), escapes the cold-start problem that stops ordinary reinforcement learning.

## What Commitment Tuning Solves

Standard post-training leaves three open questions. Why does reinforcement learning from verifiable rewards stall without a supervised warmup? What does the supervised stage contribute that reinforcement learning cannot? Why must the stages run in that order?

The deeper problem is data. In robotics, science, or agent workflows the reasoning trace is often not natural language. Annotating waypoints, UI clicks, or chemical bond sequences is expensive or impossible. When traces exist but contain noise, supervised fine-tuning fits the noise. Commitment tuning removes the need for those traces while still providing a controllable trade-off between speed and robustness.

The approach builds on the Tsallis q-logarithm. The loss family J_Q is indexed by a scalar commitment parameter q between 0 and 1. At q = 0 the loss is ordinary reinforcement learning from verifiable rewards. At q = 1 it becomes the log-likelihood of the correct answer with the reasoning trace treated as a latent variable. Every point on the continuum shares the same gradient direction. What changes is a per-example scaling factor that amplifies the gradient of currently unlikely correct answers.

![Abstract visualization of a neural network structure](https://images.unsplash.com/photo-1555949963-aa79dcee981c?auto=format&fit=crop&w=800&q=80)

## How the Commitment Parameter Works

Commitment acts as training-time counterpart to inference temperature. High commitment pulls hard on supervisory signals the model does not yet produce. Low commitment filters noise.

On a hard FinQA example the model has never answered correctly, its success probability is near zero. An ordinary gradient step barely moves it. At high commitment the per-instance factor scales that example’s gradient up sharply. At a success probability of 10^{-9}, q = 1 amplifies the gradient roughly one billion-fold relative to plain reinforcement learning. At q = 0.75 the amplification is about 5.6 million-fold. A global learning rate cannot reproduce this effect because it scales every example together.

The theoretical analysis shows why the usual order of stages exists. High commitment escapes cold start quickly; escape time grows only logarithmically as initial success probability falls. Low commitment is noise-robust but its escape time grows at least as the inverse of the initial success probability, so a cold model barely moves. Running the stages in reverse leaves the model stuck then exposed to noise.

GARL samples reasoning traces from the model itself and amplifies the reinforcement-learning gradient by the per-example factor. At q = 1 this is effectively supervised fine-tuning on the model’s own sampled traces, weighted by how likely they are to lead to the correct answer. As q decreases, GARL moves continuously toward ordinary reinforcement learning. At q = 0 it reduces to the VeriFree algorithm.

## Experimental Results

Google tested the method on three text question-answering benchmarks: FinQA, HotPotQA, and MuSiQue. Models were Qwen 3 0.6B, Qwen 3 8B, and Gemma 4 E4B. Training used only question-answer pairs. No task prompts and no annotated rationales were provided.

Plain Group Relative Policy Optimization (GRPO) without prompts scored zero on all three benchmarks for all three models. The models never escaped cold start. GARL escaped once commitment was high enough. For Qwen 3 0.6B the threshold was q ≥ 0.75. For Qwen 3 8B it was q = 0.85. Gemma 4 E4B escaped at q = 0.5 on FinQA and HotPotQA and required q = 0.75 on MuSiQue. The sharp transition matches the predicted phase transition for a fixed training budget.

Against a stronger baseline—prompted, reward-shaped GRPO—GARL led on majority-vote@16 by 1.5 to 2.0 points on the smallest model, 3.7 to 6.9 points on the 8B model, and 2.8 to 29.7 points on Gemma 4 E4B. Pass@16 results followed the same pattern.

Noise resistance was also measured. With 20 percent of FinQA training labels replaced by answers from other questions, pure supervised fine-tuning (q = 1) lost up to 29 percent relative accuracy on Qwen 3 0.6B. At q = 0.75 the drop was at most 3 percent on any metric. Intermediate commitment therefore keeps most of the cold-start escape while remaining far more robust than pure maximum-likelihood training.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/-2716mrUx0I"
    title="How to train an LLM"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Practical Steps for Developers

1. Collect clean question-answer pairs for your domain. Correct final answers are required; step-by-step traces are not.
2. Choose an open base model that already shows some latent reasoning ability. The experiments used Qwen 3 and Gemma 4.
3. Implement the GARL estimator or the related Posterior-Attenuated Fine-Tuning variant. The paper provides the loss family and gradient formulas.
4. Sweep the commitment parameter. Start near 0.75 for small models and test both higher and lower values. Monitor both accuracy and sensitivity to deliberately corrupted labels.
5. Sample multiple reasoning traces per example during training. The amplification is applied after sampling, so diversity in the sampled traces helps.
6. Evaluate with majority vote or pass@k rather than single-sample greedy decoding. The published gains appear most clearly under these metrics.
7. If your domain has natural-language traces available, you can still use them. The method does not forbid them; it simply no longer requires them.

![Data scientist working at a multi-monitor workstation](https://images.unsplash.com/photo-1620712943543-bcc4688e7485?auto=format&fit=crop&w=800&q=80)

## Tips and Limitations

High commitment escapes cold start fast but memorizes noise. Keep a clean validation set and watch for sudden accuracy drops when you increase q. Intermediate values (around 0.75 in the reported experiments) often give the best practical trade-off.

The published experiments are limited to text question-answering. The authors designed the method for harder domains—robotics, cross-modal control, and scientific reasoning—where natural-language traces are scarce. Those domains remain untested in the paper.

Because the per-example amplification can be extreme, monitor gradient norms and consider clipping or adaptive optimizers. Adam is already compatible; the amplification appears as a straight line of slope −q on log-log plots of relative gradient magnitude.

If you already have a working supervised warmup pipeline, commitment tuning can still simplify the second stage or replace the warmup entirely when annotation cost is high.

For related work on deploying Gemini models in production applications, see our guide to [adding Gemini to Android apps with Firebase AI Logic](/blog/add-gemini-4-argon-android-firebase-ai-logic/).

## Conclusion

Commitment tuning collapses the traditional two-stage post-training pipeline into a single continuum controlled by one parameter. GARL lets models learn step-by-step reasoning from question-answer pairs alone and escapes the cold-start regime that stops ordinary reinforcement learning. Intermediate commitment values provide most of the speed while remaining far more resistant to noisy labels than pure supervised fine-tuning.

The method does not replace careful data curation or evaluation. It does remove one of the most expensive prerequisites for training reasoning models in domains where step-by-step annotations are hard to obtain. Developers who already collect correct final answers can now experiment with single-stage training instead of waiting for annotated traces.

## Sources

- Google Research blog: [Commitment tuning: Training reasoning models without annotated rationales](https://research.google/blog/commitment-tuning-training-reasoning-models-without-annotated-rationales/) (4 December 2026)
- arXiv paper: [https://arxiv.org/abs/2604.25907](https://arxiv.org/abs/2604.25907)
