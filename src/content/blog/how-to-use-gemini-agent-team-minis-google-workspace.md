---
title: "How to Use Gemini Agent and Team Minis in Google Workspace"
description: "Step-by-step guide to setting up and using the Gemini agent and team minis in Google Workspace for multi-step work and team collaboration."
pubDate: 2026-12-13T14:00:00
heroImage: "https://images.unsplash.com/photo-1522071820081-009f0129c71c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "gemini", "google", "productivity"]
noindex: false
---

Google rolled out the Gemini agent and specialized minis to Google Workspace on 9 December 2026. The agent handles multi-step work across Gmail, Docs, Sheets, Slides, and Chat. Team minis act as shared coworkers with their own accounts and email addresses.

This guide shows how to access the features, create a team mini, share context safely, and use them in daily work. Details come from the official Google Workspace announcement.

## What the Gemini Agent Does

The Gemini agent works from an objective instead of step-by-step prompts. It pulls context from your Workspace files, emails, and chats. It can draft replies, build trackers, or synthesize project updates.

Gmail’s AI Inbox surfaces priority items. One click hands the task to Gemini. It stages results for your review before any external action.

Personal minis stay under your identity. They access only what you grant and require approval for external messages. Team minis get a verified Workspace account, an email like name@agents.yourcompany.com, Drive storage, and a calendar. They start with zero private data access.

![Team collaborating around a laptop in a modern office](https://images.unsplash.com/photo-1552664730-d307ca884978?auto=format&fit=crop&w=800&q=80)

## Availability and Admin Setup

New self-service Business Standard and Business Plus customers get the agent inside Workspace apps starting 9 December. Business Starter receives the standalone agent on web and mobile. Existing eligible Business and Enterprise plans phase in over coming weeks. Enterprise Starter, Education, and personal Google One accounts are excluded from the initial rollout.

For enterprise organizations, team mini creation is off by default. Admins control it from the unified console at gemini.admin.google.com. They can enable it for specific groups and manage agent identities with Google Cloud Identity or Microsoft Entra ID.

Join the Gemini Beta program for earlier access on eligible Plus plans. Additional residency and compliance controls arrive in early 2027.

## Create Your First Team Mini

1. Open the Gemini agent in Gmail, Chat, or the standalone experience. Look for agent or mini creation options.
2. Describe the role in plain language. Example: “Create a team mini that compiles weekly project status from shared Drive folders and posts a summary in our Chat space every Friday.”
3. Name it clearly for the team. The system assigns an email address on the agents subdomain.
4. Confirm the creation. The mini receives its own Workspace account.

A new team mini has no access until you share context. Share specific Drive folders, forward relevant email threads, or add it to a Chat space. It only sees what you provide.

The agent pauses for approval before sending external emails or calendar invites. This human-in-the-loop control stays in place.

## Use Team Minis in Daily Work

Mention the mini in a Google Chat space to assign tasks. It can draft checklists, answer questions from shared files, or deliver finished documents in the thread. Everyone sees the progress.

In Google Docs, highlight text and @mention the mini in a comment. Its cursor moves through the document in real time as it proposes edits under its own identity. Changes appear in version history.

Gmail’s AI Inbox lets you hand off multi-step work with one click. Gemini pulls Drive files and stages a reply for review. You approve before anything sends.

![People working together in an open office space](https://images.unsplash.com/photo-1600880292203-757bb62b4baf?auto=format&fit=crop&w=800&q=80)

## Security and Governance

Team minis start with zero private data. You onboard them like a new hire by sharing only required folders and threads. They carry a visible agent badge and a designated human owner.

IT teams use the admin console to set access policies, view usage, and apply compliance controls. Content is not used to train foundational models without explicit permission. External tool traffic routes through an agent gateway.

Code execution and web browsing run in isolated sandboxes. Built-in detectors help protect sensitive data.

## Tips for Effective Use

Write specific role descriptions. Include triggers, data sources, and expected output format. Vague asks produce weaker results.

Start with one team mini for a clear recurring task such as weekly reports or onboarding checklists. Expand after the team sees value.

Review staged outputs before approval, especially for external communications. The agent tracks replies and seeks final confirmation.

Monitor the admin console for usage patterns. Adjust group access if certain teams need more or fewer minis.

For developers building related Android features, see our guide on [5 developer tips for working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/).

## Conclusion

The Gemini agent and team minis move Workspace from in-app assistance to outcome-driven collaboration. You delegate multi-step work, keep final approval, and give agents only the context they need.

Rollout continues for existing customers. Check your plan eligibility and admin settings to start. The features work best when teams treat minis as scoped coworkers rather than full replacements for human judgment.

## Sources

- Google Workspace Blog: Welcome to the agentic workspace (9 December 2026)
- Google Cloud Blog on Gemini agent governance and admin controls

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/PuNNzJUFQGs"
    title="Meet the Gemini agent in Google Workspace"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
