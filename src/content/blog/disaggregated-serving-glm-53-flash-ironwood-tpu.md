---
title: "Scale GLM-5.3-Flash on Ironwood TPU with Disaggregated Serving"
description: "How Google and RadixArk use disaggregated prefill/decode on Ironwood TPU with SGLang-TorchTPU to reach 45,481 tok/s/chip for hybrid MoE models."
pubDate: 2026-12-26T14:00:00
heroImage: "https://images.unsplash.com/photo-1749006590639-e749e6b7d84c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "developer", "tutorials", "google"]
noindex: false
---

Google and RadixArk published an end-to-end engineering report on serving the open GLM-5.3-Flash hybrid MoE model on Ironwood TPU. Disaggregated prefill and decode (P/D) serving reached 45,481 tokens per second per chip at 71.6 p90 interactivity on a 12-chip 1P2D layout. That is 15% to 62% higher throughput per chip than colocated TP8/EP1 across the 80–230 interactivity range, with identical accuracy.

The work uses SGLang-TorchTPU, the PyTorch-native TPU backend open-sourced in October 2026. It targets agentic coding workloads with 1-million-token context, ~97% theoretical prefix-cache hit rate, and real speculative decoding. All numbers come from 1-hour steady-state benchmarks on production-like traffic.

## Why disaggregated serving helps hybrid MoE models

GLM-5.3-Flash is a 320B-A18B hybrid decoder: 45 layers total, 34 KDA linear-attention layers, 11 DSA sparse full-attention layers, 42 FP8 MoE layers (top-8 of 288 experts plus one shared expert), and a multi-token-prediction head. Prefill is compute-heavy on the linear and sparse attention layers. Decode is bandwidth-bound on weight and KV reads.

Colocated serving forces one topology to serve both phases. Disaggregation lets prefill run pipeline-parallel (PP8) while decode runs tensor-parallel (TP8/EP1). KV cache moves between hosts over TPU Sync. The result is higher utilization on each pool and better matching of hardware to phase.

![AI microchip representing TPU hardware](https://images.unsplash.com/photo-1744640326166-433469d102f2?auto=format&fit=crop&w=800&q=80)

## Kernel heuristics that remove manual tuning

Manual kernel tuning does not scale across layouts, hybrid attention, and variable speculative depths. The team replaced hand-tuned parameters with runtime cost-model heuristics and targeted XLA/Pallas fusions.

A 4-slot VMEM MoE ring kernel keeps three upcoming FP8 experts streaming asynchronously while computing the active expert and accumulating weighted outputs on-chip. It delivered 1.8x–2.0x over the previous gmm_v2 (454 µs to 240 µs at 64 tokens). A VMEM budget heuristic (38.4 MiB usable of the 64 MiB on-chip memory) automatically selects the deepest safe ring depth by expert size and EP degree—4 slots at EP1, down to 2 at EP8—with zero manual tuning.

A cost-model-sized bounded page-table gather for DSA layers walks only the chunks actually used by each 8-token block instead of the full 64 chunks at 1M context. It is 4.3x faster on short contexts (2.13 ms to 0.49 ms per layer) and cuts expected gather cost to 0.53x versus naive unrolled.

On the decode side, batch-size changes previously injected 15–20 ms TPU idle bubbles (about 60% of all idle time). Mirroring slot metadata on CPU, sharing a single pool-level page-table cache, and fusing updates into pre-warmed compiled ops eliminated the storm. That cut p50 and p90 TTFT by nearly 38% and raised end-to-end interactivity by 14% on 1P2D at concurrency 112.

## Prefill topology: why PP8 wins

On a single 4-chip Ironwood host (8 TensorCores), pipeline parallelism (PP8, TP1/EP1 per stage) dominates prefill once demand exceeds ~300K tok/s. It keeps all stages busy, eliminates per-layer all-reduces and MoE all-to-alls, and reaches a 48K uncached tok/s ceiling versus 16K for TP8/EP8.

Asynchronous buffered point-to-point hand-off replaces lockstep collective-permute. Each stage forwards activations as soon as it finishes and waits only on its upstream neighbor. This raised raw uncached prefill by 4.1–7.4% and cut p90 TTFT by 13.9–14.5%. Raising async batch depth to 4 added another 1.9% throughput and 8.6% lower p90 TTFT at zero extra HBM.

Chunk size stays at 4096 tokens; 8192 either OOMs on the final stage or forces a 20% HBM KV reduction that collapses throughput. Prefix caching with 400 HBM KDA slots plus write-through host HiCache expands capacity to ~40M tokens in host RAM and lifts sustainable single-host PP8 from ~300K to 545–603K total tok/s.

## Decode topology: TP8/EP1 + 8-way DCP

Decode is 74–80% weight-read bound below batch 96. Under TP8 all eight TensorCores read their 1/8 share of weights and KV in parallel, delivering 8x aggregate HBM bandwidth per user (2.4–3.1 ms median ITL at high interactivity).

Attention data-parallelism does not pay off on 1M-context agentic workloads. Replicating attention weights adds 3.73–8.70 GiB of extra HBM reads per core every step. That cost is amortized only once live batch size exceeds ~96–128 requests per worker—rare for high-interactivity agentic traffic. TP8/EP1 plus 8-way data-context parallelism therefore dominates.

## Capacity-matched P/D ratios and the cache-split tax

Optimal prefill-to-decode ratios follow a simple capacity-matching rule: 1P ceiling divided by 1D throughput. The headline 1P2D (one PP8 prefill host + two TP8 decode hosts, 12 chips) hits 45,481 tok/s/chip at 71.6 p90 interactivity. Other points include 1P3D at higher interactivity and 2P5D for mid-range targets.

Scaling past a single prefill host on 1M-context agentic workloads incurs a ~20% cache-split tax. Independent PP8 replicas keep separate prefix caches; the same long prompt can be stored twice. Routing policy alone cannot close the gap. The practical production building block remains single-host PP8 prefill paired with single-host TP8/EP1 decode, scaled horizontally by independent replicas matched to the interactivity target.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/qJxtD9EdqeU"
    title="LLM serving with SGLang TPU"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Practical takeaways for developers

If you are already running PyTorch on TPU via TorchTPU (see our earlier guide [How to Run PyTorch on Google TPUs with TorchTPU](/blog/run-pytorch-on-tpu-with-torchtpu/)), SGLang-TorchTPU adds production serving features: OpenAI-compatible API, continuous batching, prefix caching for hybrid models, KV offload to host memory, and disaggregated P/D over TPU Sync.

Start with single-host PP8 for prefill and TP8/EP1 for decode. Measure your real prefix-cache hit rate and interactivity target, then size the P/D ratio by the capacity-matching rule. Expect the largest gains on long-context agentic workloads where prefill and decode have different bottlenecks. For shorter contexts or lower hit rates the advantage shrinks.

Kernel heuristics and the async pipeline hand-off are already in the open-source stack. The engineering post also lists configurations that failed (equalized layer partitioning, larger chunks, aggressive hybrid checkpointing) so you can avoid them.

## Sources

- Google Developers Blog: Disaggregated Serving for Hybrid MoE Models (22 Dec 2026)
- LMSYS: SGLang-TorchTPU announcement (20 Oct 2026)
- Hugging Face model card for zai-org/GLM-5.3-Flash
- GitHub: sgl-project/sglang-torchtpu
