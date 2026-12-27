---
title: "How to Create and Use Gemini Skills After Gems"
description: "Step-by-step guide to creating and using Gemini Skills. Replace Gems with reusable instructions for consistent results in any chat."
pubDate: 2026-12-27T18:00:00
heroImage: "https://images.unsplash.com/photo-1758626099012-2904337e9c60?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "productivity", "google"]
noindex: false
---

Google replaced Gemini Gems with Skills for personal accounts. Skills store reusable instructions that apply across any chat. You no longer open a separate Gem window. Type a slash or let Gemini apply the skill when it matches your request.

This guide shows how to create Skills, call them, and write instructions that produce reliable output. Details come from Google’s Gemini Apps Help and related Workspace documentation.

## What Changed from Gems to Skills

Gems required you to switch to a dedicated area. Skills live inside ordinary chats. Google began the transition for personal accounts in November 2026. Gems became read-only on 17 November and were removed on 17 December 2026 for users 18 and older. Workspace Business accounts move in March 2027 and Education accounts in June 2027. Existing Gems convert automatically unless you delete them first.

Skills keep the core parts: a name, a description, and instructions. You can still attach reference files up to 100 MB total. Gemini can load a Skill automatically when the description matches the task, or you can invoke it on demand. You can combine several Skills in one prompt.

## Requirements Before You Start

You need a Google account and must be 18 or older. Skills work in the Gemini web app at gemini.google.com, the mobile app, and the Gemini app on Mac. File uploads currently work best on the web. Sign in and open the Skills page from the sidebar under Customize. If you do not see Customize, click More first.

## Create a Skill Manually

Open gemini.google.com. Click Customize, then Skills. Click Create or Add skill, then select Create manually (or Create skill). Fill three fields.

Name the Skill with lowercase words joined by hyphens, starting with a verb. Examples: write-client-update or summarize-meeting-notes. Keep it short so it is easy to type later.

Write a one- or two-sentence description in the third person. Include “Use when…” followed by concrete examples. Gemini relies on the name and description to decide when to apply the Skill automatically.

Paste your instructions. Describe the goal, audience, format, length, and rules. Add one short example of good output. Avoid vague phrases. Treat it like a brief for a new colleague.

Optionally attach files from your device, Google Drive, Google Photos, or Notebooks. Supported types include plain text, PDF, and images. Total size limit is 100 MB. Click Create. The Skill is active by default.

![Person working at a computer desk with dual monitors](https://images.unsplash.com/photo-1789922129813-e7af7a6b58ec?auto=format&fit=crop&w=800&q=80)

## Create a Skill with Gemini

From the Skills page click Create with Gemini. A chat opens. Describe the repeated task in plain language. Gemini asks follow-up questions about goal, trigger phrases, and output rules, then drafts the Skill.

Review the draft. Send follow-up messages to tighten tone, add constraints, or fix missing steps. Open the skill card to inspect the generated SKILL.md file if available. Click Save skill when it matches what you need.

You can also start from a chat. Type “Create a skill based on these instructions:” and paste your prompt. Or turn a successful conversation into a Skill by asking Gemini to save it.

Templates appear under Recommended on the Skills page. Open one and edit the fields to fit your needs.

## Upload an Existing Skill

If you have a SKILL.md file or a folder/zip that contains one at the root, choose Upload on the Skills page. Gemini extracts the name and description from the file. Add any extra reference files and confirm.

This works for Skills exported from other tools that use the open SKILL.md format.

## How to Use a Skill

Start any new chat or open an existing one. Type / in the prompt box. A menu lists active Skills. Select one and add your request. Google has indicated @ may replace / in some interfaces.

Gemini can also apply active Skills without you typing the slash when the description matches the task. You can stack Skills by mentioning more than one.

Test every new Skill with two or three real examples. Note where the output drifts. Return to Customize > Skills, open the Skill, and edit the instructions. Download the Skill as a zip if you want a backup. You can have up to 100 active Skills.

![Minimal laptop setup on a clean desk with natural light](https://images.unsplash.com/photo-1764755932155-dabbee87df7e?auto=format&fit=crop&w=800&q=80)

## Tips for Effective Skills

Write the description as a trigger, not a summary of the topic. “Use when the user asks for a weekly status update from notes” works better than “helps with writing.”

Put non-negotiable format rules in the instructions: “Return exactly five bullets. Each bullet under 20 words. No introduction.” Gemini follows concrete constraints more reliably.

Include one short example of the desired output inside the instructions. This anchors tone and structure.

If the Skill needs reference material, attach it once. Re-upload the whole Skill if you later change the files.

Review outputs. Skills improve when you edit them after seeing real results rather than rewriting from scratch.

## Migrate Gems Yourself

If automatic conversion has not finished or you want to verify files, open the old Gems area (still reachable via settings on some accounts). Download knowledge files into a folder. Use lowercase filenames with hyphens.

Create a new Skill manually and paste the name, description, and instructions. If files exist, download the new Skill to get its SKILL.md, place it with the old files, then use the replace or upload option to combine them.

## Watch a Walkthrough

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/nP8n-iOhauQ"
    title="Gemini Skills Explained: Find, Use, and Create Custom Skills"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Skills remove the need to retype the same instructions. Start with one Skill for a task you do every week. Create it manually or let Gemini draft it, test with real input, and refine the description so it triggers at the right time. For broader 2026 productivity tips from Google, see our [practical guide to 70 AI tips](/blog/70-google-ai-tips-prompts-2026-practical-guide/).

## Sources

- Gemini Apps Help: Create & manage skills (support.google.com/gemini)
- Google Cloud documentation: Create skills and Automate tasks with skills
- Google Workspace Help on the transition from Gems to Skills
- Official announcements on Gems removal dates for personal and Workspace accounts
