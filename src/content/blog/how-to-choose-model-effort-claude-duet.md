---
title: "How to Choose Model and Effort Levels in Claude Duet"
description: "Choose models and effort levels in Claude Duet Settings on Pro, Max, and Ultra plans. Match quality, speed, and usage limits for better results."
pubDate: 2026-12-26T10:00:00
heroImage: "https://images.unsplash.com/photo-1784073829327-76999d522e45?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "productivity", "ai"]
noindex: false
---

Claude Duet now lets you pick the model and effort level yourself. On December 21, 2026, Anthropic added this control to Settings for Pro, Max, and Ultra plans (and Team plans when the organization allows it). Your choice applies to chats and tasks you start. Briefs, check-ins, and scheduled tasks still use Duet’s defaults.<grok type="render_inline_citation" citation_id="602" />

Previously Duet decided both for you, often on Opus 5.5. The new option gives more control over quality versus how fast you burn usage limits. This guide shows where to change it, what the levels mean, and when to adjust them.

![Laptop showing Claude interface with model selector](https://images.unsplash.com/photo-1784073829327-76999d522e45?auto=format&fit=crop&w=800&q=80)

## Where to change the model and effort

Open the Claude Duet app or go to claude.ai/duet. Go to Settings. Look for the Model and Effort selectors. The models available depend on your plan and any organization restrictions. Claude Fable appears on Max, Ultra, and most Team Premium seats.<grok type="render_inline_citation" citation_id="613" />

On mobile, tap the model name in the message area if you are in a chat. The same controls exist. Changes take effect on the next response. You can switch mid-conversation.

Opus 5.6 and Sonnet 5.6 are rolling out in Duet. Anthropic has started defaulting some Ultra and Team accounts to Opus 5.6. Pro follows later. Your explicit choice overrides the default for the work you initiate.<grok type="render_inline_citation" citation_id="611" />

For setup basics and connectors, see the earlier guide on [how to set up and use Claude Duet](/blog/how-to-set-up-and-use-claude-duet/).

## What effort levels do

Effort controls how thoroughly Claude works through a response. Higher effort means more thinking, more tool calls, more self-checking, and longer runtimes. It also uses more of your plan’s limits. Lower effort is faster and cheaper in usage terms.<grok type="render_inline_citation" citation_id="603" />

Anthropic marks a recommended “Default” for each model. On Opus 5.6 and Sonnet 5.6 that default is Medium. The levels are:

- **Low**: Quick answers, simple edits, brainstorming. Stretches usage further. Some capability reduction on complex work.
- **Medium**: Everyday balance of quality and speed. Default on the 5.6 models. Good starting point for most chats and standard tasks.
- **High**: Stronger balance for work where mistakes are easy to miss. More checking and edge-case handling.
- **Extra high (xhigh)**: Long-running coding or agentic tasks (often over 30 minutes). Deeper reasoning than High at lower cost than Max. Available on Opus 4.7 and newer.
- **Max**: Deepest analysis for the hardest problems. Slowest and most usage-heavy. Reserve for cases that truly need it.

Thinking is always on for Opus 5.6, Sonnet 5.6, and several other recent models. You cannot turn it off. Lower effort is the way to reduce how much thinking happens on those models.<grok type="render_inline_citation" citation_id="603" />

![Code on a computer screen for agentic coding tasks](https://images.unsplash.com/photo-1753998943619-b9cd910887e5?auto=format&fit=crop&w=800&q=80)

## How to choose model versus effort

Start with the model’s Default effort. Only raise or lower after you see results on your actual tasks.

Use a larger model (Opus over Sonnet, or Fable on plans that offer it) when the problem is genuinely hard: subtle bugs, unfamiliar domains, architecture decisions, or ambiguous requirements. Larger models handle ambiguity better. If the model knows enough but did not try hard enough, raise effort instead of switching models.

Lower effort (or switch to a smaller model) when responses become verbose without better quality, or when scope expands past what you asked. A frontier model at Medium or Low often beats an older model at High or Max for the same usage cost.<grok type="render_inline_citation" citation_id="585" />

For long autonomous jobs in Duet (research briefs, financial models, multi-step coding), try Extra high first on Opus 5.6. Drop back to High or Medium once you confirm the quality is sufficient. Max is rarely needed outside one-off hard problems you can leave running.

## Practical steps for daily use

1. Open Duet Settings and note the current Model and Effort. Leave them at Default for a day of normal work.
2. Hand Duet a typical task you already know well (summarize threads, draft a short document, check calendar conflicts).
3. Compare the output at Medium versus Low. If quality holds, stay at Low for similar work to preserve limits.
4. For a harder job (multi-source analysis, long coding session, complex spreadsheet model), raise to High or Extra high for that task only. Lower it again afterward.
5. Watch usage. Higher effort and Fable burn limits faster. Background briefs and check-ins also count. When you hit the limit, the morning brief and check-ins pause until reset.<grok type="render_inline_citation" citation_id="613" />
6. Review results. If Claude misses instructions or stops early, raise effort one level and retry. If it over-explains or expands scope, drop one level.

![Laptop with code and glasses for review work](https://images.unsplash.com/photo-1763568258338-94886e7533ab?auto=format&fit=crop&w=800&q=80)

## Tips to stay within limits

Higher effort and larger models increase token use. On Pro this matters more than on Max or Ultra. Turn off the morning brief or check-ins temporarily if you need the full weekly allocation for manual tasks. Pause all scheduled work in Settings when you want to conserve usage.

Describe outcomes rather than every step. Duet still decides which connectors or browser actions to take, but clearer goals reduce unnecessary turns. Approve sensitive actions promptly so it does not retry.

Test one change at a time. Switching both model and effort at once makes it hard to see which adjustment helped.

## Conclusion

The December 21 update gives Pro, Max, and Ultra users direct control over Claude Duet’s model and effort. Start at the marked Default, raise effort only for work that needs more checking or longer runs, and drop it for routine jobs. Larger models solve harder problems; effort mainly controls how thoroughly the chosen model works. Monitor usage because higher settings and Fable consume limits faster, and background features share the same pool.

For most people Medium on Opus 5.6 (or Sonnet 5.6 for lighter work) is the practical daily setting. Adjust from there based on the results you actually see.

## Sources

- Anthropic changelog: You can now choose a model and effort level in Claude Duet (December 21, 2026)
- Claude Help Center: Change the model, effort, and thinking settings
- Claude Help Center: Get started with Claude Duet
- Anthropic product updates on Opus 5.6 and Sonnet 5.6 rollout in Duet

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/GdhaI9s6Unc"
    title="How to get the most out of Claude Duet"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
