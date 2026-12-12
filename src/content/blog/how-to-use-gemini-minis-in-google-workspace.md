---
title: "How to Use Gemini Minis in Google Workspace"
description: "Step-by-step guide to creating and using Gemini Minis in Google Workspace for personal and team tasks with proper access controls."
pubDate: 2026-12-12T14:00:00
heroImage: "https://images.unsplash.com/photo-1758518728154-d10275e0515e?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "gemini", "productivity", "google"]
noindex: false
---

Google expanded the Gemini agent into Workspace on December 9, 2026, and introduced specialized agents called minis. These handle focused roles or ongoing projects while keeping clear boundaries between personal and team work.

Minis let you delegate repeatable multi-step tasks without writing code. Personal minis stay under your identity. Team minis receive their own Workspace accounts and start with zero access to private data.

## Who can use Gemini Minis

New self-service customers on Business Standard and Business Plus receive the Gemini agent inside Workspace apps and as a standalone experience. Business Starter customers get the standalone agent on web and mobile. Existing eligible Business and Enterprise customers phase in over the following weeks, or can join the Gemini Beta program for earlier access.

The initial rollout excludes Enterprise Starter, Workspace for Education, and personal Google One accounts. Minis themselves are in preview, with team minis rolling out first and personal minis plus multi-user collaboration following in waves.

![Team collaborating around a laptop in a modern office](https://images.unsplash.com/photo-1758873268705-bb756c95f26a?auto=format&fit=crop&w=800&q=80)

## Create a personal mini

Personal minis act as focused specialists that run under your own Workspace identity. They only see the tools and files you explicitly grant them, and they require your approval before any external communication.

1. Open the Gemini agent in Gmail’s AI Inbox, the standalone Gemini app, or inside Docs/Sheets/Slides.
2. Describe the specialized role in plain language. Example: “Create a brand-voice specialist that follows our style guide and past campaign docs in the Marketing folder.”
3. Grant access only to the specific Drive folders or documents the mini needs.
4. Test with a small task and review the output. Adjust the instructions based on results.
5. Save it as a reusable skill so you can call it again without re-explaining the context.

The mini carries a visible agent badge and a designated human owner. Sensitive actions pause for human-in-the-loop approval.

## Set up a team mini

Team minis function like dedicated coworkers. Each receives its own verified Workspace account, an email address in the form name@agents.yourcompany.com, Drive storage, a Calendar, and a cloud computer.

A new team mini always starts with zero access to private emails, chats, or files. You onboard it the same way you would a new teammate.

1. Create the mini and assign a clear role, such as weekly pipeline reporting or customer onboarding.
2. Share only the specific Drive folders it needs.
3. Forward relevant email threads or invite it into the appropriate Chat space.
4. @mention it in Chat to draft checklists, triage issues, or answer questions. The whole team sees the thread.
5. In Google Docs, highlight text and @mention the mini in a comment. Its cursor appears in real time as it proposes tracked edits under its own identity.

Users can create up to eight team minis. For enterprise organizations, the ability to create team minis is off by default; administrators turn it on for specific groups via the unified admin console at gemini.admin.google.com.

![Five people collaborating in a colorful office workspace](https://images.unsplash.com/photo-1787647561076-98d225ed3a6b?auto=format&fit=crop&w=800&q=80)

## Work with minis across apps

Gmail’s AI Inbox surfaces priority items and lets you hand off multi-step work in one click. Gemini pulls the latest files from Drive and stages a reply for your review.

In Chat, teammates can direct the mini to produce finished files or flag blockers. In Docs, Sheets, and Slides the mini co-edits on the same canvas with version history tracking every change.

Scheduled and long-running tasks continue in the cloud even after you close your laptop. The agent is optimized for Gemini 4 Neon but also supports Claude Opus 5.5 and Sonnet 5.5, with OpenAI models entering preview shortly after launch.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/-RuXtqLT0Cc"
    title="What's new with the Gemini agent: live demos from Google team"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Governance and security controls

Every agent and mini has a verified identity. IT-defined access, collaboration, and grounding policies are enforced before context reaches the model. Code execution and web browsing run inside temporary sandboxes.

Human-in-the-loop confirmation gates stop sensitive actions for end users. Human-over-the-loop fleet supervision lets security teams monitor usage, spending, and audit trails from the unified admin console. Baseline sensitive-data detectors are built in, with custom DLP policies coming later.

Workspace content is not used to train foundational Gemini models without explicit permission.

## Practical tips

Start with one narrow role rather than a broad assistant. Share the minimum context required. Review the first few outputs closely and give feedback so the mini improves. Use the agent badge and version history to attribute every change.

For developers building related workflows, see our guide on [5 developer tips for working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/).

## Sources

- [Introducing the Gemini agent and minis in Google Workspace](https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace) (December 9, 2026)
- [Bringing the Gemini agent to businesses everywhere](https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/) (Sundar Pichai, December 9, 2026)
- Google Cloud Gemini agent announcements and admin console documentation
