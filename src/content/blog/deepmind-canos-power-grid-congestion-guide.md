---
title: "DeepMind CANOS: AI Models for Power Grid Congestion Relief"
description: "Google DeepMind's CANOS-PST and CANOS-Switch models cut power grid line overloads by up to 31% in milliseconds. See how they work and how to evaluate them."
pubDate: 2026-12-28T14:00:00
heroImage: "https://images.unsplash.com/photo-1646516447226-e2eb0e6e3f36?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai", "google", "tutorials"]
noindex: false
---

Power grids often generate enough electricity. They cannot always move it to the places that need it. Overloaded transmission lines force operators to curtail cheap generation and pay for more expensive plants closer to demand. Google DeepMind’s Energy Grids Team introduced two models, CANOS-PST and CANOS-Switch, that propose control settings for existing hardware in milliseconds.

These models do not build new lines or power plants. They use phase-shifting transformers and substation switches already on the network. On synthetic U.S.-style grids they matched or approached traditional optimizers while running two to three orders of magnitude faster.

## Why grid congestion costs so much

Congestion occurs when transmission capacity is insufficient to deliver power from generation sites to load centers. Operators respond by redispatching generation. This raises costs and can increase emissions when clean sources are curtailed.

DeepMind noted that U.S. grid congestion costs exceeded $17 billion in 2025 and European congestion management costs reached an estimated €8.9 billion in 2024. The problem grows as renewable capacity and data-center demand rise. Traditional mixed-integer optimizers can take minutes or hours for large networks, limiting the number of scenarios operators can study.

## How CANOS-PST and CANOS-Switch work

Both models take a snapshot of the grid. The snapshot includes network topology, demand, and generation. They represent the network as a graph and pair a graph neural network with an embedded differentiable power-flow solver. The solver enforces alternating-current power-balance constraints by construction, so proposed settings remain physically valid.

CANOS-PST predicts settings for phase-shifting transformers. These devices steer power from one path to another without changing generation. CANOS-Switch predicts open or closed states for switches inside substations. Changing switch positions alters network topology and redistributes flows.

The models build on earlier CANOS work that optimized generator dispatch. The new versions focus on flow control and topology rather than redispatch alone. Inference runs in milliseconds even on networks with more than a thousand substations.

![High-voltage transmission tower with multiple lines](https://images.unsplash.com/photo-1709062065426-f4e76fe32bf4?auto=format&fit=crop&w=800&q=80)

## Simulation results from DeepMind

DeepMind tested the models on synthetic datasets modeled on realistic U.S. transmission networks and on data from the ARPA-E Grid Optimization Competition. All results come from simulation, not live control rooms.

On a synthetic network with more than 1,000 substations, thousands of lines, and 29 phase-shifting transformers, CANOS-PST reduced total line overloads by 31 percent. This matched a traditional optimizer while running two to three orders of magnitude faster.

On a similar network with 15 switches, CANOS-Switch reduced overloads by 21 percent. A fast approximate solver achieved 10 percent and a slower accurate optimizer reached 20 percent. CANOS-Switch delivered its result at comparable speedups.

These figures apply to the specific synthetic cases reported. They do not automatically translate to lower electricity prices or fewer outages on every real grid. The speed advantage, however, lets planners evaluate thousands of scenarios that classical solvers cannot finish in practical time.

## Offline evaluation steps for operators and researchers

DeepMind states that the models are not yet ready for control-room use. Operators and researchers can still evaluate them offline before any live trial.

1. Collect historical snapshots of your network that include topology, demand, generation, and known congestion events.
2. Replay those snapshots through CANOS-PST or CANOS-Switch and record the proposed PST angles or switch states.
3. Run the same cases through your existing optimizer and compare overload reduction, feasibility, and solve time.
4. Define clear stopping rules: reject any proposal that violates thermal limits, voltage limits, or N-1 security criteria on a secondary power-flow check.
5. Document the evidence record—recommended settings, measured improvement, and residual risk—before considering a shadow-mode deployment.

Because the models embed a differentiable power-flow layer, proposals already satisfy basic AC physics. An independent solver still provides a useful second check.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/J6AN9KMCf0k"
    title="Google DeepMind’s New Grid AI Is WILD!"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Practical tips for developers and energy teams

Start with public ARPA-E Grid Optimization Competition datasets if you lack internal historical cases. These match the evaluation setting DeepMind used.

Track both overload reduction and wall-clock time. A 31 percent reduction that takes 200 milliseconds is usable for contingency screening; the same reduction that takes 20 minutes is not.

Keep topology changes explicit. CANOS-Switch outputs binary switch states. Log every proposed change so operators can review which lines are reconfigured.

Pair the models with existing security-constrained economic dispatch tools rather than replacing them. The fast proposals can seed the slower optimizer or filter obvious bad candidates.

For related DeepMind research access pathways, see our guide on [Access DeepMind Models for European Researchers](/blog/access-deepmind-models-european-researchers-raise/).

![Electrical substation equipment under clear sky](https://images.unsplash.com/photo-1780396140802-52309c205050?auto=format&fit=crop&w=800&q=80)

## What comes next

The models open a path to study far more congestion scenarios during planning for new renewable plants or large loads. Operators still need offline validation, protection-scheme checks, and regulatory review before any automated control. DeepMind’s results show that graph neural networks plus differentiable physics can produce valid control settings orders of magnitude faster than classical solvers on large synthetic grids.

If you work on grid planning or AI for energy systems, begin with the published simulation methodology and the official DeepMind blog. Replicate the reported speed and overload numbers on your own test cases before expanding the scope.

## Sources

- Easing power grid congestion — Google DeepMind, December 2026: https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/
- Fast, Data-driven Congestion Management using Phase-shifting Transformers (arXiv:2612.08029)
- Neural Switch Optimization in Power Grids (arXiv:2612.11860)
- ARPA-E Grid Optimization Competition datasets
