---
title: "How to Use Gemini Helium for Faster AI Work"
description: "Step-by-step guide to Gemini Helium in AI Studio, the API, and Gemini app. Match Hydrogen intelligence with 40% fewer output tokens."
pubDate: 2026-12-29T14:00:00
heroImage: "https://images.unsplash.com/photo-1664313785926-5175e9fc3582?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to", "developer", "ai"]
noindex: false
---

Google released Gemini Helium on December 18, 2026 as a faster, more efficient model for high-volume workloads. It matches Gemini Hydrogen’s top intelligence score at the default thinking level while using over 40% fewer output tokens.

Helium is available today in the Gemini API, Google AI Studio, Google Antigravity, the Gemini app, and for Google AI Pro and Ultra subscribers in AI Mode in Search. Pricing stays the same as Hydrogen: $1.50 per million input tokens and $7.50 per million output tokens, with a 1 million-token context window.

This guide shows how to access and use it for coding, agent tasks, and everyday help.

## What Gemini Helium improves

Helium leads its class on the Artificial Analysis Intelligence Index v5.1 with a score of 55 at the xhigh thinking level (up from 50 for Hydrogen). In Google’s internal live coding tests it lowers estimated costs by 20–30% at medium thinking and finishes coding turns up to twice as fast at xhigh.

It also reduces developer cancellations or reverts by 40% and cuts unrequested actions and fabricated claims roughly in half compared with Hydrogen. On Arena’s Code Arena: WebDev it scores 1,755 versus Hydrogen’s 1,699 and is the fastest model in the top 10.

For multi-step work it reaches 74.3% on Agents’ Last Exam (up from 67.3% for Hydrogen) and scores 52.0% on Zapier’s AutomationBench v1.5. Long-context accuracy jumps nearly 30 points on GraphWalks (86.8% vs 58.5%).

Helium is designed to run as a parallel subagent under larger models such as Gemini Neon or Carbon for research, file lookups, and scoped implementation while the lead model handles planning.

![Laptop showing code in a developer workspace](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## Access Helium in Google AI Studio

Google AI Studio is the fastest way to test prompts and thinking levels.

1. Go to aistudio.google.com and sign in.
2. Create a new prompt.
3. Open the model picker and select Gemini Helium (model ID: gemini-helium).
4. Choose a thinking level: minimal (API-focused low-latency), low, medium, high (default), or xhigh.
5. Upload documents, images, or video and run your prompt.

The studio shows token counts and lets you adjust settings before moving to code. Helium is available on both free and paid tiers.

## Use Helium in the Gemini app

Everyday users can try Helium without an API key. Free accounts route many multi-step queries and the new Gemini agent to Helium automatically via Auto model selection.

Google AI Pro and Ultra subscribers can pick Helium directly from the model menu in the Gemini app on web, Android, and iOS. Helium is the default model for the new proactive Gemini agent that launched earlier in December, so continuous conversations, email catch-ups, and multi-step errands now run on it.

In AI Mode in Google Search, Pro and Ultra users also get Helium for deeper queries.

## Call Helium from the Gemini API

For production apps, use the model ID `gemini-helium` with the Google Gen AI SDK or REST.

Python example with the Interactions API:

```python
from google import genai

client = genai.Client(api_key="YOUR_API_KEY")

interaction = client.interactions.create(
    model="gemini-helium",
    input="Summarize this document and list three action items."
)
print(interaction.output_text)
```

The same model works with `generateContent`, structured outputs, function calling, code execution, and Google Search grounding. Set thinking level in the generation config when you need finer control. Video processing defaults to “auto,” routing short clips statically and longer ones agentically.

Official docs and the Gemini API cookbook list Helium as the default for many quickstarts.

## Practical tips for better results

Start with the default high thinking level for most tasks. Drop to minimal or low only for high-volume, latency-sensitive routing. Move to xhigh when you need stronger multi-step reasoning or harder coding.

Pair Helium with a larger model for complex projects. Let Neon or Carbon plan and coordinate, then dispatch parallel Helium subagents for research, lookups, and scoped edits. This pattern appears in Google’s own demos, including a swarm of 25 Helium testers hunting bugs in a 3D game.

Give the model clear success criteria and a verification path. Point it at tests, logs, or screenshot loops so it can iterate instead of guessing. Helium already cuts unrequested rewrites and fabricated claims, but explicit checks improve reliability further.

For cybersecurity work, approved Fairwind Program accounts can use Helium for cyber on high-volume defensive tasks such as patch generation and web penetration testing. It complements frontier models like Neon for cyber and Titanium.

![Close-up of programming code on a screen](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Helium in the Gemini agent and everyday use

Because Helium is the default for the new Gemini agent, multi-step personal tasks now finish faster and with fewer tokens. Examples from Google’s launch include converting a PDF portfolio into an editable Slides deck, gathering pet insurance quotes from Gmail, or building an interactive 3D holiday tree customizer in Canvas.

In the app you can ask Helium to turn messy notes into talking points, compare options for a decision, or handle a sequence of tool calls without constant prompting. Responses are described as faster and better grounded than earlier lightweight models.

If you are already using Gemini 4 models for Android development, Helium slots into the same Firebase AI Logic flows. See the existing guide on [adding Gemini Helium with Firebase AI Logic](/blog/add-gemini-helium-android-firebase-ai-logic/) for the mobile integration steps.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/MXwKRu3hSow"
    title="Gemini Helium is here with faster replies, stronger reasoning, and more help with everyday tasks"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Safety and limits

Helium builds on Google’s Gemini safety and security stack. On Gray Swan’s biological red-teaming evaluation it cut successful attacks by roughly 3x versus Hydrogen while reducing refusals on benign graduate-level science queries (3.9% vs 6.3%). It also shows low misaligned-action rates in agent runs (under 1 in 1,000) and fewer coding shortcuts (1.2% vs 3.2% for Hydrogen).

It remains a frontier model subject to Google’s abuse monitoring and usage policies. For high-stakes work, keep human review on outputs that involve code changes, financial decisions, or security actions.

## Conclusion

Gemini Helium gives developers and everyday users a practical upgrade: Hydrogen-level intelligence at lower token cost and higher speed. Start in AI Studio to test thinking levels, move to the API for production, or simply open the Gemini app and let Auto route multi-step tasks to it.

The model is rolling out globally across developer, enterprise, and consumer surfaces. Official pricing, specs, and the model card are available on the Google AI Studio docs and DeepMind site.

**Sources**

- [Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) — Google Blog, December 18, 2026
- Gemini Helium model card — Google DeepMind
- Google AI Studio documentation and Gemini API cookbook
- Google Gemini YouTube: Gemini Helium is here with faster replies, stronger reasoning, and more help with everyday tasks
