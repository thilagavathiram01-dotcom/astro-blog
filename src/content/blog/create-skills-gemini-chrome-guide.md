---
title: "How to Create Skills in Gemini for Chrome Guide"
description: "Step-by-step guide to creating, importing, and using Skills in Gemini for Chrome to automate repeatable browser tasks on any page."
pubDate: 2026-12-22T10:11:00
heroImage: "https://images.unsplash.com/photo-1762341120746-37b4ebad0c99?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "google", "productivity"]
noindex: false
---

Tired of typing the same long prompt every time you open a product page or review a draft? Skills in Gemini for Chrome turn those repeatable instructions into one-click or automatic actions that run directly on the page in front of you.

Google highlighted Skills as one of the most helpful tips in its 2026 year-end roundup. The feature has grown since its launch, adding reference files, chat-based creation, and automatic application when a skill matches the current page and your request.

This guide shows exactly how to set up, create, and manage Skills using official steps from Chrome Help and the Chrome Developers blog.

## What Skills Do in Gemini for Chrome

A Skill is a reusable package of instructions. It can include a clear description of when to apply it, step-by-step directions, and optional reference files such as a style guide or template.

Gemini reads the content of your active tab (and any tabs you share) and applies the Skill to it. You can trigger a Skill manually by typing a forward slash (/) or clicking the plus button in the side panel. Gemini can also choose a Skill automatically if the description matches the page and your request. It applies at most one Skill per request.

Before a Skill is saved or imported, Chrome scans it for safety issues, including prompt injection and links to known malware or phishing sites.

![Laptop screen showing a website on a wooden desk](https://images.unsplash.com/photo-1658297063569-162817482fb6?auto=format&fit=crop&w=800&q=80)

## Requirements Before You Start

Skills work on desktop Chrome (Chromebook Plus, Mac, or Windows) with the latest version. Gemini in Chrome must be turned on. Sign in with a personal Google Account. Managed or enterprise accounts need an administrator to enable the feature.

Availability rolls out gradually in supported languages and regions. If you do not see Skills yet, check chrome://version to confirm you are on a recent build. Some users enable the feature via chrome://flags by searching for Skills.

You can manage everything at chrome://skills or through the three-dot menu under Extensions and skills > Manage skills.

## Create a Skill by Chatting with Gemini

The simplest method is to describe the task in the side panel.

1. Open Chrome and click Ask Gemini to open the side panel.
2. Tell Gemini what you want. Example: “Create a skill that checks marketing drafts against our brand voice guide and lists three specific fixes.”
3. Attach any reference files (PDF, Markdown, CSV, or plain text) if needed. Supported types include .md, .html, .pdf, .csv, and .txt. Script files such as .js or .py are blocked.
4. Answer any clarifying questions Gemini asks.
5. Review the generated instructions and description, then save.

Gemini adds a description that helps it decide when the Skill fits. You can edit the Skill later by asking Gemini or opening chrome://skills/yourskills.

## Start from the Built-in Library or Import a SKILL.md File

Chrome includes a library of ready-made Skills. Type / in the side panel and choose Browse skills, or go directly to chrome://skills/browse. Filter by category or search by name. Add one, then customize it.

If you already have a SKILL.md file from another tool that supports the open agent skills format, import it:

1. Go to chrome://skills or chrome://skills/yourskills.
2. Click Create + then Upload file.
3. Select the SKILL.md file, a folder containing it, or a zip archive.

Chrome supports the required name (lowercase, numbers, hyphens, max 64 characters) and description (max 1024 characters) fields. Other specification fields are stripped on import. You can also download a Skill you created to use in compatible tools elsewhere.

![People working on laptops in a modern office](https://images.unsplash.com/photo-1681184024273-4bed17871e54?auto=format&fit=crop&w=800&q=80)

## Use a Skill Manually or Let Gemini Apply It Automatically

To run a Skill by hand:

1. Open the page you want to work on.
2. Click Ask Gemini.
3. Type / or click the + button.
4. Select the Skill.
5. Press Enter or click Send.

While the response generates, the side panel shows a label with the Skill’s name.

For automatic use, Gemini checks the Skill’s name and description first. If they match the page and your request, it loads the full instructions and any referenced files. Turn automatic application on or off for each Skill under chrome://skills by opening the Skill and toggling Activate during relevant chats.

You can also disable Skills entirely under Manage settings on the same page.

## Tips for Skills That Work Reliably

Write a description that states both what the Skill does and when to use it. “Summarize product pages into a comparison table with price, key features, and pros/cons. Use when the user asks to compare items across open tabs.” Vague descriptions mean Gemini skips the Skill.

Keep the instructions short. List the exact steps, the required output format, and common mistakes to avoid. Move long reference material (style guides, templates) into attached files so Gemini loads them only when needed.

Test on a known page first. Chrome supports up to 100 active Skills. Gemini asks for confirmation before sensitive actions such as sending email or adding a calendar event.

If you already use the Gemini AI function in Sheets for batch work, Skills offer a similar idea for browser pages. See our guide on [filling Google Sheets columns with the Gemini AI function](/blog/fill-google-sheets-columns-with-the-gemini-ai-function/) for the spreadsheet counterpart.

## Watch a Short Walkthrough

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/0nl7iVaRZCc"
    title="Gemini’s New Skills in Chrome Are INSANE! 🤯"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Skills remove the friction of retyping the same instructions. Start with one task you repeat every day—comparing product specs, rewriting drafts in a consistent voice, or summarizing research tabs—and turn it into a Skill. Review the description so Gemini can apply it when it fits, then expand from the library or import existing SKILL.md files.

Check chrome://skills after the next Chrome update to see the full set of controls. The feature continues to roll out, so the exact menus may vary slightly by version and region.

## Sources

- [Customize your Gemini in Chrome experience](https://support.google.com/chrome/answer/16988996) — Google Chrome Help
- [Build and import agent skills in Gemini in Chrome](https://developer.chrome.com/blog/skills-in-gemini-in-chrome) — Chrome for Developers, November 17, 2026
- [70 of our most helpful tips and prompts of 2026](https://blog.google/innovation-and-ai/technology/ai/google-ai-tips-2026/) — The Keyword, December 21, 2026
