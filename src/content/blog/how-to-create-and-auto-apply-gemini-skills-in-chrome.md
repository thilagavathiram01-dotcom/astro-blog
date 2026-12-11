---
title: "How to Create and Auto-Apply Gemini Skills in Chrome"
description: "Step-by-step guide to building Gemini Skills in Chrome with reference files, chat builder, and automatic application on desktop."
pubDate: 2026-12-11T11:00:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "google", "productivity"]
noindex: false
---

Google’s 10 December 2026 update lets Gemini in Chrome automatically apply saved skills when relevant to the page and task, attach reference files, and build skills via chat. This guide covers practical steps for desktop Chrome.

### What changed on 10 December 2026

Skills are reusable instruction packages (name, description, and detailed steps) that Gemini can run against the active tab and any shared tabs. The three updates are:

- Reference files (PDF, Markdown, HTML, CSV, TXT, style guides, checklists, writing samples).
- Chat-based skill builder: describe the task; Gemini asks clarifying questions and saves the skill.
- Automatic application: Gemini reads skill names/descriptions first, loads full instructions only if relevant, and uses at most one skill per request. A label appears while it runs.

You can still invoke any skill manually with `/` or the `+` button. Automatic use is toggleable per skill. Gemini asks for confirmation before sensitive actions (sending email, creating calendar events). Skills are scanned by VirusTotal before saving. Limit: 100 active skills.

Updates roll out gradually on Chrome desktop in regions/languages where Gemini in Chrome is available. Managed/Enterprise accounts may need admin enablement.

### Step-by-step: create a skill with a reference file

1. Open Chrome desktop and click the **Ask Gemini** sparkle icon (or use the keyboard shortcut).
2. In the prompt box, describe the repeated task and attach your file via **Add attachments**.  
   Example: “Create and save a skill called brand-check that checks marketing drafts against this brand guide. Flag logo, colour, typography, and tone issues.”
3. Gemini asks clarifying questions, then shows a save confirmation. Review the description (this is what triggers automatic use) and click **Allow**.
4. The skill appears in the chat and in `chrome://skills`.

Accepted reference file types include PDF, CSV, TXT, HTML, Markdown, and structured-text templates. Script/code files are not supported for now.

![Person working on a laptop with productivity tools](https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=800&q=80)

### Enable or disable automatic application

1. Type `chrome://skills` in the address bar (or **More → Extensions and Skills → Manage skills**).
2. Open the skill.
3. Toggle **Activate during relevant chats**.

When automatic use is on and the page + request match the skill’s description, Gemini applies it without a `/` command. You still see a label with the skill name. To force a specific skill, type `/` followed by its name or use the `+` menu.

Global control: on the skills page click **Manage settings** and toggle **Enable Skills in Chrome**.

### Import SKILL.md or use the library

Skills use the open SKILL.md format. To import:

1. Go to `chrome://skills` → **Create +** → **Upload file**.
2. Select a SKILL.md file, folder, or ZIP.

You can also browse ready-made skills at `chrome://skills/browse` or by typing `/` then **Browse skills**. Existing skills are upgraded to the new format (instructions stay the same; a description is added).

### Practical example: brand-check skill

Attach a brand-guide PDF, then ask Gemini to save a skill that:

- Checks drafts for logo usage, colour palette, typography rules, and voice/tone.
- Flags deviations and suggests fixes.
- Uses the attached guide only when the instructions require it.

Once saved and automatic use is enabled, open a marketing draft in a tab, ask Gemini to “review this draft”, and the skill runs automatically if the description matches.

![Modern desk setup with computer for focused work](https://images.unsplash.com/photo-1460925895917-afdab827c52f?auto=format&fit=crop&w=800&q=80)

### Tips and safety notes

- Keep the skill description specific and action-oriented so Gemini knows when to apply it.
- Test manual invocation first (`/` + name).
- VirusTotal scans for prompt injection, malware links, and phishing before save.
- Gemini never acts on sensitive operations without your confirmation.
- One skill per request maximum.
- Skills work with the current page context and any tabs you share.

For stacking multiple skills in one chat or combining with Auto Browse, see [Stack Gemini Skills in One Chat](/blog/stack-gemini-skills-one-chat/) and [How to Use Gemini Auto Browse in Chrome](/blog/how-to-use-gemini-auto-browse-chrome/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/KBOA_tQ3vX8"
    title="How to Create Reusable Skills in Gemini for Chrome"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

### Conclusion

The December 2026 update makes Gemini Skills in Chrome more practical: attach real reference files, build by conversation, and let Gemini apply the right skill automatically while keeping full control via toggles and confirmations. Start with one high-value repeated task (style check, product comparison, research brief) and expand from there.

**Sources**
- [Get more done in Chrome with 3 updates to skills – Google Blog](https://blog.google/products-and-platforms/products/chrome/gemini-chrome-skills-update/)
- [Customize your Gemini in Chrome experience – Google Chrome Help](https://support.google.com/chrome/answer/16988996)
- [Build and import agent skills in Gemini in Chrome – Chrome for Developers](https://developer.chrome.com/blog/skills-in-gemini-in-chrome)
