---
title: "How to Use Claude Opus 5.6 and Sonnet 5.6 for Coding"
description: "Practical guide to Claude Opus 5.6 and Sonnet 5.6: access methods, unchanged pricing, effort levels, prompting for coding and vision tasks from Anthropic's Dec 21 release."
pubDate: 2026-12-23T14:00:00
heroImage: "https://images.unsplash.com/photo-1764452008254-eed469a4fad3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "ai", "productivity"]
noindex: false
---

Anthropic released Claude Opus 5.6 and Claude Sonnet 5.6 on 21 December 2026. Both models keep the same per-token prices as their 5.5 predecessors while improving coding, vision, and spatial reasoning. Opus 5.6 scores 65 on the Artificial Analysis Intelligence Index v5.1 and 57.6% on FrontierCode 2.0 at xhigh effort. Sonnet 5.6 becomes the default on the free Claude.ai plan.

This guide shows how to access both models, set effort levels, write prompts for long coding tasks, and handle the new safeguards. All facts come from Anthropic's official announcement and system card.

![Person coding on a laptop overlooking city lights at night](https://images.unsplash.com/photo-1764452008254-eed469a4fad3?auto=format&fit=crop&w=800&q=80)

## Access Claude Opus 5.6 and Sonnet 5.6

Both models are available on Claude.ai for paid plans. Free users get Sonnet 5.6 as the new default. Open a chat and select the model from the picker. In Claude Code, use the model IDs `claude-opus-5-6` or `claude-sonnet-5-6`.

API pricing stays at $4 per million input tokens and $20 per million output tokens for Opus 5.6. Sonnet 5.6 costs $2 and $10. Cache reads are $0.20 and $0.10 respectively. Fast mode for Opus 5.6 runs up to 2.5x speed at $8 input and $40 output on Google Cloud, with Claude Platform support coming soon. Eligible paid plans receive up to 2x usage limits through 3 January 2026.

The models also appear in Claude Duet and support Claude 3D Builds for creating 3D models from descriptions. Check our earlier guide on [using Claude Opus 5.5](/blog/how-to-use-claude-opus-5-5-guide/) for baseline prompting habits that still apply.

## Set Effort Levels

Thinking stays always on. You cannot turn it off. The effort parameter controls depth. Default is medium for most users.

Start at medium for everyday coding and document work. Raise only when results need more verification or multi-step reasoning. At medium effort on FrontierCode 2.0, Opus 5.6 scores 56% versus 31% for Opus 5.5 at lower cost per rollout. Sonnet 5.6 scores 47% versus 15% for Sonnet 5.5.

| Effort | Best for | Notes |
|--------|----------|-------|
| low | Short rewrites, classification | Lowest cost |
| medium | Daily coding, analysis | Default start |
| high | Multi-file refactors | Strong quality step |
| xhigh | Peak coding benchmarks | Used in FrontierCode |
| max | Deep research tasks | Highest token use |

Test levels on your own tasks. Opus 5.6 checks its work more thoroughly, so runs can take longer than Opus 5.5.

![Abstract glitch art with digital code fragments](https://images.unsplash.com/photo-1765445665883-085301570c87?auto=format&fit=crop&w=800&q=80)

## Prompt for Coding and Vision Tasks

Hand over the full task in one message. State the finish condition. Opus 5.6 reads sources more carefully and verifies results. Give drawings, screenshots, or dense charts directly instead of describing them.

Example for a migration:

```
Update all payment endpoints to the new client library.
Done means the old library is removed, tests pass, and no regressions appear in the staging suite.
Ask only if a failure has no clear cause in the logs.
```

Remove instructions like “think step by step.” The model already decides reasoning depth. For vision work, upload the image or screenshot and ask for measurements, layout fixes, or 3D prototypes. Early tests showed Opus 5.6 completing a 144-piece jigsaw on screen in all five runs (13–17 minutes) while Opus 5.5 finished none. It also redesigned a circuit board that doubles as a motor and passed checks in three of five runs.

Sonnet 5.6 suits high-volume work. In one external test it found 94% of planted errors across 540 pages versus 65% for Sonnet 5.5. It fixed 34% more design bugs in app-to-design comparisons.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/87XY6g1I0is"
    title="Claude Opus 5.6 & Sonnet 5.6 are INSANE! Anthropic Just Took the #1 Spot! (Fully Tested)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Handle Safeguards and Availability

Anthropic delayed the general Opus 5.6 release to strengthen protections. Classifiers redirect certain biology, cryptography, cybersecurity, and a narrow slice of LLM pretraining requests to earlier models. Everyday coding and machine learning continue normally. The safeguards start conservative; false positives may drop over time.

Both models are on AWS (Bedrock), Google Cloud, and Microsoft Foundry. In the Claude apps they appear on all paid plans. Knowledge cutoff is October 2026. Context window is 1 million tokens with 128K max output for both.

## Practical Tips

- Begin at medium effort and measure cost and quality on real tasks.
- Upload images and drawings directly for spatial or front-end work.
- Place stop rules and confirmation needs in CLAUDE.md for Claude Code.
- Monitor the system card for full safety and alignment results.
- Use Sonnet 5.6 for high-volume checks and Opus 5.6 for long autonomous coding runs.
- Watch holiday 2x limits if you are on an eligible paid plan.

![The letters AI displayed on a blurred background](https://images.unsplash.com/photo-1770171323762-7b9a517a7094?auto=format&fit=crop&w=800&q=80)

## Conclusion

Claude Opus 5.6 and Sonnet 5.6 deliver stronger coding, vision, and spatial results at the same prices as the 5.5 generation. Access them through Claude.ai, Claude Code, or the API. Start at medium effort, give complete tasks with clear done criteria, and upload visual inputs directly. Sonnet 5.6 now serves free users as the default. Check Anthropic’s announcement and system card for the latest benchmark tables and safeguard details.

Sources: Anthropic announcement (21 December 2026), Claude Opus 5.6 and Sonnet 5.6 System Card, Artificial Analysis Intelligence Index, FrontierCode 2.0 results.
