---
title: "How to Build and Auto-Apply Gemini Skills in Chrome"
description: "Step-by-step guide to the latest Gemini Skills updates in Chrome: add reference files, build by chat, and enable automatic application."
pubDate: 2026-12-11T14:00:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to", "google", "productivity"]
noindex: false
---

Google rolled out three updates to Skills in Gemini in Chrome on December 10, 2026. These changes make reusable AI workflows easier to build and more useful on everyday web pages.

Skills let you save prompts that run on the current tab or selected tabs. The new features add reference files for context, conversational skill creation, and automatic application when a skill matches the page and your request.

This guide walks through each update with clear steps based on the official Chrome announcement.

## What the three updates change

The updates focus on context, creation, and application.

You can now attach reference files such as style guides, checklists, or writing samples so Gemini uses them without long prompts. You can describe a skill in plain language and let Gemini build it while asking clarifying questions. Gemini can also apply a saved skill automatically when it fits the current page and task.

Chrome supports up to 100 active skills. Skills are scanned by VirusTotal before saving. Automatic use can be toggled per skill, and sensitive actions still require confirmation.

![Laptop on a desk showing a browser interface](https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=800&q=80)

## Add reference files to a skill

Reference files give Gemini persistent context for repeated tasks.

Open Gemini in Chrome by clicking the sparkle icon. Describe the skill you want and attach a file such as a PDF checklist or Markdown style guide. Gemini incorporates the file into the skill so later runs can reference it directly.

Early examples include checking marketing drafts against a brand guide, summarizing open tabs with a custom template, or comparing products against a budget document. Supported formats include PDF, CSV, TXT, HTML, and Markdown.

To add a file to an existing skill, go to chrome://skills, select the skill, choose Edit with Gemini, and attach the file in the chat.

## Build a skill by chatting with Gemini

You no longer need to write a full prompt first.

Open the Gemini side panel. Tell Gemini what the skill should do. For example: "Create a skill that extracts key points from a research page and lists action items for my role." Gemini generates the skill, asks follow-up questions, and saves it after you confirm.

You can also start from the library at chrome://skills, customize a ready-made skill, or import a SKILL.md file or folder. Skills sync across signed-in desktop Chrome devices.

This approach works for personal and work tasks. Describe the trigger clearly in the skill description so Gemini knows when to suggest or apply it.

## Turn on automatic skill application

Automatic use lets Gemini pick a matching skill without a slash command.

After saving a skill, toggle automatic use on or off in the skill settings. When enabled, Gemini checks the current page and your request. A writing-style skill activates when you ask to draft an email. A dietary-restriction skill flags recipe issues while you plan meals.

You can still trigger any skill manually by typing / or clicking the + button. Gemini requests confirmation before actions like sending email or adding calendar events.

Test automatic use on low-stakes skills first. Disable it for skills that change tone or make judgment calls until you see consistent results.

![Code editor open on a laptop screen](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## Step-by-step: create your first updated skill

1. Update Chrome to the latest version on desktop (Mac, Windows, or ChromeOS). Set the language to English (United States) if the features do not appear.
2. Click the Ask Gemini sparkle icon to open the side panel.
3. Describe the skill and attach any reference file. Example: "Build a skill called brand-check that reviews marketing copy against this style guide." Attach the PDF.
4. Answer Gemini’s clarifying questions and confirm the save.
5. Visit chrome://skills to review the skill. Toggle automatic use if desired.
6. Open a relevant page, type a request in Gemini, and observe whether the skill applies. Or type / to select it manually.

Repeat for additional skills. Import or export SKILL.md files if you use compatible tools elsewhere.

## Tips for better results

Write clear descriptions that state what the skill does and when to use it. Gemini relies on the description to decide automatic application.

Keep reference files focused. A short checklist or style guide works better than a long document that dilutes the context.

Combine skills with open tabs. Select multiple tabs when running a skill so Gemini can compare or summarize across them.

For developers building longer agent workflows, see the related guide on [5 developer tips for working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/). Those tips cover reusable skills in coding sessions that complement browser-based Skills.

Monitor the skills library for new official examples. Google continues to expand ready-made options.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/KBOA_tQ3vX8"
    title="How to Create Reusable Skills in Gemini for Chrome"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

The December 2026 Skills updates reduce the friction of building and using reusable AI workflows inside Chrome. Reference files supply lasting context, chat-based creation removes prompt engineering barriers, and automatic application surfaces the right skill at the right time.

Start with one high-frequency task, attach a relevant file, and test both manual and automatic triggers. The features roll out gradually, so update Chrome and check chrome://skills if they do not appear immediately.

**Sources**

- Google Chrome Blog: How to create Skills in Gemini in Chrome (December 10, 2026)
- Chrome for Developers: Build and import agent skills in Gemini in Chrome
- Official Gemini in Chrome skills documentation via chrome://skills
