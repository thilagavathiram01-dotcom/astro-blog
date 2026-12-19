---
title: "How to Use Gemini Helium for Faster Coding Tasks"
description: "Step-by-step guide to Gemini Helium. Use the fast model for coding, subagents, and everyday tasks in AI Studio, Antigravity, and the Gemini app."
pubDate: 2026-12-19T14:00:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to", "developer"]
noindex: false
---

Google released Gemini Helium on December 18, 2026. The model replaces Gemini Hydrogen for high-volume workloads. It matches Hydrogen’s top intelligence score at the default thinking level while using over 40 percent fewer output tokens. Pricing stays the same: $1.50 per million input tokens and $7.50 per million output tokens. The context window is 1 million tokens.<grok type="render_inline_citation" citation_id="312" />

Helium targets everyday coding, parallel subagents, and multi-step tasks. It rolls out in the Gemini API, Google AI Studio, Google Antigravity, Gemini for business, the Gemini app, and AI Mode in Search for Pro and Ultra subscribers. Free users in the Gemini app access it through auto model selection when it fits the prompt.<grok type="render_inline_citation" citation_id="312" />

You can try it today without waiting for a separate beta.

![Developers working on laptops with code on screens](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## What Gemini Helium Improves

Helium leads its class on the Artificial Analysis Intelligence Index v5.1. It scores 55 at the xhigh thinking level, up from 50 for Hydrogen. On Zapier’s AutomationBench v1.5 it reaches 52.0 percent. Internal live coding tests show 20 to 30 percent lower estimated costs at medium thinking. Coding turns complete up to two times faster at xhigh.<grok type="render_inline_citation" citation_id="312" />

The model makes targeted edits instead of rewriting surrounding code. It cuts unrequested actions by more than half and fabricated claims nearly in half compared with Hydrogen. Developers cancel or revert its edits 40 percent less often in live tests. Repeat file reads drop by 54 percent.<grok type="render_inline_citation" citation_id="312" />

It works well as a parallel subagent. A larger model such as Gemini Neon can plan while Helium handles research, file lookups, and implementation. On Arena’s Code Arena WebDev leaderboard it climbs 56 points over Hydrogen and becomes the fastest model in the top 10.<grok type="render_inline_citation" citation_id="312" />

For long documents it jumps nearly 30 points on GraphWalks (256k–1M tokens), scoring 86.8 percent versus 58.5 percent for Hydrogen. On Agents’ Last Exam it reaches 74.3 percent, up from 67.3 percent.<grok type="render_inline_citation" citation_id="312" />

Thinking levels include minimal (API only), low, medium, high (default), and xhigh. Minimal returns for low-latency, high-volume calls. Video processing defaults to AUTO.<grok type="render_inline_citation" citation_id="317" />

## How to Try Gemini Helium in Google AI Studio

You need a Google account. Open Google AI Studio at aistudio.google.com. Select Gemini Helium from the model list. The model ID is gemini-helium.<grok type="render_inline_citation" citation_id="312" />

Start with a simple coding prompt. Ask it to fix a bug in a short function or generate a unit test. Notice the response speed and the focused edits. Switch thinking levels in the UI if available to compare latency and output length.

For multimodal tests, upload an image of a UI mockup or a PDF of requirements. Helium supports text, images, audio, and video inputs within the 1 million token window.<grok type="render_inline_citation" citation_id="313" />

The free tier supports prototyping. Paid tiers unlock higher limits and Flex or Batch pricing at half the standard rate.<grok type="render_inline_citation" citation_id="319" />

## Using Helium in Google Antigravity

Google Antigravity is the agentic coding environment. Open Antigravity and select Helium as the model for a task. It handles scoped edits, bug fixes, and UI iteration well.<grok type="render_inline_citation" citation_id="312" />

Pair it with a larger model for complex projects. Neon can coordinate while multiple Helium instances run research and file operations in parallel. Internal demos show Helium designing CAD models, planning Raspberry Pi wiring, and training a walking policy for a physical robot in one weekend.<grok type="render_inline_citation" citation_id="312" />

Grant the necessary file and tool permissions. Review the proposed edits before applying them. The model flags unverified details and reduces reverts.

## Everyday Tasks in the Gemini App

Helium is the default model for the new Gemini agent in the Gemini app. Open the app and select the Agent tab. Give it multi-step instructions such as converting a PDF portfolio into Google Slides or comparing options from emails and documents.<grok type="render_inline_citation" citation_id="312" />

It works faster on to-dos and provides better-grounded responses. Free users receive it via auto selection. Pro and Ultra subscribers get broader access, including in AI Mode in Search and select Workspace features.<grok type="render_inline_citation" citation_id="312" />

Connect Google apps for fuller results. The agent keeps work in one continuous conversation.

![Abstract visualization of AI neural networks and technology](https://images.unsplash.com/photo-1677442136019-21780ecad995?auto=format&fit=crop&w=800&q=80)

## Developer Tips for the Gemini API

Use the model ID gemini-helium in API calls. Set the thinking level explicitly for control. Minimal suits routing and high-volume classification. High or xhigh fits deeper coding and analysis.<grok type="render_inline_citation" citation_id="317" />

Enable implicit context caching for repeated long prompts. It offers a 95 percent discount on cached input tokens.<grok type="render_inline_citation" citation_id="301" />

For agent workflows, structure tool schemas clearly. Helium batches tool calls and follows instructions with fewer shortcuts than Hydrogen. On TrustyWebBench it generates more secure code from the start.<grok type="render_inline_citation" citation_id="312" />

Monitor output length. The efficiency gains come partly from fewer tokens, so prompts that demand exhaustive detail may still need higher thinking levels.

## Pricing and Limits

Standard pricing is $1.50 per million input tokens and $7.50 per million output tokens. Flex and Batch tiers are half price. Priority is higher. The free tier exists for AI Studio and API prototyping.<grok type="render_inline_citation" citation_id="312" />

Output defaults to 128K tokens synchronously, with up to 1 million via background long decode. Concurrent limits apply based on your tier.<grok type="render_inline_citation" citation_id="313" />

## Tips for Best Results

- Give clear, scoped instructions for coding tasks. Specify the files or functions to change.
- Use Helium for parallel subagent work under a coordinating model.
- Start at the default high thinking level and drop to medium or low for speed-sensitive jobs.
- Review safety-sensitive outputs. Helium strengthens safeguards against misuse while reducing refusals on benign science queries.<grok type="render_inline_citation" citation_id="312" />
- Test long-context documents early. The GraphWalks improvement helps with large codebases and reports.

Avoid vague prompts that invite unrequested rewrites. The model already prefers targeted changes.

## Conclusion

Gemini Helium delivers stronger performance than Hydrogen at the same price with lower latency and fewer tokens. It fits high-volume coding, parallel agents, and everyday multi-step tasks in AI Studio, Antigravity, and the Gemini app. Try it today for scoped edits or agent workflows and measure the speed and cost difference yourself.

For related real-time voice features, see our guide to agentic Gemini Live on Android and iOS: [/blog/agentic-gemini-live-android-ios-guide/](/blog/agentic-gemini-live-android-ios-guide/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/uuG2Jw5yYAg"
    title="Gemini Helium: All You Need to Know"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- Google Blog: Introducing Gemini Helium (December 18, 2026)
- Google DeepMind model card for Gemini Helium
- Google Cloud developer guide to Gemini Helium
- Artificial Analysis Intelligence Index and related benchmarks
- Zapier AutomationBench v1.5
