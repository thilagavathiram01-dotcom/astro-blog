---
title: "How to Create Skills in Gemini for Chrome"
description: "Step-by-step guide to building Skills in Gemini for Chrome, attaching reference files, and enabling automatic application for web tasks."
pubDate: 2026-12-15T12:00:00
heroImage: "https://images.unsplash.com/photo-1746712241471-614b914f9c23?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "google", "how-to"]
noindex: false
---

Repeating the same instructions for Gemini in Chrome slows down everyday web work. Skills fix that by letting you save reusable instructions that Gemini applies consistently across pages.

Google rolled out three updates on December 10, 2026. You can now attach reference files to Skills, build them through conversation, and let Gemini apply the right Skill automatically when it fits the page and your request. These changes work on desktop Chrome where Gemini in Chrome is available.

This guide shows how to create Skills, add context with files, control automatic use, and run them manually.

## What Skills do in Gemini for Chrome

Skills are reusable instruction packages. They guide Gemini to complete specific tasks the same way each time. Examples include checking drafts against a style guide, comparing products against a budget, or turning open tabs into a structured brief with your template.

Each Skill has a name and description. Gemini first checks only those to decide relevance. If a Skill fits, it loads the full instructions. It uses at most one Skill per request. Before saving a Skill, Chrome scans it with VirusTotal for issues such as prompt injection or links to known malware.

You manage Skills at chrome://skills or through the three-dot menu under Extensions and skills then Manage skills.

![Person working on a laptop viewing a webpage](https://images.unsplash.com/photo-1746712241471-614b914f9c23?auto=format&fit=crop&w=800&q=80)

## Create a Skill by chatting with Gemini

The simplest method is to describe the task in the Gemini side panel.

1. Open Chrome on desktop and click the Ask Gemini button in the top-right corner. The side panel opens next to your current page.
2. Tell Gemini what you want. For example: "Create a skill called brand-check that reviews marketing drafts against our style guide."
3. Answer any follow-up questions Gemini asks. It refines the instructions based on your answers.
4. Attach reference files if needed. Click the attachment option and upload a PDF, Markdown, HTML, CSV, or text file. Gemini saves the Skill once it has the details.

You can also start from a ready-made Skill in the library and customize it through chat. The library includes options for summarizing videos, maximizing protein in recipes, or evaluating job listings.

Test the new Skill on a sample page before relying on it. Review the generated instructions at chrome://skills and edit them if they need tighter rules.

## Add reference files for better context

Many repeated tasks depend on details that do not fit in a short prompt. A marketing style guide, family dietary restrictions, or personal writing samples are common cases.

Attach these as reference files when you create or edit a Skill. Gemini draws on the file only when the instructions call for it. This keeps the main prompt short while giving consistent results.

Supported file types include Markdown, HTML, PDF, CSV, and plain text. Scripts or code files are blocked for safety.

To add a file to an existing Skill:

1. Go to chrome://skills.
2. Select the Skill.
3. Choose Edit with Gemini.
4. Attach the file in the chat and ask Gemini to incorporate it.

Early users apply this for work checklists, research templates, and product comparisons against a fixed budget.

![Laptop displaying a website on a wooden desk](https://images.unsplash.com/photo-1658297063569-162817482fb6?auto=format&fit=crop&w=800&q=80)

## Let Gemini apply Skills automatically

Gemini can now select and run a saved Skill when it matches the page and your request. If you have a writing-style Skill based on sample emails, the next time you ask Gemini to draft a message it applies that Skill without extra instructions. A dietary Skill flags recipe pages that conflict with saved restrictions.

Automatic use is optional per Skill. Open Manage skills, select the Skill, and toggle Activate during relevant chats on or off. Skills with the toggle off still run when you choose them manually.

Gemini asks for confirmation before sensitive actions such as sending an email or creating a calendar event. This keeps you in control even when automatic application is active.

Turn automatic use off for Skills that involve judgment calls or external actions until you confirm they behave as expected on real pages.

## Run Skills manually with the slash command

You can trigger any Skill on demand.

1. Open the Gemini side panel.
2. Type a forward slash (/) in the prompt box or click the plus button.
3. Select the Skill from the list or start typing its name.
4. Press Enter or click Send. Gemini runs the instructions on the current page or selected tabs.

This works for both custom Skills and ones from the library. Use it when you want a specific Skill instead of waiting for automatic matching.

## Import and export with SKILL.md

Skills use the open SKILL.md format. This lets you move them between compatible tools.

A basic SKILL.md includes metadata and instructions:

```
---
name: brand-check
description: Reviews marketing drafts against the team style guide. Use when checking or validating content.
---

Check the draft against the attached brand-guide.pdf. Flag inconsistencies in tone, terminology, and structure. Suggest specific fixes.
```

To import:

1. Open chrome://skills.
2. Click Create then Upload file.
3. Select a SKILL.md file, a folder containing one, or a zip archive.

You can also download existing Skills in the same format from the manager. This supports sharing across teams or moving workflows to other agents that accept the format.

For developers building agent systems, see the related guide on [5 developer tips for working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/). Reflecting on sessions and capturing lessons in reusable skills is one of the recommended practices.

## Practical tips for effective Skills

Keep each Skill focused on one clear job. A Skill that compares products against a budget produces better results than one that simply "helps with shopping."

Write a precise description. Gemini uses the name and description first to decide relevance. Include when the Skill should apply so automatic matching works reliably.

Specify the output format. Ask for a table with columns, a list of five bullets, or a short email draft. Fixed formats make results easier to review and reuse.

Test automatic application on pages where you expect the Skill to trigger and on pages where it should not. Adjust the description or turn automatic use off if matching is too broad.

Review saved Skills periodically. Update reference files when style guides or checklists change. Delete Skills you no longer need.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/KBOA_tQ3vX8"
    title="How to Create Reusable Skills in Gemini for Chrome"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Skills in Gemini for Chrome turn one-time instructions into reliable workflows. Chat with Gemini to build them, attach reference files for consistent context, and let automatic application handle matching tasks. Manual control with the slash command remains available for precise use.

Start with one repeated task you do in the browser. Describe it to Gemini, add any reference file, and test the Skill on a few pages. Manage everything from chrome://skills. The updates are rolling out gradually on desktop Chrome.

**Sources**

- Google Chrome Blog: How to create Skills in Gemini in Chrome (December 10, 2026)
- Chrome for Developers: Build and import agent skills in Gemini in Chrome
- Google Help Center documentation on managing Skills
