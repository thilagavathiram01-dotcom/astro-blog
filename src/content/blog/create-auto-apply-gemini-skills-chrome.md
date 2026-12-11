---
title: "How to Create and Auto-Apply Gemini Skills in Chrome"
description: "Learn how to build Gemini Skills in Chrome with reference files, chat-based creation, and automatic application for faster web tasks."
pubDate: 2026-12-11T23:00:00
heroImage: "https://images.unsplash.com/photo-1746712241471-614b914f9c23?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "tutorials", "how-to", "google", "ai-tools"]
noindex: false
---

Google rolled out three updates to Skills in Gemini in Chrome on December 10, 2026. You can now attach reference files, chat with Gemini to build skills, and let the assistant apply the right skill automatically when it fits the page and your request.<grok type="render_inline_citation" citation_id="30" />

These changes cut the time you spend retyping the same instructions. A skill stores the exact steps and context Gemini needs, so the next time a matching task appears, the work starts faster.

![Person working on a laptop viewing a webpage](https://images.unsplash.com/photo-1746712241471-614b914f9c23?auto=format&fit=crop&w=800&q=80)

## What Skills Do in Gemini in Chrome

A skill is a reusable package of instructions that tells Gemini in Chrome how to handle a repeated web task. It can include multi-step workflows and optional reference files such as PDFs or style guides. Skills work on the active tab and any other tabs you share.<grok type="render_inline_citation" citation_id="42" />

You trigger a skill manually by typing a forward slash (/) or clicking the plus button in the Gemini side panel. The new automatic option lets Gemini choose a saved skill when the page content and your request match its purpose. You still confirm sensitive actions like sending email or adding a calendar event.

Skills are available on desktop Chrome (Mac, Windows, and Chromebook Plus) wherever Gemini in Chrome is supported. The feature is rolling out gradually, so update Chrome if you do not see the new options yet.

## The Three December Updates

### Add Reference Files

Many repeated tasks need details that do not fit cleanly in a short prompt: a brand style guide, a family allergy list, or a writing sample. You can now attach those files directly to a skill. Gemini uses them as context without forcing you to paste long text every time.<grok type="render_inline_citation" citation_id="40" />

Early users already apply this for checking marketing drafts against a checklist, turning open research tabs into a structured brief with a personal template, or comparing products across tabs against a fixed budget.

### Chat to Build a Skill

Instead of writing the full instructions yourself, open Gemini in Chrome and describe the task you want to automate. Gemini asks clarifying questions, then creates and saves the skill. You can review and edit it afterward. You can also start from a ready-made skill in the Chrome skills library or import a skill written in the open SKILL.md format.<grok type="render_inline_citation" citation_id="40" />

Before any skill is saved, Chrome scans it with VirusTotal for prompt-injection attempts, malware links, malicious domains, or phishing sites.

### Automatic Application

Once automatic use is enabled for a skill, Gemini applies it when the current page and your request match. Ask it to draft an email and a writing-sample skill can shape the tone without an extra command. Open a recipe page and a food-restriction skill can flag problem ingredients. You control automatic use per skill and can still run any skill manually.

## Step-by-Step: Create a Skill by Chatting

1. Open Chrome on desktop and click the Gemini icon in the toolbar to open the side panel.
2. Describe the repeated task in plain language. Example: “Create a skill called product-compare that lists key specs, price, and my must-have features from the open product tabs and ranks them.”
3. Answer any clarifying questions Gemini asks.
4. Review the generated skill, edit the name, description, or instructions if needed, then save it.
5. Test the skill on a real page by typing / and selecting it, or by asking a matching question if automatic use is on.

You can also create a skill manually: open chrome://skills, choose Create, and enter the instructions yourself. Or upload a SKILL.md file, a folder, or a zip that follows the open format.<grok type="render_inline_citation" citation_id="42" />

![Developer typing code on a laptop](https://images.unsplash.com/photo-1780253256194-34e5867ccb8c?auto=format&fit=crop&w=800&q=80)

## Add Reference Files to a Skill

After the skill exists, open the skills manager (chrome://skills or More > Extensions and Skills > Manage skills). Edit the skill and attach the supporting files. Supported types include plain text, PDFs, and images. Gemini draws on those files when the skill runs, so your brand voice or constraints stay consistent without extra prompting.

Keep the files focused. A short style guide or a clear list of restrictions works better than a large dump of unrelated documents.

## Turn Automatic Use On or Off

In the skills manager, open any skill and toggle automatic application. When it is on, Gemini can select that skill for matching pages and requests. When it is off, you must invoke the skill yourself with / or the plus button. This per-skill control keeps you in charge of which workflows run without an explicit command.

Gemini still asks for confirmation before actions that affect external systems, such as sending a message or creating a calendar event.<grok type="render_inline_citation" citation_id="40" />

## Practical Tips

- Start with one high-frequency task. A skill that summarizes research tabs into your preferred outline or checks product pages against a short feature list delivers value immediately.
- Test on real pages before relying on automatic mode. Confirm the skill behaves as expected, then enable auto if it fits.
- Use the skills library for ideas, then customize. Ready-made skills cover common needs; copy and adapt them rather than starting from zero.
- Export skills in SKILL.md format if you want to share them or use them in other tools that support the open specification.
- For deeper Gemini workflows on Android or other surfaces, see our guide to [developer tips for Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/nP8n-iOhauQ"
    title="Gemini Skills Explained: Find, Use, and Create Custom Skills"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Skills in Gemini in Chrome turn repeated browser tasks into one-time setups. The December 2026 updates—reference files, chat-based creation, and automatic application—make those setups faster to build and easier to run. Attach the context that matters, let Gemini draft the skill for you, and decide which ones can activate on their own. The result is less prompt rewriting and more consistent output while you stay in control of every sensitive step.

## Sources

- Google Chrome Blog: How to create Skills in Gemini in Chrome (December 10, 2026). https://blog.google/products-and-platforms/products/chrome/gemini-chrome-skills-update/
- Chrome for Developers: Build and import agent skills in Gemini in Chrome. https://developer.chrome.com/blog/skills-in-gemini-in-chrome
- Google Chrome Help: Customize your Gemini in Chrome experience. https://support.google.com/chrome/answer/16988996
