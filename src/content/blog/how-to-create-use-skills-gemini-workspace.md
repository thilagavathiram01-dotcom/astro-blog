---
title: "How to Create and Use Skills in Gemini for Teams"
description: "Step-by-step guide to building reusable Skills in Gemini for Google Workspace so teams standardize reports, content, and processes with less repeated prompting."
pubDate: 2026-11-30T14:00:00
heroImage: "https://images.unsplash.com/photo-1758691737124-05c5bffe46f0?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "productivity", "google", "tutorials", "how-to"]
noindex: false
---

Teams waste time rewriting the same prompts for weekly reports, brand-compliant drafts, or interview summaries. Skills in Gemini turn those repeated instructions into reusable shortcuts that work across the Gemini app and Google Workspace apps.

A skill is a saved set of custom instructions. Once created, anyone on the team can trigger it with an @ mention or let Gemini apply it automatically when the request matches. The result is consistent output without copying long prompts each time.

## What Skills in Gemini Do

Skills store the instructions, tone, sources, and format you want Gemini to follow for a specific task. They use a simple Markdown format called SKILL.md, so you can edit them as plain text or collaborate on them in Google Docs.

Unlike one-off chats, skills persist. You share them with teammates. They work in Gmail, Docs, Slides, Drive, Chat, and the Gemini app. Google Workspace Studio lets you test and manage them in one place before wider use.

Google rolled the feature out in phases through late 2026. By mid-November it was available in Workspace apps for eligible accounts. English is the current supported language for instructions.

![Team collaborating around a laptop in a modern office](https://images.unsplash.com/photo-1758691737124-05c5bffe46f0?auto=format&fit=crop&w=800&q=80)

## How to Create a Skill

You can build a skill in several places. The most collaborative path starts in Google Docs or Workspace Studio.

1. Open Google Docs or go to Workspace Studio.
2. Choose the option to create a new skill, or ask Gemini to draft the instructions for you.
3. Give the skill a clear name using lowercase words joined by hyphens, such as status-update-generator.
4. Write a short description that explains when to use it. This helps Gemini decide when to apply the skill automatically.
5. Add the detailed instructions: the sources to check, the output format, tone rules, and any required sections.
6. Test the skill with a sample request.
7. Share the Doc or publish the skill so teammates can add it to their library.

In the Gemini app itself you open Customize in the sidebar, go to Skills, and create one with Gemini, from a template, or by pasting an existing SKILL.md file.

Admins control whether users can create and use skills through the Workspace Admin console under Workspace Studio settings.

## Role-Based Use Cases

Different roles benefit from different skills. Google’s Skills in Gemini 101 handbook highlights these patterns:

Knowledge workers use a status-update-generator skill. It scans recent Docs, emails, and notes, then produces a standardized weekly summary of wins, blockers, and next steps.

Sales teams trigger a prospect-researcher skill. It pulls public filings and call transcripts from Drive and turns them into a discovery brief with key risks and talking points.

Finance teams run a financial-storyteller skill. It converts complex Sheets models into concise board-ready narratives or slide outlines.

Marketing teams apply a brand-voice-enforcer skill. It reviews new Docs drafts against official messaging guidelines and flags deviations.

HR teams use a panel-interview-synthesizer skill. It combines scorecards and transcripts stored in Drive into a single candidate summary.

Customer service teams deploy a multi-doc-faq-synthesizer skill. It searches return policies and product specs across Drive to answer multi-part customer questions.

![Three colleagues reviewing work on a laptop](https://images.unsplash.com/photo-1757405939046-7658d7426026?auto=format&fit=crop&w=800&q=80)

## How to Use and Stack Skills

Once a skill is turned on, type @ followed by the skill name in any supported chat. Gemini applies those instructions to the current request. You can mention more than one skill in the same prompt so they combine.

Gemini can also detect relevant skills and apply them without an explicit mention when the request matches the skill description.

Skills created in Workspace stay separate from skills or Gems in the consumer Gemini app. Because both use the open SKILL.md format, you can copy the text between them when needed.

For multi-step personal tasks outside Workspace, Gemini Tasks remains available. Skills complement Tasks by standardizing the drafting and analysis steps that feed into those actions. See our guide on [using Tasks in Gemini for personal assistance](/blog/how-to-use-gemini-tasks-personal-assistance/).

## Tips for Effective Skills

Write the description as if you are briefing a new team member. Clear “when to use this” language improves automatic matching.

Keep instructions focused. One skill that does one job well outperforms a long skill that tries to handle every case.

Store supporting files in a shared Drive folder and grant access before you share the skill. The skill itself does not automatically share Drive permissions.

Draft skills in Docs so teammates can leave comments before you publish. This reduces rework later.

Test with real examples from your own data. A skill that works on sample text may still need small adjustments for your actual reports.

Review skills periodically. As processes change, update the instructions rather than letting outdated rules continue.

## Watch a Practical Walkthrough

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/MsuX7NTeloo"
    title="How to Use Skills in Gemini (4 Ways to Build One)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Skills in Gemini turn one-time prompts into team standards. You create them once in Docs, Studio, or the Gemini app, then trigger them with an @ mention or let Gemini apply them automatically. The same approach works for status reports, prospect research, brand checks, and interview summaries. Start with one high-volume task your team repeats every week. Draft the instructions, test the output, and share the skill. The time saved compounds across the group without requiring everyone to remember the perfect prompt.

## Sources

- Google Workspace Blog: Skills in Gemini: Top use cases and how to customize them (November 19, 2026)
- Google Workspace Updates: Scale customized AI across your team with skills (November 2026)
- Google Workspace Help on creating and using skills in Studio
- YouTube: How to Use Skills in Gemini by Analytics with Adam (MsuX7NTeloo)
