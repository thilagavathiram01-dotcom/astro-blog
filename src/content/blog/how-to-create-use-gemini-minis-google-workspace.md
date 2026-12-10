---
title: "How to Create and Use Gemini Minis in Google Workspace"
description: "Step-by-step guide to creating personal and team Gemini Minis in Google Workspace for multi-step tasks across Gmail, Docs, Chat, and more."
pubDate: 2026-12-10T10:00:00
heroImage: "https://images.unsplash.com/photo-1758518731706-be5d5230e5a5?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "google", "productivity", "how-to"]
noindex: false
---

Google rolled out the Gemini agent and specialized Minis to Google Workspace on December 9, 2026. These tools let you hand off multi-step work across Gmail, Docs, Sheets, Chat, and connected apps instead of switching tabs or rewriting prompts.

Minis are focused agents you describe in plain language. Personal Minis extend your own agent under your credentials. Team Minis act as shared coworkers with their own Workspace accounts, email addresses, Drive, and Calendar. They start with zero access to private data until you share specific folders or invite them into a space.

This guide covers eligibility, how to create both types, practical use cases, admin controls, and tips based on the official Workspace announcement.

## What Are Gemini Minis?

The Gemini agent handles broad work across your Workspace. Minis specialize in one function, role, or ongoing project. Google describes them as specialized coworker agents built without custom code.

Personal Minis run under your individual identity. They access only what you grant and interact only with you. They suit private tasks like maintaining brand voice or compiling personal reports.

Team Minis receive a verified Workspace account such as name@agents.yourcompany.com. They have their own Drive storage and Calendar. A new team Mini has no default access to emails, chats, or files. Teams onboard them by sharing Drive folders, forwarding relevant threads, or adding them to a Chat space.

Both types carry a visible agent badge and require human approval for sensitive actions. Changes appear in version history when they edit Docs.

![Team collaborating around a table with laptops and documents in a modern office](https://images.unsplash.com/photo-1787647560262-ebfcf6c5f979?auto=format&fit=crop&w=800&q=80)

## Eligibility and Rollout Timeline

New self-service Google Workspace Business Standard and Business Plus customers get the Gemini agent embedded in Workspace apps plus the standalone agent on web and mobile. Business Starter customers receive the standalone agent.

Existing eligible Business and Enterprise plans phase in over the coming weeks. Organizations can join the Gemini Beta program for faster access, starting with Plus plans. The initial rollout excludes Enterprise Starter, Workspace for Education, and personal Google One accounts.

Minis launch in preview. Official posts indicate team Minis start first in some waves, with personal Minis and multi-user collaboration across Chat, Docs, and email following. Check your admin console or Workspace settings for availability.

## How to Create a Personal Mini

Personal Minis act as private extensions of your Gemini agent.

1. Open the Gemini agent in Gmail’s AI Inbox, the standalone web or mobile experience, or another supported surface once available.
2. Describe the Mini’s role in plain language. Example: “Create a brand-voice specialist that reviews my drafts against our style guide in Drive and past campaign emails.”
3. Grant access only to the specific Drive folders, emails, or tools it needs.
4. Test with a small task and refine the instructions based on results.
5. Schedule recurring work if needed. The agent supports persistent memory and long-running tasks that continue after you close your laptop.

Personal Minis cannot send external communications without your explicit approval. They stay inside your personal boundary.

## How to Create and Onboard a Team Mini

Team Minis require admin enablement in many enterprise setups. The ability to create them is off by default for enterprise organizations.

1. Confirm with your admin that team Mini creation is enabled for your group via the unified admin console at gemini.admin.google.com.
2. Describe the Mini’s standing function. Example: “Create a weekly pipeline report Mini that pulls data from shared Sheets and posts a summary to our sales Chat space every Monday.”
3. The Mini receives its own email address and Workspace account. It starts with zero private data access.
4. Onboard it like a new hire: share the exact Drive folders it needs, forward relevant email threads, or invite it into the Chat space.
5. @mention the Mini in Chat or a Docs comment to assign work. It proposes edits or drafts in real time with tracked changes.
6. Review and approve outputs before any external action.

Teams can give feedback so the Mini improves over time through reusable skills.

![Modern office desks with computers and chairs ready for collaborative work](https://images.unsplash.com/photo-1763191213523-1489179a1088?auto=format&fit=crop&w=800&q=80)

## Practical Use Cases

In Gmail’s AI Inbox, one click hands off a multi-step task. A customer email can trigger the agent to pull the latest timeline from Drive and stage a reply for your review.

In Google Chat, @mention a team Mini to draft checklists, triage issues, or answer questions. The whole team sees progress in the thread.

In Google Docs, highlight text and @mention the Mini in a comment. Its cursor moves through the document as it suggests edits under its own identity.

Other examples from the announcement include consolidating vendor email threads into a Sheets budget tracker, turning meeting follow-ups into user guides, or coordinating schedules across companies while pausing for approval.

The agent also connects via Model Context Protocol to tools like Jira, Microsoft 365, Salesforce, ServiceNow, and Slack for governed cross-app work.

For data-heavy tasks, pair this with analysis workflows. See our guide on [analyzing data with Gemini in BigQuery](/blog/analyze-data-gemini-bigquery-step-by-step/).

## Admin Controls and Governance

IT teams manage everything from the unified Gemini admin console. They can enable or disable team Mini creation for specific groups, set access policies, monitor usage and spending, and apply compliance controls with full audit trails.

Safety features include human-in-the-loop confirmation gates, sandboxed code execution and browsing, deterministic guardrails, and sensitive-data detectors. Workspace content is not used to train foundational models without explicit permission.

Admins can also manage agent identities with Google Cloud Identity or Microsoft Entra ID.

## Tips for Better Results

- Write clear objectives rather than step-by-step instructions. The agent completes multi-step work from a goal.
- Start with narrow access and expand only after testing.
- Use version history and approval gates for any external communication or shared edits.
- Create reusable skills in plain language so teammates can run proven processes under their own permissions.
- Check model options. The agent is optimized for Gemini 4 Neon and supports Claude Opus 5.5 and Sonnet 5.5, with OpenAI models entering preview.

## Conclusion

Gemini Minis turn Google Workspace into a place where specialized agents handle repeatable work while humans stay in control. Personal Minis keep private tasks private. Team Minis collaborate with their own identity and zero default access.

Availability is phased, so confirm eligibility in your Workspace admin settings. Start with a small personal or team Mini on a recurring task and expand from there.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/PuNNzJUFQGs"
    title="Meet the Gemini agent in Google Workspace"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- [Google Workspace Blog: Introducing the Gemini agent and minis](https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace)
- [Sundar Pichai: Bringing the Gemini agent to businesses everywhere](https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/)
- Google official YouTube: Meet the Gemini agent in Google Workspace

confidence{80}