---
title: "How to Prompt Claude Opus 5.6 for Better Results"
description: "Official tips to get stronger results from Claude Opus 5.6. Hand it full problems, show screenshots, and control extra testing."
pubDate: 2026-12-26T14:00:00
heroImage: "https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai", "ai-tools", "tutorials"]
noindex: false
---

Claude Opus 5.6 arrived on 21 December 2026 with the same API price as Opus 5.5 and a clearer jump in vision and thoroughness. Anthropic’s own playbook shows it reads drawings more accurately, explores new approaches without being asked, and finishes visual tasks that earlier models left incomplete. The practical difference shows up when you change how you prompt it.

This guide pulls the steps that Anthropic and its engineers recommend. You will learn how to give Opus 5.6 the full problem plus a way to score itself, when to attach screenshots instead of descriptions, and how to keep its extra checking from stretching every task.

![Laptop displaying code on a desk](https://images.unsplash.com/photo-1756946565798-382eb6bfeda2?auto=format&fit=crop&w=800&q=80)

## What changed with Opus 5.6

Opus 5.6 keeps the 1 million token context window and 128,000 token maximum output of the previous Opus. Input is still $4 per million tokens and output is $20. Adaptive thinking is always on. The default effort level is medium.

Vision improved. On twelve pages of building repair drawings, it extracted all 31 quantities, windows, and doors correctly in five of five runs. Mouse control is sharper: it completed a 144-piece on-screen puzzle five times out of five while Opus 5.5 finished none. It also adapts better when requirements change mid-task.

Those gains come with more checking. Tasks often take longer because the model verifies its work more often. The tips below help you use the strengths without letting the extra testing dominate.

## Give it the full problem and a score

The strongest results come when you describe the desired outcome and give the model a way to measure progress, then leave the steps open. Anthropic’s chess-engine test is the clearest example. Each model received one hour, no internet, and no chess software. Opus 5.6 built a basic engine quickly, then trained a small neural network on self-play games without being asked. It beat the engines from Opus 5.5 in 98 of 100 games.

The same pattern worked on a simulated container port. After roughly four hours of simulation time, Opus 5.6’s software unloaded all 360 containers. Opus 5.5’s unloaded 89. The model discovered truck routing that avoided collisions; the prompt never spelled that out.

On everyday code the approach is simple. Tell it what is slow, how you will measure it, and what must stay the same. In a Python-Markdown library test, Opus 5.6 found the largest slowdown in every run and reduced conversion of a paragraph with 1,000 links from about four seconds to 0.03 seconds. Opus 5.5 found the same bottleneck in only two of five runs.

Start with a prompt like this:

“Converting long documents with this library is slow. Find out why. Measure it first, then fix the biggest cause. Keep a change only if it is clearly faster and every test still passes. Show me the times before and after.”

Add a time target when the job is long. “Aim for about 60 minutes” can speed completion, though the model may stop early on some runs. You can also ask for a rough estimate before it starts.

## Show drawings and screenshots

Attach the image instead of describing it. Opus 5.6 reads sketches, screenshots, and multi-page drawings more reliably than Opus 5.5. In the building-repair example it produced a single interactive page with a 3D model and a bid worksheet. Clicking a line highlighted the matching part of the building. One useful line to add when you give multiple sources is: “Also tell me what in the drawings doesn’t match up.”

A whiteboard sketch of a community garden app became a clickable product with the sketch shown beside it. The prompt began: “Here’s my whiteboard sketch. Turn it into the working product, and let me see the sketch beside it.”

Computer use is available in the Claude desktop app and Claude Code. On Pro, Max, and Ultra plans you turn it on in settings. On Team and Enterprise an owner must enable it first. The stronger spatial understanding helps with precise visual steps.

![Laptop showing code next to a small toy and plants](https://images.unsplash.com/photo-1763568258449-44718bd82b70?auto=format&fit=crop&w=800&q=80)

## Control how much it tests

Opus 5.6 runs more checks by default. That improves accuracy but adds time. Anthropic suggests rules you can place in CLAUDE.md:

- Run the tests for what you changed, once.
- Run the full suite once at the end.
- Don’t benchmark, compare old and new, or re-run passing tests unless I ask.

Start at the default medium effort. Use low for quick tasks you can verify yourself. Move to high only when medium fails to find the cause. The old effort setting from Opus 5.5 does not carry over, so retest your previous choices.

Clean CLAUDE.md periodically. Old writing rules can make replies harder to read. Also clean rules the model writes for itself.

Plan a detailed second message. Some of the best outputs in Anthropic’s tests arrived after a follow-up. The first message sets the goal and score; the second adds constraints or reviews partial results.

## Which model for which job

Use Opus 5.6 when the task involves drawings, screenshots, 3D scenes, animation, or mouse control. It is also the better choice for open problems that have a clear score to beat. For everyday feature work and bug fixes, medium effort on Opus 5.6 is often enough. Sonnet 5.6 at high effort can serve as a main agent if budget is tighter, with Sonnet at medium for mechanical sub-tasks.

On the API set max_tokens to 128,000 for coding agents and stream the response. Hidden thinking counts toward the limit. Leave at least 16,000 tokens free for summarizing long chats, or 64,000 at the two highest effort levels. Do not edit earlier messages when you send thinking back; Opus 5.6 returns a 400 error.

If you are on a Pro plan, try a simple task first—such as a screenshot and one concrete request—before handing over multi-hour jobs.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/4dgCIiKzS8Q"
    title="Claude Just Revealed How They ACTUALLY Use Opus 5.6"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Practical steps to try this week

1. Open Claude or Claude Code and select Opus 5.6. Confirm the effort level is medium.
2. Pick one slow piece of code or one set of drawings you already have.
3. Write a short prompt that states the goal, how success will be measured, and any hard constraints. Attach the relevant files or screenshots.
4. Add the testing rules above to your CLAUDE.md if the task involves code.
5. Review the first result, then send a focused follow-up that points out what still needs work.

You can also compare results against the previous generation. Many teams already have access to Opus 5.5 through Google Antigravity; the same evaluation method works when you move the same prompt to Opus 5.6. See the earlier guide on [accessing Claude Opus 5.5 in Google Antigravity](/blog/access-claude-opus-5-5-google-antigravity/).

## Conclusion

Opus 5.6 rewards prompts that treat it as a capable collaborator rather than a step-by-step executor. Give it the full problem, a clear score, and the images it needs. Tell it how much testing is enough. The model will often invent intermediate approaches you did not specify, and the extra verification makes the final result more reliable—provided you keep the process bounded.

Start with one measurable task you already understand. The difference from Opus 5.5 appears quickly once the prompt style matches the model’s strengths.

## Sources

- Anthropic: Getting the most out of Opus 5.6 (claude.dev, 21 December 2026)
- Anthropic: Claude Opus 5.6 model overview (platform.claude.com)
- Anthropic: Introducing Claude Opus 5.6 and Claude Sonnet 5.6
