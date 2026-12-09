---
title: "How to Use the Gemini Agent in Google Workspace"
description: "Step-by-step guide to the Gemini agent in Gmail AI Inbox, minis, and Workspace apps for multi-step work and team collaboration."
pubDate: 2026-12-09T20:00:00
heroImage: "https://images.unsplash.com/photo-1661983227905-cbbe13d54424?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "google", "productivity", "how-to"]
noindex: false
---

Google expanded the Gemini agent globally across Workspace on December 9, 2026. You can now hand off multi-step tasks from Gmail’s AI Inbox with one click, work with specialized “minis,” and keep human approval for anything that leaves the company.

This guide shows how to start using it on an eligible Business or Enterprise plan. It focuses on practical steps you can take today while features phase in over the coming weeks.

## What the Gemini Agent Does in Workspace

The Gemini agent is a single agent for work. You give it an objective instead of step-by-step instructions. It draws on your business context, memory, and skills to complete research, analysis, media, or code tasks.

In Workspace it lives inside the apps you already use. Gmail and Chat become places to hand off work and approve external actions. Docs, Sheets, and Slides become live canvases where the agent builds and you refine the result. Drive holds the memory of files and context.

It is optimized for Gemini 4 Neon. Administrators can also enable Anthropic Claude models, with OpenAI models arriving in preview next week. The agent connects to other systems through the Model Context Protocol without moving files.

Personal work stays under your identity. Team minis get their own Workspace accounts and start with zero access to private data until you share specific folders or invite them into a space.

![Colleagues collaborating around a table with papers and a laptop](https://images.unsplash.com/photo-1758873269320-372f7ad170f0?auto=format&fit=crop&w=800&q=80)

## Access the Gemini Agent and AI Inbox

1. Confirm your organization is on an eligible Business or Enterprise plan. Enterprise Starter, Education, and personal Google One accounts are excluded from the initial rollout. Join the Gemini Beta program for faster access if available.
2. Open Gmail on the web. Look for the AI Inbox view. It surfaces priority items that need attention.
3. For a customer email or project thread that appears at the top, click the option to hand the work to Gemini. The agent pulls relevant Drive files and stages a reply or next step for your review.
4. In Google Chat, type a request such as “Set up the client visit for next week with the usual team plus the new vendor contact.” The agent identifies people from past context, drafts outreach, and pauses for your approval before sending anything external.
5. Open the side panel (Ask Gemini) in Gmail, Docs, Sheets, Slides, or Chat for longer objectives. The standalone Gemini agent experience is also expanding on web and mobile.

You remain in control. External emails and calendar invites require explicit approval. Your Workspace content is not used to train foundational models without permission.

## Create and Work with Minis

Minis are specialized coworker agents for repeatable tasks. Team minis are rolling out in preview first. Each gets its own email address in the form name@agents.yourcompany.com, Drive storage, Calendar, and a cloud computer.

1. From the unified admin console at gemini.admin.google.com, administrators enable team mini creation for specific groups. It is off by default for enterprise organizations.
2. Describe the role in plain language. Examples include onboarding new hires, producing weekly pipeline reports, or preparing launch readiness checklists. No custom code is required.
3. Onboard the mini the same way you would a new teammate. Share only the Drive folders, email threads, or Chat spaces it needs. It starts with zero private data access.
4. In a Google Chat space, @mention the mini to draft checklists, triage issues, or post finished files. Everyone in the space sees the progress.
5. In Google Docs, highlight text and @mention the mini in a comment. Its cursor appears in real time as it proposes edits under its own identity. Changes are tracked in version history.

Personal minis act as private extensions of your own workflow and stay inside your boundary. Support for them follows in later waves.

![Person working on a laptop in a modern office](https://images.unsplash.com/photo-1681184024273-4bed17871e54?auto=format&fit=crop&w=800&q=80)

## Practical Everyday Workflows

Here are concrete ways to put the agent to work right away:

- Consolidate a month of vendor emails into a structured Sheets budget tracker. Ask from the AI Inbox or side panel and review the sheet before sharing.
- Turn two weeks of project threads into a Slides executive summary. The agent synthesizes the material while you keep final edits.
- After time off, hand the agent your inbox for triage. It prioritizes and stages replies; you approve what goes out.
- Coordinate cross-company scheduling. The agent drafts the invitation, tracks replies, and checks back before sending the calendar invite.
- Query connected data sources in plain language. In preview, teams can ask questions against Databricks or Snowflake without moving data.

Scheduled and long-running tasks continue in the cloud even after you close your laptop. You can pick them up from any device.

## Tips for Better Results and Control

Give clear objectives rather than micro-steps. “Prepare the Q4 pipeline report from the last three weeks of emails and the shared Drive folder” works better than listing every click.

Always review staged replies and external actions. The human-in-the-loop gates exist for a reason.

Share the minimum context a mini needs. Treat access the same way you would for a new employee.

Use the admin console to monitor usage, set spending limits, and enforce policies. Human-over-the-loop controls let security teams supervise the fleet.

If you also generate images or media, pair the agent with Nano Banana models inside the same Workspace flow. See our earlier guide on [how to use Nano Banana 2.1 in the Gemini app](/blog/how-to-use-nano-banana-2-1-gemini-app/) for image-specific tips that still apply.

## Watch a Demo of the Gemini Agent

This on-stage demo from Gemini at Work shows one persistent agent moving across Workspace, desktop, mobile, and other tools.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/xgYDSQbY9n4"
    title="Inside the Gemini Agent: Desktop, Workspace, Mobile & CLI"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

The Gemini agent turns Workspace from a set of separate apps into a single place where you delegate multi-step work and stay in the loop for approval. Start with AI Inbox hand-offs and simple Chat requests. Add team minis once administrators enable them.

Features are still rolling out, so check your plan eligibility and the admin console. Official sources confirm the global expansion, dual-agent model, and human approval requirements.

## Sources

- Google Blog: Bringing the Gemini agent to businesses everywhere (9 December 2026)
- Google Workspace Blog: Welcome to the agentic workspace (9 December 2026)
- Google Cloud Blog: What’s new with the Gemini agent (9 December 2026)
- YouTube: Inside the Gemini Agent demo from Gemini at Work 2026
