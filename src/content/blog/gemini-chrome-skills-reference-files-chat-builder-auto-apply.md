---
title: "Gemini in Chrome Skills Get Reference Files, Chat Builder & Auto-Apply"
description: "Google’s Dec 10 2026 Gemini in Chrome update adds reference files, chat-based skill creation, and automatic skill application for desktop users."
pubDate: 2026-12-11T10:00:00
heroImage: "https://images.unsplash.com/photo-1746712241471-614b914f9c23?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "google", "productivity"]
noindex: false
---

Google rolled out three practical upgrades to skills in Gemini in Chrome on December 10, 2026. You can now attach reference files, build skills by chatting with Gemini, and let the model apply the right skill automatically when it fits the page and your request.

Skills launched earlier in 2026 as reusable instruction packages for repeat browser tasks. Millions of people already use them to compare products, summarize research, or draft content. The latest changes remove friction around context, creation, and invocation.

These updates reach Chrome desktop users in every region and language where Gemini in Chrome is available. Android support is not mentioned in the announcement.

![Person working on a laptop viewing a webpage](https://images.unsplash.com/photo-1746712241471-614b914f9c23?auto=format&fit=crop&w=800&q=80)

## What the three updates change

The official Chrome blog post by Product Manager Hafsah Ismail outlines the features clearly.

First, reference files. Attach PDFs, Markdown, HTML, CSV, or plain text documents to a skill. Gemini draws on that material when the skill runs, so you avoid pasting long style guides or checklists into every prompt. Examples include checking marketing drafts against a brand guide, turning open tabs into a structured brief with your own template, or comparing products against a personal budget.

Second, chat-based creation. Describe the task you want the skill to handle. Gemini asks clarifying questions and builds the skill for you. You can still start from Chrome’s skills library, customize existing ones, or import skills in the open SKILL.md format.

Third, automatic application. Gemini now evaluates your saved skills (custom, imported, or from the library) against the current page and your request. When a match exists, it applies the skill without you typing a slash or clicking the plus button. You can disable automatic use per skill. Sensitive actions such as sending email or adding a calendar event still require confirmation.

Chrome supports up to 100 active skills. Every skill is scanned by VirusTotal before it is saved, checking for prompt injection, malware links, malicious domains, and phishing sites. Scripts and executable code files are not supported.

## How Gemini decides which skill to use

The Chrome for Developers guide explains the selection process in three stages.

For each request, Gemini sees only the name and description of your skills. The description must state what the skill does and when to use it. If one fits, Gemini reads the full SKILL.md instructions. It opens a reference file only when the instructions call for it. At most one skill runs per request.

A clear description is the most important part of a skill. Vague wording means the skill stays unused even when the context matches.

## Step-by-step: create a skill with a reference file

1. Open Chrome on desktop and click the Ask Gemini sparkle icon to open the side panel.
2. Describe the repeated task and ask Gemini to create a skill. Attach the reference file (for example a PDF style guide) during the conversation.
3. Answer any clarifying questions Gemini asks.
4. Review the generated skill, edit the description if needed so it clearly states the trigger conditions, and save it.
5. Visit chrome://skills or go to Extensions and skills > Manage skills to confirm the skill appears and to toggle automatic use.

To invoke manually later, type / in the Gemini prompt box or click the + button and select the skill.

## Tips for skills that run reliably

- Write the description so it names both the action and the trigger: “Checks marketing drafts against the brand guide. Use when the user asks to review, check, or validate a marketing draft.”
- Keep instructions short and move long reference material into attached files.
- Design skills for a type of task rather than one specific page or document.
- Test automatic application on a relevant page before relying on it daily.
- Review and edit any descriptions Chrome auto-generates for older skills.

If you already manage skills in the Gemini app, the same SKILL.md format works here and can be downloaded for use in other compatible tools. For broader skill creation guidance, see our earlier walkthrough on [creating Gemini skills for reusable tasks](/blog/how-to-create-gemini-skills-for-reusable-tasks/).

![Modern desk setup with laptop and monitor](https://images.unsplash.com/photo-1742199009963-c028d0c5a603?auto=format&fit=crop&w=800&q=80)

## Practical examples

- Brand-check skill: attach a company style guide PDF. When you ask Gemini to review a draft on the current page, it flags deviations automatically.
- Research brief skill: attach a Markdown template. Open several source tabs, ask for a brief, and Gemini structures the output to match your template.
- Writing-voice skill: attach sample emails or posts. Future draft requests adopt that voice without extra prompting.
- Meal-planning skill: attach a list of family food restrictions. Gemini flags incompatible recipes while you browse cooking sites.

These patterns match the use cases Google highlighted in the announcement.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/KBOA_tQ3vX8"
    title="How to Create Reusable Skills in Gemini for Chrome"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

The December 10 updates make skills in Gemini in Chrome more useful for everyday repeated work. Reference files reduce prompt length, chat creation lowers the barrier to getting started, and automatic application removes an extra click when the context is clear. You stay in control through per-skill toggles and confirmation steps for sensitive actions.

Open the Gemini side panel, try building one skill from a conversation with a relevant file attached, and test whether it triggers on a matching page. The rollout is already underway on desktop.

## Sources

- Google Chrome blog: Get more done in Chrome with 3 updates to skills (December 10, 2026)
- Chrome for Developers: Build and import agent skills in Gemini in Chrome
- Coverage confirming the desktop rollout and VirusTotal scanning
