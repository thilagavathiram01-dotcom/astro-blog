---
title: "How to Use Claude Opus 5.6 and Sonnet 5.6 Guide"
description: "Practical steps for Claude Opus 5.6 and Sonnet 5.6 in the app, Claude Code, and API, with effort levels and migration tips."
pubDate: 2026-12-26T14:00:00
heroImage: "https://images.unsplash.com/photo-1515879218367-8466d910aaa4?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "ai"]
noindex: false
---

Anthropic released Claude Opus 5.6 and Claude Sonnet 5.6 on 21 December 2026. Both improve on the 5.5 models in coding and professional work while keeping the same per-token prices. Opus 5.6 handles long agentic tasks with stronger vision and spatial reasoning. Sonnet 5.6 becomes the default on the free Claude plan and suits high-volume everyday work.

This guide shows how to access both models in the Claude apps, Claude Code, and the API. It covers effort controls, migration notes, and practical tips drawn from Anthropic’s announcement and platform docs.

## What’s new in Opus 5.6 and Sonnet 5.6

Opus 5.6 works for hours on complex jobs such as codebase audits or outage tracing with less steering. It reads charts, diagrams, and 3D designs more reliably than Opus 5.5. Sonnet 5.6 improves reliability on repetitive tasks like bug fixes, report drafts, and form filling. Early testers noted clearer everyday responses.

Both models run adaptive thinking that stays on by default. Opus 5.6 and Sonnet 5.6 support effort levels that adjust reasoning depth. Prices stay flat: Opus 5.6 costs $4 per million input tokens and $20 per million output tokens; Sonnet 5.6 costs $2 and $10. Context windows reach 1 million tokens with up to 128K output tokens.

Anthropic added stronger safeguards in biology, cybersecurity, cryptography, and a narrow slice of AI research. In most cases these redirect sensitive requests to an earlier model. The company also updated Claude’s constitution.

![Developer reviewing code on dual monitors](https://images.unsplash.com/photo-1730130054404-c2bd8e7038c2?auto=format&fit=crop&w=800&q=80)

## Using the models in the Claude app

Open claude.ai or the desktop or mobile apps and sign in. Paid plans (Pro, Max, Ultra, Team) can select either model. Free accounts receive Sonnet 5.6 by default.

Click the model name near the message box to open the picker. Choose Opus 5.6 or Sonnet 5.6. You can also adjust effort from the same area or related controls. Medium is the usual starting point. Attach files, screenshots, or spreadsheets—the 1M context window handles large inputs. Describe the outcome you want, including format and success criteria, then iterate in the same conversation.

Enterprise accounts start with the models off by default. An owner enables them under Organization settings > Models. On 5 January 2027, Enterprise access updates based on existing settings unless an owner opts out earlier.

From 21 December to 3 January, eligible paid plans receive up to double usage limits for a limited holiday period.

## Setting up Claude Code

Claude Code needs version 2.1.354 or later for full Opus 5.6 support. Run `claude update` in your terminal to upgrade. On Pro, Max, Ultra, Team, and Anthropic API accounts, Opus 5.6 is the default.

Inside a session type `/model opus` to switch, or `/model` to open the picker. The picker lets you set the choice as default or for the current session only. Start a new session with `claude --model opus` or set the `ANTHROPIC_MODEL` environment variable.

Effort starts at medium. Previous effort settings from Opus 5.5 do not carry over. Use `/effort` to open a slider or set a specific level (`low`, `medium`, `high`, `xhigh`, or `max`). Shift+Up and Shift+Down also change effort in many terminals. For cost-sensitive runs on Sonnet 5.6, lower effort reduces token use while still outperforming Sonnet 5.5 on many coding tasks.

![Close-up of code on a laptop screen](https://images.unsplash.com/photo-1780253256175-ce82148d44b3?auto=format&fit=crop&w=800&q=80)

## Calling the models via the API

On the Claude Platform use model IDs `claude-opus-5-6` and `claude-sonnet-5-6`. The same IDs work on Google Cloud and Microsoft Foundry. Amazon Bedrock uses `global.anthropic.claude-opus-5-6` (and the equivalent Sonnet ID) on the runtime endpoint.

Thinking is always on. Requests that try to disable it return an error. Structured outputs no longer guarantee a schema match; check the stop reason and retry if needed. Thinking summaries no longer stream.

A minimal Messages API call looks like this:

```bash
curl https://api.anthropic.com/v1/messages \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-opus-5-6",
    "max_tokens": 1024,
    "messages": [{"role": "user", "content": "Explain the main migration steps from Opus 5.5."}]
  }'
```

Set effort through the API parameters documented for adaptive thinking. For Sonnet 5.6, low effort works well for high-volume extraction or simple rewrites. Raise effort for multi-step coding or analysis.

## Migration notes from 5.5

Changing the model ID is the primary step. Test structured-output flows because schema enforcement is no longer guaranteed. Preserve earlier messages, system prompts, and tools when editing conversation history—some edits now error by default. Review any prompts that previously disabled thinking; those calls will fail.

Anthropic published a migration guide covering breaking changes. Run existing evaluations at the new model’s default and higher effort levels before switching production traffic. Opus 5.6 often matches or exceeds Opus 5.5 quality at similar or lower cost per task on coding benchmarks when effort is tuned.

## Tips for better results

Give the model the full problem plus a way to check its own work. Attach drawings, screenshots, or spreadsheets directly instead of describing them. Opus 5.6’s vision improvements show most clearly on dense documents and spatial tasks.

Start with medium effort for most coding and analysis. Drop to low on Sonnet 5.6 for high-volume pipelines. Reserve higher effort for long agentic runs or hard multi-step problems. Because the models check work more thoroughly, some tasks take longer; set clear success criteria and time bounds in the prompt.

For visual or 3D work, Opus 5.6 can produce images and animations by writing code rather than generating pixels directly. Combine it with tools such as Blender when you need rendered output.

If you previously used Claude models through Google Antigravity or similar environments, check the current availability notes. See our earlier guide on [Access Claude Opus 5.5 in Google Antigravity](/blog/access-claude-opus-5-5-google-antigravity/) for setup patterns that still apply to model selection.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/1xAn2N198j8"
    title="Claude Opus 5.6 and Sonnet 5.6 is Here...they are better than expected"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Claude Opus 5.6 and Sonnet 5.6 deliver measurable gains in coding reliability, vision, and agentic endurance at unchanged prices. Free users gain Sonnet 5.6 as the new default. Developers can switch in the apps, Claude Code, or API with a model ID change and effort tuning. Test structured outputs and conversation editing, then pick the lowest effort that meets your quality bar. The models are available now on Anthropic’s platform, AWS, Google Cloud, and Microsoft Foundry.

## Sources

- Anthropic, “Introducing Claude Opus 5.6 and Claude Sonnet 5.6,” 21 December 2026: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
- Claude changelog, “Claude Opus 5.6 and Claude Sonnet 5.6,” 21 December 2026: https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6
- Claude Platform docs, Claude Opus 5.6 overview: https://platform.claude.com/docs/en/models/opus-5-6/overview
- Claude Platform docs, models overview and migration notes
