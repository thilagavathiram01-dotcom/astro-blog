---
title: "How to Get Better Results from Claude Opus 5.6"
description: "Practical tips from Anthropic on prompting Claude Opus 5.6 for better coding, vision, and agentic results without extra cost."
pubDate: 2026-12-27T15:41:00Z
heroImage: "https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials"]
noindex: false
---

Claude Opus 5.6 arrived on December 21, 2026, with the same price as Opus 5.5 but stronger results on coding, vision, and checking its own work. Many people still use the old prompting habits and leave performance on the table.

This guide pulls the practical changes from Anthropic’s own posts and docs so you get clearer outputs on the first try.

## What is actually better in Opus 5.6

Anthropic’s launch post shows Opus 5.6 scoring higher than Opus 5.5 on FrontierCode 2.0 (57.6% vs 47.3% at high effort), Terminal-Bench 4.1, and visual tasks. It reads drawings and screenshots more accurately and builds better simulations and 3D scenes by writing code.

It also checks its work more often. That raises quality but can make short tasks slower if you do not set limits. Thinking stays on at all times; requests that turn it off return an error.

If you already have a working prompt for Opus 5.5, keep it and change only the parts that hit a new behavior. Start there.

![Programmer working at a multi-monitor desk](https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=800&q=80)

## Give the goal and a score, not the steps

The biggest shift is moving from step lists to outcomes. Anthropic’s Addy Osmani guide says to describe a good result, how it will be judged, and a time limit, then leave the method open.

Example for a slow library: “Converting long documents is slow. Measure it first, then fix the biggest cause. Keep a change only if it is clearly faster and every test still passes. Show the times before and after.”

In their tests, Opus 5.6 found the main bottleneck in all five runs while Opus 5.5 found it in two. Specifying every intermediate step would have blocked the model from inventing a better approach, such as training a small network while building a chess engine.

Do the same on smaller tasks. Name the target number, the test that must pass, or the visual match you want. The model fills in the rest.

## Show the picture instead of describing it

Vision improved enough that attaching the actual file beats a long description. Give Opus 5.6 the sketch, screenshot, scanned form, or set of drawings.

In one test, 12 pages of building repair drawings produced a single interactive bid page with all 31 checked quantities and openings correct in five out of five runs. The prompt also asked it to report mismatches between the drawings. That extra line surfaces inconsistencies you might miss.

For UI work, drop the screenshot of the current screen and the design mock next to the code. The model spots pixel-level differences more reliably than Opus 5.5.

![Laptop displaying code on a desk](https://images.unsplash.com/photo-1756946565798-382eb6bfeda2?auto=format&fit=crop&w=800&q=80)

## Limit the extra checking

Opus 5.6 runs more tests and reviews by default. On long jobs this helps. On quick fixes it wastes time and tokens.

Add a short rule to your CLAUDE.md or system prompt:

“Run the tests for what you changed, once. Run the full suite once at the end. Do not benchmark, compare old and new, or re-run passing tests unless I ask.”

Anthropic also tested a time target such as “Aim for about 60 minutes.” It shortened long runs, though the model sometimes stopped early. You can ask for a rough estimate first.

For slow commands, a reminder to split independent tests and run them in parallel cut average time about 15 percent in their tests while keeping the same checks.

## Start at medium effort and retest

Medium is the default and the recommended starting point. Effort levels do not map one-to-one from Opus 5.5, so the setting that worked last month may be too high or too low now.

Try low for tasks you can verify quickly. Raise to high or xhigh only when medium stalls on complex coding or long agent runs. For agentic coding on the API, set max_tokens to 128,000 and stream the response so thinking tokens do not cut the turn short.

You can also ask the model for a time estimate before it begins. That surfaces whether the job is realistic at the chosen effort.

## Plan a follow-up message

Many of the strongest results in Anthropic’s examples came after a detailed second message. The first pass builds the structure. The follow-up adds constraints, fixes mismatches, or asks for the visual polish the model skipped.

Keep the first prompt focused on the outcome and scoring method. Use the second to tighten design, add edge cases, or request “make the visuals look better” when you want more finish. The extra pass usually improves the result more than packing every detail into the opening message.

## Quick checklist

- State the finished result and how you will judge it.
- Attach the image or drawing instead of describing it.
- Cap re-testing in CLAUDE.md or the system prompt.
- Start at medium effort and measure cost and quality on your own tasks.
- Send a focused follow-up once the first version exists.
- Clean old style rules from CLAUDE.md that no longer fit the model’s writing.

For earlier Opus guidance, see our post on [effort levels with Claude Opus 5.5](/blog/how-claude-opus-5-5-effort-levels-cut-your-coding-costs/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/nBIWhEUmnzw"
    title="Opus 5.6 Is Blowing My Mind (Tested)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- Anthropic, Introducing Claude Opus 5.6 and Claude Sonnet 5.6, 21 December 2026: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
- Addy Osmani, Getting the most out of Opus 5.6, Claude.dev, 21 December 2026: https://claude.dev/blog/getting-the-most-out-of-opus-5-6/
- Anthropic, Prompting Claude Opus 5.6: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6
