---
title: "How to Build and Auto-Apply Gemini Skills in Chrome"
description: "Create Gemini Skills in Chrome, add reference files, build by chat, and let Gemini apply them automatically for faster web tasks."
pubDate: 2026-12-12T14:00:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "productivity", "google"]
noindex: false
---

Repeating the same prompt in Gemini in Chrome wastes time. Skills solve that by saving reusable instructions you can run on any page. On December 10, 2026, Google rolled out three updates that make Skills more useful: reference files, chat-based creation, and automatic application.

This guide shows how to use the new features on Chrome desktop. All steps come from Google’s official announcement and support pages.

## What Skills Do in Gemini in Chrome

Skills are reusable instruction packages. They contain steps and optional reference files that Gemini follows when you invoke them or when it decides they fit the current page.

You can run a Skill on the active tab or share additional tabs. Gemini asks for confirmation before sensitive actions such as sending email or adding a calendar event.

People have created millions of Skills since the April 2026 launch for tasks like comparing products, summarizing research, or checking drafts against a style guide.

![Person working on a laptop with code on the screen](https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=800&q=80)

## The December 2026 Updates

Google added three capabilities:

1. **Reference files**. Attach documents such as a style guide, checklist, or writing samples so Gemini uses that context without a long prompt.

2. **Chat-based creation**. Describe the Skill you want. Gemini builds it and asks clarifying questions.

3. **Automatic application**. Gemini applies saved Skills when they match the page and the task. You can turn this off per Skill.

These updates roll out to Chrome desktop users in every region and language where Gemini in Chrome is available. Update Chrome and sign in with your Google account.

## Create a Skill by Chatting

Open the Gemini side panel in Chrome. You can click the sparkle icon or use the keyboard shortcut.

Describe the Skill in plain language. Example: “Create a skill that checks marketing drafts against our brand guide for tone, length, and required elements.”

Gemini asks follow-up questions if needed, then proposes the Skill. Review the instructions and save it.

You can also start from a ready-made Skill in the library and customize it. Skills support the open SKILL.md format, so you can import or export them for use in other compatible tools.

Before saving, Chrome scans Skills with VirusTotal for prompt injection, malware links, and phishing sites.

## Add Reference Files

When creating or editing a Skill, attach files that hold details hard to put in a prompt. Examples from Google include:

- A team style guide or checklist for reviewing drafts.
- A personal template for turning open tabs into a structured brief.
- Family food restrictions so Gemini flags unsuitable recipes.

Upload the file while building the Skill. Gemini draws on it automatically when the Skill runs.

![Laptop showing code next to a coffee mug on a wooden desk](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## Turn On Automatic Application

Once saved, Skills can activate without a slash command. Gemini checks the current page and your request. If a Skill fits, it uses it.

Example: You save a Skill based on your writing samples. Next time you ask Gemini to draft an email, it applies that Skill so the draft matches your voice.

Manage automatic use at chrome://skills or through the three-dot menu → Extensions and skills → Manage skills. Toggle it on or off for each Skill.

You can still invoke any Skill manually by typing / or clicking the plus button.

## Practical Tips

Start with one high-frequency task. A product-comparison Skill or a research-summary Skill delivers value quickly.

Keep instructions specific. Include the output format you want, such as bullet points or a table.

Test automatic application on a few pages before relying on it. Turn it off for Skills that need precise control.

Combine Skills with tab sharing when the task needs information from multiple pages.

For developers building agent workflows, note that Skills follow the same SKILL.md format supported in other Google tools. See our guide on [5 developer tips for working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/) for related model advice.

## Watch a Quick Demo

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/KBOA_tQ3vX8"
    title="How to Create Reusable Skills in Gemini for Chrome"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- Google Chrome Blog: Get more done in Chrome with 3 updates to skills (December 10, 2026)
- Chrome Help: Use skills in Gemini in Chrome
- Chrome for Developers: Build and import agent skills in Gemini in Chrome

Skills turn repeated Gemini prompts into one-click or automatic actions. With reference files and chat creation, you can set them up in minutes and keep full control over when they run.
