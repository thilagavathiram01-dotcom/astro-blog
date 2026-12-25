---
title: "How to Use Gemini Helium for Faster Coding Work"
description: "Step-by-step guide to accessing Gemini Helium in the Gemini app, AI Studio and API for faster, more efficient coding and agent tasks with fewer tokens."
pubDate: 2026-12-25T14:00:00
heroImage: "https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to"]
noindex: false
---

Google released Gemini Helium on December 18, 2026 as the faster, more efficient successor to Gemini Hydrogen. It matches Hydrogen’s top intelligence score at the default thinking level while using over 40% fewer output tokens. Developers get the same $1.50 input and $7.50 output pricing per million tokens, plus a 1 million token context window.<grok type="render_inline_citation" citation_id="56" />

The model is now the default for the new Gemini agent in the Gemini app. Free users reach it through Auto selection. Paid Google AI Pro and Ultra subscribers can pick it directly and use it in AI Mode in Search.<grok type="render_inline_citation" citation_id="56" />

This guide shows how to access Helium today and apply it to coding work.

## What Gemini Helium Changes

Helium targets high-volume workloads, parallel subagents, and complex everyday tasks. At its default thinking setting it matches Hydrogen’s best intelligence score while cutting output tokens by more than 40%. Internal live coding tests showed 20–30% lower estimated costs at medium thinking and coding turns completing up to twice as fast at the xhigh level.<grok type="render_inline_citation" citation_id="56" />

On the Artificial Analysis Intelligence Index v5.1, Helium scores 55 at xhigh versus Hydrogen’s 50. Google also reports that developers cancel or revert Helium’s code edits 40% less often than Hydrogen’s in internal evaluations.<grok type="render_inline_citation" citation_id="1" />

Five thinking levels are available: minimal, low, medium, high (default), and xhigh. Minimal is back for latency-sensitive work that previously used older Flash models.

![Developer working on a laptop with code on the screen](https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=800&q=80)

## Access Helium in the Gemini App

Open the Gemini app on Android, iOS, web, or desktop. For free accounts, Auto model selection routes most queries to Helium. Paid Google AI Plus, Pro, and Ultra subscribers see Helium in the model menu and can select it explicitly.<grok type="render_inline_citation" citation_id="76" />

The new Gemini agent also defaults to Helium. Open the Agent tab from the side menu (or the home-screen prompt) to start a continuous conversation that can plan and finish multi-step tasks. Helium handles the agent’s research, file lookups, and scoped edits while larger models like Neon can coordinate bigger jobs.<grok type="render_inline_citation" citation_id="6" />

Update both the Gemini app and Google Messages if you also use connected features. Availability expands over days; if Helium does not appear, force-close the app and check again after a few hours.

## Use Helium for Coding in AI Studio and the API

Go to Google AI Studio (aistudio.google.com). Create a new prompt and select Gemini Helium from the model dropdown. The free tier includes Helium. Set the thinking level in advanced settings—start with high or medium for most coding tasks.

For the Gemini API, use the model name `gemini-helium`. Pricing stays at $1.50 per million input tokens and $7.50 per million output tokens with the 1 million token context window. Long-running outputs can use background decoding up to the full window.<grok type="render_inline_citation" citation_id="55" />

In Google Antigravity the same model is available on free and paid tiers. Pair it with Neon for larger agentic coding workflows: Neon plans, Helium executes parallel sub-tasks such as research and targeted edits.

For Android app developers integrating Gemini, see our guide on [adding Gemini Helium with Firebase AI Logic](/blog/add-gemini-helium-android-firebase-ai-logic/).

![Close-up of programming code on a computer monitor](https://images.unsplash.com/photo-1587620962725-abab7fe55159?auto=format&fit=crop&w=800&q=80)

## Practical Tips for Coding with Helium

Choose thinking levels deliberately. Use minimal or low for classification, summarization, and simple refactors where speed matters. Move to medium or high for debugging and architecture decisions. Reserve xhigh for the hardest multi-file changes when you need the extra reasoning.

Prompt for targeted edits. Helium is trained to make precise changes instead of rewriting surrounding code. State the exact files and functions you want modified and ask it to flag anything it could not verify.

Keep Gemini History enabled if you rely on context across sessions. Review Connected Apps so Helium can pull relevant data from Drive, Docs, or Calendar when a coding task depends on them.

Monitor token use. Because Helium produces fewer output tokens for the same quality at default settings, overall cost drops even at the same per-token price. Internal tests also showed fewer unrequested actions and fewer fabricated claims.

Test with your own codebase. Start with a small, well-scoped task such as adding error handling to one function. Compare the result against Hydrogen or Neon on the same prompt to confirm the speed and edit-quality gains for your stack.

## Conclusion

Gemini Helium gives developers a faster, more token-efficient model for everyday coding and agent work without raising the price. Free users reach it through Auto selection; paid subscribers and API users can select it directly. Pair it with the new Gemini agent or with larger models like Neon for multi-step projects.

Check the Gemini app or AI Studio today to confirm Helium is available on your account. Start with medium or high thinking on a real coding task and measure the difference in response time and edit precision.

## Sources

- [Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) — Google Blog, December 18, 2026
- [Gemini Helium Model Card](https://deepmind.google/models/model-cards/gemini-helium/) — Google DeepMind
- [How Google got Gemini back to the frontier](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/) — Google Blog, December 22, 2026
- [Google announces ‘Gemini Helium’ to replace one-month-old Hydrogen](https://9to5google.com/2026/12/18/gemini-helium/) — 9to5Google
- Official Google Gemini video: Gemini Helium is here (YouTube)

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/MXwKRu3hSow"
    title="Gemini Helium is here with faster replies, stronger reasoning, and more help with everyday tasks"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
