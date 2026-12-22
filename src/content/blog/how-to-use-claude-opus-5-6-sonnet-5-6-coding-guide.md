---
title: "How to Use Claude Opus 5.6 and Sonnet 5.6 for Coding"
description: "Practical guide to Claude Opus 5.6 and Sonnet 5.6: benchmarks, pricing, access steps, and tips for coding and professional work."
pubDate: 2026-12-22T16:00:00
heroImage: "https://images.unsplash.com/photo-1759661990336-51bd4b951fea?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "ai", "productivity"]
noindex: false
---

Anthropic released Claude Opus 5.6 and Claude Sonnet 5.6 on December 21, 2026. Both improve on the 5.5 models for coding, analysis, and design work while keeping the same per-token prices.

Opus 5.6 handles long-running tasks such as auditing large codebases or tracing outages. Sonnet 5.6 covers high-volume everyday work and is now the default on the free Claude plan. You can use both in the Claude apps, Claude Code, the API, and major cloud platforms.

![Multiple monitors showing code in a neon-lit developer workspace](https://images.unsplash.com/photo-1759661990336-51bd4b951fea?auto=format&fit=crop&w=800&q=80)

## Key improvements and benchmarks

Opus 5.6 scores 65 on the Artificial Analysis Intelligence Index v5.1. That puts it ahead of Claude Fable 5.2 (62) and GPT-6.3 Astra (61). On FrontierCode 2.0 at Xhigh effort it reaches 57.6 percent, up from 47.3 percent for Opus 5.5. Terminal-Bench 4.1 sits at 73.0 percent.

Sonnet 5.6 scores 59 on the same index and 52.1 percent on FrontierCode 2.0. It beats the previous Opus 5.5 on most listed coding and agentic tests while costing half as much per token. Both models show stronger vision and spatial awareness. Opus 5.6 can build simulations, read dense charts, and create 3D models by writing code.

Anthropic held back the general release of Opus 5.6 to strengthen safeguards. Certain biology, cybersecurity, cryptography, and LLM pretraining requests now redirect to earlier models.

## Pricing and availability

Opus 5.6 costs $4 per million input tokens and $20 per million output tokens. Sonnet 5.6 costs $2 and $10. These match the 5.5 prices. Fast mode for Opus 5.6 runs up to 2.5 times quicker at $8 and $40; it is available on Google Cloud now and coming to the Claude Platform.

Both models offer a 1 million token context window and 128K maximum output. Knowledge cutoff is October 2026. They are available on the Claude Platform with IDs `claude-opus-5-6` and `claude-sonnet-5-6`, plus AWS, Google Cloud, and Microsoft Foundry. In the Claude apps they appear on all paid plans. Sonnet 5.6 is the free-plan default. Enterprise users must enable them in Organization settings. Eligible paid plans receive up to 2x usage limits until January 3, 2026.

Thinking is always on. Structured outputs no longer guarantee a schema match, and thinking summaries no longer stream.

## How to start using the models

### In the Claude apps and Claude Code

1. Open claude.ai or the desktop app and sign in with a paid plan for Opus 5.6, or any account for Sonnet 5.6.
2. Start a new chat. Click the model name and select Claude Opus 5.6 or Claude Sonnet 5.6.
3. For Claude Code, update to the latest version. The new models appear as the default Opus and Sonnet options.

On free accounts Sonnet 5.6 is already selected. Paid users can switch models mid-conversation while keeping context.

### Via the API

Use the model IDs directly:

```
curl https://api.anthropic.com/v1/messages \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -d '{
    "model": "claude-opus-5-6",
    "max_tokens": 1024,
    "messages": [{"role": "user", "content": "Explain this error log."}]
  }'
```

Set effort to low, medium, high, xhigh, or max as needed. Default is medium. For cost-sensitive runs with Sonnet 5.6, try low effort; Anthropic reports it still beats Sonnet 5.5.

### On cloud platforms

On Amazon Bedrock use the cross-Region inference profiles. Opus 5.6 is available on Global, US, and AWS GovCloud profiles. Sonnet 5.6 adds India. Google Cloud and Microsoft Foundry list them in their model gardens. Follow the provider’s partner-model enablement steps if required.

If you previously used Opus 5.5 inside Google Antigravity, the same multi-model pattern still applies once the newer Claude models reach that environment. See the earlier guide on [accessing Claude Opus 5.5 in Google Antigravity](/blog/access-claude-opus-5-5-google-antigravity/).

![Code editor with project files open on a developer screen](https://images.unsplash.com/photo-1774901128281-a884cd447af5?auto=format&fit=crop&w=800&q=80)

## Practical tips for coding and professional work

Hand Opus 5.6 the full problem in one message. State the finish condition and any constraints. It can work for hours with little steering on complex jobs such as large refactors or root-cause analysis. Early tests showed it building a working browser-based virtual Linux machine in 10 minutes where Opus 5.5 stopped early.

Use Sonnet 5.6 for high-volume tasks: bug fixes, pull-request reviews, form filling, and spreadsheet audits. In one external test it found 94 percent of planted errors across 540 pages of documents, versus 65 percent for Sonnet 5.5. It also corrected 34 percent more design mismatches in app UI reviews.

For visual work, attach screenshots or diagrams. Opus 5.6 solved a 144-piece jigsaw using only mouse and keyboard in every trial; the prior model finished none. It also adapts circuit-board designs after specification changes more reliably.

Watch token use. Sonnet 5.6 can cost about 10 percent more than Sonnet 5.5 at default settings in Claude Code because it pulls additional tools to check its work. Lower the effort level when speed and cost matter more than exhaustive verification.

Both models roll out in Claude Duet, Anthropic’s proactive agent, and support the new Claude 3D Builds artifact type for creating and refining 3D models from descriptions or sketches.

## Conclusion

Claude Opus 5.6 and Sonnet 5.6 deliver measurable gains in coding and professional tasks at unchanged prices. Opus 5.6 leads several independent and Anthropic-run benchmarks while handling longer, more visual work. Sonnet 5.6 brings near-frontier capability to free users and high-volume pipelines. Start with a clear task definition, pick the model that matches the job size, and measure results on your own codebases.

## Sources

- [Introducing Claude Opus 5.6 and Claude Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) — Anthropic, December 21, 2026
- [Claude Opus 5.6 and Claude Sonnet 5.6](https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6) — Claude Changelog
- [Claude Opus 5.6 overview](https://platform.claude.com/docs/en/models/opus-5-6/overview) — Anthropic Docs
- [Introducing Claude Opus 5.6 and Claude Sonnet 5.6 on AWS](https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/) — AWS, December 21, 2026

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/xScUdrBRN5I"
    title="We Tested Opus 5.6! It’s Great, But…"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
