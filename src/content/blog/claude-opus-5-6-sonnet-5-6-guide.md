---
title: "Claude Opus 5.6 and Sonnet 5.6 Guide: Features and Tips"
description: "Claude Opus 5.6 and Sonnet 5.6 guide covering features, same pricing as 5.5, benchmarks, access steps, and practical tips for developers."
pubDate: 2026-12-28T12:00:00
heroImage: "https://images.unsplash.com/photo-1753998943619-b9cd910887e5?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai", "ai-tools", "tutorials"]
noindex: false
---

Anthropic released Claude Opus 5.6 and Claude Sonnet 5.6 on December 21, 2026. Both models improve on their 5.5 predecessors in coding, knowledge work, and vision tasks while keeping the same per-token prices.

Opus 5.6 handles long-running complex jobs with less steering. Sonnet 5.6 focuses on high-volume everyday tasks. Free users on claude.ai now get Sonnet 5.6 by default. Paid plans include both models, with holiday usage limits up to 2x through January 3.

This guide covers what changed, how the models score, pricing and access, practical steps to start using them, and tips drawn from early testing and Anthropic's materials.

## Key improvements in Opus 5.6 and Sonnet 5.6

Opus 5.6 is more conscientious. It reads sources more deeply and checks its work more carefully. Early testers at Klarna saw it outperform Opus 5.5 on nine production investigations with roughly one-third the false or unsupported claims.

Vision and spatial awareness improved substantially. Opus 5.6 builds simulations, 3D models, and visualizations better than Opus 5.5. It can create images and videos by writing the code that generates them, rather than producing them directly.

Sonnet 5.6 delivers clearer responses and higher accuracy on repetitive work. In one external test it found 94% of planted errors across 540 pages of documents, compared with 65% for Sonnet 5.5. In an internal slide-deck test it applied all 1,048 marked corrections correctly.

Both models retain a 1 million token context window and 128K maximum output. Thinking is always on. Requests that try to disable it return an error. Default effort level is medium.

## Benchmarks and performance

On Anthropic's published table, Opus 5.6 leads or ties many evaluations at its highest effort setting.

It scored 57.6% on FrontierCode 2.0 Main (Xhigh effort) versus 47.3% for Opus 5.5 and 50.2% for Fable 5.2. Sonnet 5.6 reached 52.1% on the same test. On Terminal-Bench 4.1, Opus 5.6 scored 73.0%. On the Artificial Analysis Intelligence Index v5.1 it scored 65, the highest among listed models.

Gains appear in robotics (RoboDojo Sim 82.2%), visual reasoning (BenchCAD 2.1 with tools 91.4%), and scientific research. Gemini 4 Neon still leads AutomationBench 1.5 at 71% versus Opus 5.6's 63%.

At medium effort, Opus 5.6 scored 56% on FrontierCode versus 31% for Opus 5.5 at lower cost per attempt. These figures come from Anthropic's announcement and system card.

![Multiple computer screens showing code in a neon-lit workspace](https://images.unsplash.com/photo-1759661990336-51bd4b951fea?auto=format&fit=crop&w=800&q=80)

## Pricing and availability

Prices match the 5.5 models:

- Claude Opus 5.6: $4 per million input tokens, $20 per million output tokens
- Claude Sonnet 5.6: $2 per million input tokens, $10 per million output tokens

Batch pricing is half. Fast mode for Opus 5.6 runs up to 2.5x faster at $8/$40 and is available on Google Cloud now, coming soon to the Claude Platform.

API model IDs are `claude-opus-5-6` and `claude-sonnet-5-6`. Both are available on the Claude Platform, AWS, Google Cloud, and Microsoft Foundry. In Claude apps and Claude Code they appear on paid plans. Enterprise accounts have them off by default until an owner enables them in Organization settings > Models.

Structured outputs no longer guarantee a schema match. Thinking summaries no longer stream.

Holiday usage limits for eligible Pro, Max, Ultra, Team, and seat-based Enterprise plans rise to as much as 2x from December 21 to January 3.

## How to access and start using the models

1. Open claude.ai or the Claude app. Paid users can select Opus 5.6 or Sonnet 5.6 from the model picker. Free users default to Sonnet 5.6.
2. In Claude Code, the models are available on paid plans. Update your client if needed and choose the model for the session.
3. For API access, use the model IDs above with your existing Anthropic API key. No price change requires billing updates.
4. On Google Cloud, AWS, or Microsoft Foundry, select the models in the respective model garden or endpoint configuration. Fast mode for Opus is listed on Google Cloud.
5. For Enterprise, an admin must enable the models in Organization settings before users can select them. Defaults update on January 5 unless opted out.

You can also reach the models through integrations that support the Claude Platform or the listed cloud providers.

![Close-up of a mechanical keyboard with blue backlighting in a coding setup](https://images.unsplash.com/photo-1754548930550-be9fa88874f4?auto=format&fit=crop&w=800&q=80)

## Practical tips for better results

Start with medium effort for most tasks. Anthropic reports strong gains at medium compared with higher settings on some prior models, and costs stay lower.

Give the model the full problem, including constraints, examples, and verification steps. Opus 5.6 checks its own work more thoroughly when the request is complete.

For visual or spatial tasks, include screenshots, drawings, or reference images. Opus 5.6 handles charts, diagrams, and 3D layouts better than Opus 5.5.

Use Sonnet 5.6 for high-volume review, form filling, and bug fixes. Reserve Opus 5.6 for multi-hour codebase audits, root-cause analysis, or complex simulations.

Watch for safeguards. Requests involving certain cryptography research, LLM pretraining details, or high-risk biology topics may fall back to an earlier model. The safeguards are conservative and may block some legitimate work.

If you previously used Opus 5.5 through Google Antigravity or similar tools, the same access patterns apply. See our earlier guide on [accessing Claude Opus 5.5 in Google Antigravity](/blog/access-claude-opus-5-5-google-antigravity/) for setup details that still hold.

## Safeguards and limits

Anthropic delayed the general release of Opus 5.6 to strengthen safeguards. Classifiers cover biology, cybersecurity, cryptography, and a narrow slice of LLM pretraining research. Most blocked requests fall back to an earlier model automatically in the apps. API developers can opt in to fallbacks.

The models are trained to limit knowledge of pretraining methods, architectures, and kernels so they do not advance substantially beyond Opus 5.5 in those areas.

External evaluators including the UK AI Security Institute, 10a Labs, Frontier Design Group, and METR tested the models. Full details appear in the system card.

## Conclusion

Claude Opus 5.6 and Sonnet 5.6 deliver measurable gains in coding, verification, and visual work at unchanged prices. Free users gain Sonnet 5.6 immediately. Paid users can switch to either model for complex or high-volume work.

Start with medium effort, provide complete context, and test on your own tasks. The models are available now across Anthropic's platform and major cloud providers.

## Sources

- Anthropic, Introducing Claude Opus 5.6 and Claude Sonnet 5.6, December 21, 2026: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
- Anthropic system card for Claude Opus 5.6 and Claude Sonnet 5.6
- Claude Platform model documentation for Opus 5.6 and Sonnet 5.6
- Anthropic newsroom announcement, December 21, 2026

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Z9suDSztQWM"
    title="Anthropic’s New Claude Opus 5.6 Is Actually INSANE"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
