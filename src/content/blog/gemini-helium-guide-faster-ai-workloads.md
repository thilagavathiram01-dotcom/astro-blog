---
title: "How to Use Gemini Helium for Faster AI Workloads"
description: "Gemini Helium matches Hydrogen intelligence with 40% fewer output tokens. Step-by-step guide to access it in the Gemini app, API, AI Studio, and Antigravity."
pubDate: 2026-12-20T09:00:00
heroImage: "https://images.unsplash.com/photo-1677442136019-21780ecad995?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials"]
noindex: false
---

Google released Gemini Helium on December 18, 2026. The model targets high-volume workloads, parallel subagents, and everyday tasks. It matches Gemini Hydrogen’s top intelligence score at the default thinking level while using over 40% fewer output tokens.

Helium keeps the same pricing as Hydrogen: $1.50 per million input tokens and $7.50 per million output tokens. It offers a 1 million-token context window. Developers and everyday users can switch to it today for lower latency and cost.

![Abstract digital interface representing AI model processing](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## What is Gemini Helium

Gemini Helium is Google’s latest midrange model. It builds on Gemini Hydrogen, which launched about five weeks earlier. Google dropped the generation number in the name as part of a simplified scheme for current models.

Helium scores 55 on the Artificial Analysis Intelligence Index v5.1 at its xhigh thinking level. That is five points above Hydrogen’s 50. On Zapier’s AutomationBench v1.5 it reaches 52%, ahead of Hydrogen’s 44% and some larger frontier models.

In internal live coding tests, Helium lowers estimated costs by 20% to 30% at the medium thinking level. At xhigh it completes coding turns up to two times faster. Developers cancel or revert its edits 40% less often than with Hydrogen.

The model also reintroduces a minimal thinking level for latency-sensitive work. Video processing defaults to AUTO mode. Short clips run in single-pass STATIC mode; longer videos use AGENTIC mode.

## Key improvements over Hydrogen

Helium improves coding quality, agent discipline, and multi-step execution. On Arena’s Code Arena: WebDev leaderboard it climbs 56 points over Hydrogen (1,755 vs. 1,699) and ranks as the fastest model in the top 10.

It excels as a parallel subagent. A larger model such as Gemini Neon can plan while Helium handles research, file lookups, and implementation in parallel. On SWE-sweep with the Antigravity CLI harness it scores 18.9% versus Hydrogen’s 13.5%.

For knowledge work, Helium ranks #4 overall on AA-Briefcase at xhigh (1,753 Elo). It leads on presentation and analytical tasks. On HLE-Diamond multi-domain reasoning it reaches 64.7% at xhigh, nearly six points above Hydrogen.

Long-context accuracy improves sharply. On GraphWalks at 256k–1M tokens Helium scores 86.8% versus Hydrogen’s 58.5%. Unrequested actions drop by more than half and fabricated claims fall nearly in half compared with Hydrogen.

Safety gains include roughly 3x fewer successful biological red-teaming attacks on Gray Swan’s evaluation. Prompt injection success falls to 1.3% versus 3.7% for Hydrogen on the updated Indirect Prompt Injection Benchmark 2.0.

## How to access Gemini Helium

Helium rolls out globally starting December 18, 2026.

**In the Gemini app:**
1. Open the Gemini app on web, Android, or iOS.
2. Google AI Pro and Ultra subscribers can select Helium from the model menu.
3. Free users reach it through Auto model selection when the prompt fits.
4. Helium is the default model for the new Gemini agent that keeps continuous conversations.

**For developers:**
1. Go to Google AI Studio (aistudio.google.com).
2. Create a new prompt or open an existing project.
3. Choose gemini-helium from the model dropdown. It is available on free and paid tiers.
4. Set the thinking level: minimal, low, medium, high, or xhigh.
5. For video, leave processing on AUTO or override to STATIC or AGENTIC per part.

The same model is available in the Gemini API under the ID gemini-helium and inside Google Antigravity. Enterprise users access it through Gemini for business and select Workspace features.

If you previously followed steps for Gemini Hydrogen, the switch is direct. See our earlier guide on [working with Gemini 4 models](/blog/5-developer-tips-for-working-with-gemini-4/) for complementary tips on thinking levels and tool use.

![Developer working on a laptop with code on screen](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Tips for using Helium effectively

Start with the default thinking level for most everyday tasks. Move to medium or high when you need stronger multi-step reasoning. Use xhigh for complex coding or long-document analysis where the extra time pays off in fewer reverts.

Pair Helium with a larger model for agent workflows. Let Neon or Argon handle planning while Helium runs parallel subagents for research and edits. This pattern finishes jobs faster in Antigravity.

Watch token usage. Because Helium produces over 40% fewer output tokens for the same intelligence score, high-volume batch jobs and automated workflows become cheaper immediately.

For video, rely on the new AUTO default. It avoids unnecessary agentic rounds on short clips while preserving large token savings on long recordings.

Test security-sensitive code early. Helium generates more secure code from the start on TrustyWebBench (7.5% versus 1.5% for Hydrogen), but still review outputs for production.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/MXwKRu3hSow"
    title="Gemini Helium is here with faster replies, stronger reasoning, and more help with everyday tasks"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Helium delivers stronger performance at lower latency and cost than Hydrogen. It leads its class on several intelligence and automation benchmarks while cutting output tokens sharply. The model is available now in the Gemini app, AI Studio, the API, and Antigravity.

Switch for high-volume coding, parallel agents, and everyday multi-step tasks. Monitor results on your own workloads, then adjust thinking levels as needed. Official details live on the [Google blog announcement](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) and the [developer guide](https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium).

## Sources

- Google: Introducing Gemini Helium (blog.google, December 18, 2026)
- Google Cloud: Developer's guide to Gemini Helium
- Google AI Studio: What's new in Gemini Helium
- Artificial Analysis Intelligence Index and Zapier AutomationBench results cited by Google
