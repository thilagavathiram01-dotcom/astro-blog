---
title: "How to Prompt Claude Opus 5.6 for Coding & Visual Tasks"
description: "Official prompting patterns for Claude Opus 5.6: full tasks with verification, effort calibration, drawings/screenshots, and self-check rules for coding and visual work."
pubDate: 2026-12-24T14:00:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "developer", "ai"]
noindex: false
---

Claude Opus 5.6 launched on 21 December 2026 with the same $4/$20 per million token pricing as Opus 5.5, a 1M-token context window, and 128K max output. Adaptive thinking is always on; the default effort level is medium. The model is stronger on coding, vision, and spatial reasoning than its predecessor, which changes how you should prompt it.<grok type="render_inline_citation" citation_id="183" />

If you already have working Opus 5.5 prompts, keep them and adjust only where you notice the behaviors described below. Anthropic’s official prompting guide for the API recommends this approach. Claude Code builds its own requests, so the patterns here apply mainly to direct API or careful system-prompt work.<grok type="render_inline_citation" citation_id="194" />

For context on earlier models, see our guide on [prompting Claude Opus 5.5](/blog/how-to-prompt-claude-opus-5-5-guide/).

![Developer working at a multi-monitor coding setup](https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=800&q=80)

## Start with the full job and a way to check it

Opus 5.6 works best when you hand over the complete task and give it clear success criteria instead of a rigid list of steps. It reads sources more carefully and checks its own work more often than Opus 5.5. Early tests showed it building a working browser-based virtual Linux desktop in three of five 10-minute attempts where Opus 5.5 refused, and finishing a 144-piece on-screen jigsaw that its predecessor never completed.<grok type="render_inline_citation" citation_id="183" />

A practical pattern is: state the outcome, name one invariant that must stay true, describe the evidence you want back, and set a stopping condition. For coding, attach the relevant files or a short description of the current behavior, then ask for a working change plus a quick self-check. For visual work, attach the sketch, screenshot, or drawing directly rather than describing it. In one construction-drawing test, the model extracted 31 quantities correctly across five runs when given the actual drawings.<grok type="render_inline_citation" citation_id="180" />

Set `max_tokens` to 128000 for longer agentic coding runs and stream the response. Thinking tokens count against that limit even if you do not display them, so a lower ceiling can cut the turn short.<grok type="render_inline_citation" citation_id="194" />

## Calibrate effort and control extra checking

Effort is the main dial. Start at medium (the default) and test low on tasks you can verify quickly. The same effort label does not produce the same amount of thinking as it did on Opus 5.5, so re-run a small sweep on your own evals. Higher settings (xhigh or max) are useful for the hardest coding or spatial work, but they increase tokens and latency.<grok type="render_inline_citation" citation_id="194" />

Because the model runs more checks by default, long tasks can take longer. Anthropic suggests adding targeted rules to a project-level `CLAUDE.md` (or the equivalent system prompt) such as:

- Run the tests for what you changed, once.
- Run the full suite once at the end.
- Do not re-run checks that already passed.

For slow commands, a mid-conversation system reminder that tells the model to parallelize independent parts of a test suite can cut average time by roughly 15 percent in Anthropic’s testing while preserving the checks themselves. Use the 1-hour prompt cache when commands routinely exceed the default 5-minute cache window; this reduced cost 20–25 percent on long-command tasks in their measurements.<grok type="render_inline_citation" citation_id="194" />

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/xScUdrBRN5I"
    title="We Tested Opus 5.6! It’s Great, But…"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Progress updates, research focus, and visual polish

In agentic coding the model sometimes starts tool calls before stating a plan. Adding a short instruction to the system prompt—“Before you start, tell the user in a sentence or two what you plan to do. While you work, give a short update alongside your next tool call whenever you start a major new part…”—made it reliably share the plan first, at roughly 10 percent more output tokens.<grok type="render_inline_citation" citation_id="194" />

On non-coding research or document tasks it can read more than needed. A focused-research instruction that keeps tool outputs small and narrows searches reduced unnecessary reading and cut cost 10–33 percent in Anthropic’s tests (quality impact was small and task-dependent). Do not use that instruction for coding work.<grok type="render_inline_citation" citation_id="194" />

Vision and spatial awareness improved enough that the model is useful for front-end work, dense charts, 3D Builds artifacts, and computer-use tasks. Attach the reference image, drawing, or screenshot. For polished visual output (web pages, illustrations, 3D scenes) you can add a brief request for higher visual quality; the model generates these by writing code rather than calling a separate image model. Early computer-use comparisons showed it finishing jigsaw and 3D animation tasks that Opus 5.5 left incomplete.<grok type="render_inline_citation" citation_id="183" />

![Close-up of code on a laptop screen](https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=800&q=80)

## Practical tips and when to stay with earlier prompts

- Keep existing Opus 5.5 prompts until a specific failure appears; then apply only the matching pattern from the official guide.
- For written work that must be complete (legal review, detailed reports), add the “never leave points out” instruction; expect 25–35 percent longer responses and higher cost.
- Strict word or character limits need an explicit “aim for about 70 percent” reminder because the model tends to run slightly long.
- Change system prompts only in new conversations. Editing mid-conversation can fail the prefix check and return a 400 error.
- Safeguard refusals (biology, certain cybersecurity, narrow AI-research, cryptography) are conservative; the model may redirect or refuse. Handle `stop_reason: "refusal"` in your application and do not try to override high-risk categories.

Opus 5.6 scores 65 on the Artificial Analysis Intelligence Index v5.1 and 57.6 percent on FrontierCode 2.0 at xhigh effort. Sonnet 5.6 is now the free-plan default and is priced at half the token cost for everyday work.<grok type="render_inline_citation" citation_id="183" />

## Sources

- Anthropic announcement: Introducing Claude Opus 5.6 and Claude Sonnet 5.6 (21 December 2026)
- Claude Platform docs: Prompting Claude Opus 5.6
- Claude Platform model overview for Opus 5.6 (pricing, context, effort)
- Early practical notes from Anthropic’s own testing summaries on vision and self-checking behavior

These patterns come directly from Anthropic’s documentation and announcement. Test them on your own tasks and adjust effort and verification rules to match the cost and quality you need.