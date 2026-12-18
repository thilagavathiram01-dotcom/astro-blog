---
title: "Create Gemini Skills in Chrome: Reference Files & Auto-Use"
description: "Step-by-step guide to creating, managing, and auto-applying Skills in Gemini for Chrome with reference files for productivity."
pubDate: 2026-12-18T10:00:00
heroImage: "https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "productivity", "google"]
noindex: false
---

Repeating the same instructions for Gemini in Chrome wastes time. Skills solve that by storing reusable instructions you can trigger on any page.

Google rolled out three updates on December 10, 2026. You can now attach reference files, build skills by chatting with Gemini, and let the assistant apply the right skill automatically when it fits the page and your request. These changes work on Chrome desktop in every region and language that supports Gemini in Chrome.

This guide shows how to create your first skill, add context with files, control automatic use, and keep everything under your control.

![Person working on a laptop at a wooden desk](https://images.unsplash.com/photo-1486312338219-ce68d2c6f44d?auto=format&fit=crop&w=800&q=80)

## What Skills Do in Gemini for Chrome

A skill is a saved set of instructions. Gemini reads the name and description first. If they match the current page and your request, it loads the full instructions. Reference files load only when the instructions call for them.

People use skills for product comparisons, research briefs, style checks, and everyday decisions. Early testers attached style guides, family food restrictions, and templates. Before any skill saves, VirusTotal scans it for prompt injection and links to known malware or phishing sites.

You stay in control. Gemini asks before sensitive actions such as sending email or adding a calendar event. You can turn automatic use off for any skill.

## Requirements Before You Start

You need the latest Chrome on desktop (Mac, Windows, or Chromebook Plus). Sign in with a personal Google account and turn on Gemini in Chrome. Managed work or school accounts may need admin approval.

Open the Gemini side panel by clicking Ask Gemini near the top of the browser. Or type chrome://skills in the address bar to reach the manager.

## How to Create a Skill by Chatting

The simplest path is to describe the task to Gemini.

1. Open the Gemini side panel in Chrome.
2. Tell Gemini what the skill should do. Example: "Create a skill that summarizes any news article on the current page in five bullets, lists the sources, and explains why it matters in two sentences."
3. Answer any clarifying questions Gemini asks.
4. Review the draft instructions and save.

Gemini builds the skill and stores it. You can edit it later from the skills manager or by asking Gemini to revise it.

You can also start from Chrome’s built-in library. Type / in the side panel, browse skills, and customize one.

## Add Reference Files for Extra Context

Reference files give Gemini details that do not fit in a short prompt. Supported types include Markdown, PDF, CSV, plain text, and HTML. Scripts are not allowed.

Attach a file while chatting to create a skill, or edit an existing one. In the manager (chrome://skills or Chrome menu → Extensions and skills → Manage skills), open the skill, choose Edit with Gemini, attach the file, and ask Gemini to incorporate it.

Example uses: a brand style guide for checking marketing drafts, a budget spreadsheet for product comparisons, or a template for research briefs.

## Turn Automatic Use On or Off

Gemini can now pick and apply a saved skill when it matches the page and your task. A writing-style skill activates the next time you ask for an email draft. A food-restriction skill can flag unsuitable recipes while you plan meals.

Control it per skill:

1. Go to chrome://skills or the Manage skills page.
2. Open the skill.
3. Toggle "Activate during relevant chats" off if you prefer manual use only.

You can still run any skill by typing / in the Gemini panel and selecting it, or by clicking the plus button.

At chrome://skills you can also open Manage settings to enable or disable skills overall.

![Laptop showing a website on a wooden desk](https://images.unsplash.com/photo-1658297063569-162817482fb6?auto=format&fit=crop&w=800&q=80)

## Import and Export with SKILL.md

Skills use the open SKILL.md format. A basic file looks like this:

```
---
name: news-summary
description: Summarizes the current page news article in five bullets plus sources and a short relevance note.
---

Summarize the article on the active page.
List key points in five bullets.
Name sources mentioned.
End with two sentences on why it matters.
```

Name must be lowercase letters, numbers, and hyphens, up to 64 characters. Description is required, up to 1,024 characters, and should say what the skill does and when to use it.

To import: open chrome://skills, click Create, then Upload file. Choose the SKILL.md, a folder, or a zip. Chrome strips some optional fields on import.

You can download a skill to use in other tools that support the format.

## Tips for Better Results

Give each skill one clear job. "Summarize a product page against my budget" works better than a vague request.

Write a strong description so automatic matching succeeds. Include the output format you want: a table, five bullets, or a short email.

Test on a real page before relying on it. Review the generated instructions. Gemini can make mistakes, so verify important outputs.

For related Gemini productivity ideas, see our guide on [agentic Gemini Live on Android and iOS](/blog/agentic-gemini-live-android-ios-guide/).

## Watch a Walkthrough

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/0nl7iVaRZCc"
    title="Gemini’s New Skills in Chrome Are INSANE!"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Skills turn repeated instructions into one-click or automatic actions inside Chrome. The December 2026 updates make them easier to build and more useful with reference files and automatic matching.

Start by chatting with Gemini to create one skill for a task you do often. Attach a reference file if the task depends on specific details. Toggle automatic use according to how much control you want. You can always invoke a skill manually with the slash key.

These features roll out gradually on desktop Chrome. Update the browser, open the Gemini panel, and try building your first skill today.

## Sources

- [Google Blog: Get more done in Chrome with 3 updates to skills](https://blog.google/products-and-platforms/products/chrome/gemini-chrome-skills-update/)
- [Chrome Developers: Build and import agent skills in Gemini in Chrome](https://developer.chrome.com/blog/skills-in-gemini-in-chrome)
- [Google Chrome Help: Customize your Gemini in Chrome experience](https://support.google.com/chrome/answer/16988996)
