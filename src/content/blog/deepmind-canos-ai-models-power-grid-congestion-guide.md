---
title: "How DeepMind CANOS AI Models Ease Power Grid Congestion"
description: "Guide to Google DeepMind CANOS-PST and CANOS-Switch models that cut power grid overloads up to 31% in milliseconds on simulated networks."
pubDate: 2026-12-28T15:00:00
heroImage: "https://images.unsplash.com/photo-1646516447226-e2eb0e6e3f36?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai", "tutorials", "how-to"]
noindex: false
---

Power grids often have enough generation capacity but not enough transmission lines to move electricity where it is needed. When a line approaches its thermal limit, operators must act quickly or risk overheating and outages. Traditional fixes, such as ramping power plants up or down, cost billions each year.

Google DeepMind’s Energy Grids Team introduced two research models on 11 December 2026: CANOS-PST and CANOS-Switch. These physics-constrained machine learning systems suggest control settings for existing grid hardware in milliseconds, far faster than conventional optimizers. In simulations on synthetic networks modeled after realistic U.S. transmission grids, the models reduced total line overloads while matching or approaching the quality of slower tools.

This guide explains how the models work, what the test results showed, and the steps still required before any real-world deployment.

## Why grid congestion costs so much

Congestion occurs when transmission lines cannot carry all the power that generators can produce and consumers need. A single overloaded line threatens the entire network, so operators intervene. The most common response is to adjust generation schedules: reduce output on one side of a bottleneck and increase it on the other.

DeepMind cites industry figures showing U.S. congestion costs exceeded $17 billion in 2025. European congestion management reached an estimated €8.9 billion in 2024. These costs reach consumers through higher bills or contract premiums. Existing hardware can often reroute power without generation changes, but the optimizers that calculate the best settings are too slow for day-to-day or planning use.

![High-voltage electrical substation with transformers and power lines](https://images.unsplash.com/photo-1646516447226-e2eb0e6e3f36?auto=format&fit=crop&w=800&q=80)

## What CANOS-PST and CANOS-Switch control

Both models take a snapshot of the grid—its layout, demand, and generation—and output physically valid control settings. They combine a graph neural network with an embedded differentiable power-flow solver so predictions respect alternating-current physics by construction.

CANOS-PST recommends settings for phase-shifting transformers. These devices act like valves that steer how much power flows along particular lines. On a synthetic network with more than 1,000 substations, thousands of lines, and 29 phase-shifting transformers, the model cut total line overloads by 31 percent. It matched a traditional optimizer while running two to three orders of magnitude faster.

CANOS-Switch recommends whether switches inside substations should be open or closed. Changing switch states reconfigures the network topology and sends power along different paths. On a similar synthetic network with 15 switches, the model reduced overloads by 21 percent. A fast approximate solver achieved 10 percent, and a slower accurate optimizer achieved about 20 percent. Speedups were comparable.

The models build on an earlier CANOS system that optimizes generator dispatch for lower costs. Papers are available on arXiv for both new models.

## How the models achieve millisecond speed

Conventional optimizers must solve the physics of alternating current while exploring vast combinations of equipment settings. That process scales poorly. CANOS models encode the grid as a graph of buses and lines. The neural network proposes settings, and the differentiable power-flow layer enforces physical feasibility during both training and inference.

Because the physics solver is inside the model, outputs are valid by construction. Training is unsupervised for the switch model. Inference times drop to milliseconds even on networks with more than a thousand substations. DeepMind notes that this speed lets operators evaluate thousands of scenarios that traditional tools cannot handle in practical time windows.

Tests used synthetic data modeled on U.S. transmission networks plus data from the ARPA-E Grid Optimization Competition. No live grid operations have used the models yet.

![Power lines crossing fields with distant wind turbines](https://images.unsplash.com/photo-1767080764747-7fd706303dc6?auto=format&fit=crop&w=800&q=80)

## Steps toward practical use

DeepMind positions the models first as screening tools rather than direct control-room systems. Planners can run many scenarios quickly when evaluating new solar or wind projects. A project that would otherwise be rejected for congestion reasons might become viable if phase-shifting transformers or switches can redirect flow.

Before control-room use, domain experts must perform rigorous offline testing and compare recommendations against live operations. Real control rooms coordinate multiple equipment types together; the current models handle phase-shifting transformers and switches separately. Joint coordination of additional controls is a stated next step.

Operators or researchers interested in collaboration can contact the team at canos-grid-ai@google.com. The models remain research outputs. DeepMind emphasizes that significant work remains before deployment.

## Limitations and what remains open

All published results come from synthetic networks, not operating grids. Performance on real systems with protection schemes, outages, and local rules is untested. The models do not yet jointly optimize multiple control types. DeepMind states that expert evaluation and offline testing must precede any operational integration.

These constraints do not diminish the reported speed and overload reductions in the tested conditions. They define the boundary between research and production use. Related work on weather forecasting for energy applications continues in parallel.

For developers exploring other Google AI systems, see our guide to [agentic Gemini Live on Android and iOS](/blog/agentic-gemini-live-android-ios-guide/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/J6AN9KMCf0k"
    title="Google DeepMind’s New Grid AI Is WILD!"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

CANOS-PST and CANOS-Switch demonstrate that physics-constrained machine learning can recommend settings for existing grid hardware in milliseconds. In DeepMind’s synthetic-network tests, the models reduced total line overloads by 31 percent and 21 percent respectively while matching or approaching conventional optimizers at far higher speed.

The practical path forward centers on offline screening of scenarios, expert validation, and eventual joint control of multiple equipment types. Until those steps are complete, the models remain research tools that highlight untapped capacity already present on transmission networks.

## Sources

- [Easing power grid congestion](https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/) — Google DeepMind, 11 December 2026
- [Fast, Data-driven Congestion Management using Phase-shifting Transformers](https://arxiv.org/abs/2612.08029) — arXiv preprint
- [Neural Switch Optimization in Power Grids](https://arxiv.org/abs/2612.11860) — arXiv preprint
