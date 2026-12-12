---
title: "How to Create and Use Gemini Minis in Google Workspace"
description: "Step-by-step guide to creating personal and team Gemini Minis in Google Workspace for focused AI assistance on recurring tasks."
pubDate: 2026-12-12T14:00:00
heroImage: "https://images.unsplash.com/photo-1497366216548-37526070297c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "google", "productivity", "ai-tools", "tutorials", "how-to"]
noindex: false
---

Google introduced Gemini Minis in Workspace on December 9, 2026. These specialized agents handle focused jobs like weekly reports or brand voice checks without custom code.

Minis sit alongside the broader Gemini agent. Personal minis stay private under your identity. Team minis act as shared coworkers with their own Workspace accounts and email addresses. Both start with limited access and require explicit sharing and approvals for sensitive actions.

This guide shows how to enable access, create a mini, and put it to work based on official Workspace announcements.

## What Gemini Minis do

Minis complete multi-step work you describe in plain language. You set an objective instead of listing every click. They run in the cloud, so you can start a task on one device and review results on another.

Personal minis operate under your Workspace identity. They access only the files, tools, and threads you grant. They cannot send external messages without your approval. Team minis receive a verified account, a dedicated email (for example, name@agents.yourcompany.com), Drive storage, and a calendar. They begin with zero access to private data. You onboard them by sharing specific folders, forwarding threads, or adding them to a Chat space.

Both types carry a visible agent badge and a named human owner. They pause for confirmation before critical steps such as external sends or payments.

![Team collaborating around a laptop in a modern office](https://images.unsplash.com/photo-1522071820081-009f0129c71c?auto=format&fit=crop&w=800&q=80)

## Who can create Minis today

Access rolls out in phases. New self-service customers on Business Standard and Business Plus receive the Gemini agent inside Workspace apps and as a standalone experience. Business Starter users get the standalone agent on web and mobile. Existing customers phase in over the coming weeks. Organizations can join the Gemini Beta program for earlier access.

Personal Google accounts and Education plans are not included in the initial rollout. An administrator must enable relevant settings before users can create Minis. Team mini creation is off by default on many Enterprise plans until an admin allows it.

Check your Admin console under AI and agents settings for current availability on your domain.

## Enable Gemini Minis as an admin

Sign in to admin.google.com with a super administrator account.

1. Go to Menu > AI and agents > Settings > Gemini in Workspace.
2. Turn on Gemini Beta features for the organizational units or groups that should receive early access.
3. Under Agent creation, allow users to create personal agents and, if desired, coworker (team) agents.
4. Confirm Workspace app connections for Gmail, Drive, Chat, Docs, and Calendar are permitted.

Changes can take a short time to propagate. Users may need to refresh or sign out and back in before the options appear.

## Create your first personal Mini

Open Gemini in Workspace or the standalone Gemini agent interface once access is enabled.

Describe the job in plain language. Example: "Create a personal mini that reviews marketing drafts against our brand style guide and flags tone inconsistencies." Gemini asks clarifying questions about scope, files, and output format. Confirm the name, avatar, and instructions.

Share only what the mini needs. Upload or point it to a specific Drive file such as a style guide PDF. Do not grant broad access. Test with a low-stakes draft first. Review the output and give feedback so the mini improves on subsequent runs.

You can schedule routines or turn a successful process into a reusable skill.

## Create and onboard a team Mini

Treat a team Mini like a new hire.

1. In Workspace Studio or the agent interface, choose to create a coworker (team) agent.
2. Give it a clear name and one-line job description. Example: "Prepare the Monday sales pipeline summary from the shared sheet and post it to the sales Chat space."
3. After creation, wait roughly ten minutes before emailing the new address.
4. Share only the required Drive folders (Viewer or Commenter is often enough). Forward specific email threads. Add the Mini to the relevant Chat space.
5. Designate a human owner who reviews outputs and answers questions.

Team members can @mention the Mini in Chat to draft checklists or triage issues. In Google Docs, highlight text and @mention it in a comment; it proposes tracked edits under its own identity.

![People working together at a shared table with laptops](https://images.unsplash.com/photo-1552664730-d307ca884978?auto=format&fit=crop&w=800&q=80)

## Hand off work from Gmail, Chat, and Docs

In Gmail’s AI Inbox, select a priority item and choose Start with Gemini. The agent pulls context from Drive or Calendar and drafts a reply or summary for your approval. Nothing external is sent until you confirm.

In Chat, type @ followed by the Mini’s name and the request. It can post finished files or answers back in the thread.

In Docs, Sheets, or Slides, the Mini can generate proposals, trackers, or decks that teammates can inspect and edit live. Version history records its changes separately because of the agent identity.

Always review before approving external actions. The system is designed to pause and ask when a step involves sending mail, spending money, or deleting data.

## Tips for reliable results

Write one clear job per Mini. Broad requests produce weaker results. Name the schedule, the exact data sources, and the desired output format.

Start narrow. Share one folder and one Chat space. Expand only after you see consistent quality.

Monitor the first weeks closely. Give feedback on every output so the Mini learns your standards. Turn successful patterns into skills that other people can run under their own permissions.

For developers building longer agent workflows outside Workspace, the guide on [5 developer tips for working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/) covers model selection and reusable patterns that complement Minis.

If features do not appear, confirm your plan, Beta enrollment, and that the admin has enabled agent creation. Rollouts are gradual.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/3JyX8HQF6cY"
    title="Google Just Launched Gemini Agent for Every Business — AI Coworkers Called Minis"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Minis turn recurring Workspace tasks into focused, permission-bounded agents. Personal Minis stay private. Team Minis collaborate under their own identities with only the data you share. Both require human approval for sensitive steps.

Enable the features in the Admin console, create one Mini for a high-frequency job, share narrowly, and review the first outputs. The December 2026 rollout makes this available to eligible Business plans without custom code.

## Sources

- [New Gemini agent integrated in Google Workspace apps](https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace) — Google Workspace Blog, December 9, 2026
- [Bringing the Gemini agent to businesses everywhere](https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/) — Google Blog, December 9, 2026
- Official Admin console guidance under AI and agents > Settings > Gemini in Workspace
