---
title: "How to Use Updated Gemini Skills in Chrome"
description: "Step-by-step guide to add reference files, build skills by chatting with Gemini, and enable automatic application in Chrome for faster web tasks."
pubDate: 2026-12-11T09:30:00
heroImage: "https://images.unsplash.com/photo-1763568258498-768e67bf818e?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "how-to", "google", "productivity"]
noindex: false
---

Google rolled out three updates to Skills in Gemini in Chrome on December 10, 2026. You can now attach reference files, build a skill by chatting with Gemini, and let the browser apply a saved skill automatically when it fits the page and your request.

Skills are reusable instruction packages that live in the Gemini side panel. They run on the current tab plus any other tabs you share. The new tools make them more useful for repeated work such as checking drafts against a style guide or flagging recipes against dietary notes.

These updates are available on Chrome desktop (Mac, Windows, and ChromeOS) for personal Google accounts in regions and languages where Gemini in Chrome is supported. Managed or Enterprise accounts need an admin to enable the feature. Chrome must be up to date.

![Laptop showing code on a wooden desk with coffee](https://images.unsplash.com/photo-1763568258498-768e67bf818e?auto=format&fit=crop&w=800&q=80)

## What changed on December 10

The Chrome team announced the updates in a blog post. Reference files let a skill draw on a PDF, checklist, or writing samples without stuffing everything into the prompt. Chatting with Gemini builds the skill and asks clarifying questions. Automatic application means Gemini can pick a relevant skill without you typing a slash command.

Gemini still asks for confirmation before sensitive actions such as sending email or adding a calendar event. You can turn automatic use off for any skill. VirusTotal scans each skill for prompt injection and links to known malware or phishing sites before it is saved.

For related patterns in the Gemini app, see the guide on [stacking Gemini Skills in one chat](/blog/stack-gemini-skills-one-chat/).

## Requirements and setup

Confirm Gemini in Chrome is enabled. Click the sparkle icon in the top-right toolbar or go to Settings > AI innovations. Sign in with a personal Google account and set the browser language to a supported option (English (US) is the most common for Skills).

Update Chrome via chrome://settings/help. If Skills do not appear, check chrome://flags for a Skills flag and restart the browser. You can manage everything at chrome://skills or through the three-dot menu under Extensions and skills > Manage skills.

## Add reference files to a skill

Reference files give Gemini stable context. Common uses include a brand style guide, a family food-restriction list, a project checklist, or writing samples.

To add files while building a new skill:

1. Open the Gemini side panel.
2. Describe the repeated task and ask Gemini to create a skill.
3. Click Add attachments and select the PDF, TXT, Markdown, HTML, or CSV file.
4. Send the message. Gemini incorporates the file and saves the skill.

To add a file to an existing skill:

1. Go to chrome://skills.
2. Open the skill.
3. Choose Edit with Gemini.
4. Attach the file in the chat and tell Gemini to use it with the skill.

Gemini opens a reference file only when the skill instructions call for it. You can keep up to 100 active skills.

![Laptop with code under warm lighting](https://images.unsplash.com/photo-1794908471424-f1bd5a17605a?auto=format&fit=crop&w=800&q=80)

## Build a skill by chatting with Gemini

You no longer have to write the SKILL.md file by hand for every skill.

1. Open Gemini in Chrome on any page.
2. Explain the task. Example: "Create a skill called brand-check that reviews marketing drafts against the attached style guide and flags tone, color, and logo issues."
3. Attach any reference files.
4. Answer Gemini’s clarifying questions.
5. Review the saved skill in the side panel or at chrome://skills.

You can still customize a ready-made skill from the library, import a SKILL.md file or folder, or download a skill for use in other tools that support the open format. The Chrome for Developers blog documents the folder structure: a required SKILL.md plus optional references and assets folders.

## Enable or control automatic application

Gemini can now apply one relevant skill per request based on the page and your prompt. A label in the side panel shows which skill is running.

Examples from Google:

- A writing-samples skill automatically shapes an email draft so it sounds like you.
- A food-restrictions skill flags a recipe that does not match the family list while you plan dinners.

To control it:

1. Open chrome://skills.
2. Select a skill.
3. Toggle "Activate during relevant chats" on or off.

You can still invoke any skill manually by typing / or clicking the + button in the prompt box. A global switch under Manage settings turns Skills on or off for the whole browser.

## Practical steps for common tasks

**Style-guide check for marketing drafts**

Attach the brand PDF. Ask Gemini to create a skill that lists logo, color, and tone mismatches. Turn automatic use on. On any draft page, ask "Does this match our brand?" Gemini applies the skill.

**Research brief from open tabs**

Share several tabs. Build a skill that turns the open pages into a structured brief using your template file. Run it with / or let it apply when you ask for a summary of the research.

**Product comparison against a budget**

Attach a simple budget text file. Create a skill that compares listed products to the numbers. Gemini can surface mismatches while you browse shopping pages.

## Tips for reliable results

Keep each skill focused on one job. Broad instructions lead to unexpected automatic application. Name skills clearly so the slash menu is easy to scan.

Test a new skill on a few pages before relying on automatic use. Review the output. Skills shape the response; they do not verify facts that are not on the page or in the reference file.

If automatic application feels too aggressive, turn it off for that skill and invoke it only when needed. Confirm sensitive actions remain gated.

Skills sync across signed-in Chrome desktop devices. They are not available on Android or iOS Chrome at the time of the December 10 update.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/VwLTsRh0XAA"
    title="Gemini in Chrome: 4 Hidden Workflows"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

The December 10 updates make Skills in Gemini in Chrome faster to build and more useful on everyday pages. Attach a reference file for stable context, chat with Gemini to create the skill, and decide whether automatic application helps or gets in the way. Start with one narrow skill, test it on a few sites, and expand from there.

## Sources

- Google blog, 10 December 2026: [Get more done in Chrome with 3 updates to skills](https://blog.google/products-and-platforms/products/chrome/gemini-chrome-skills-update/)
- Chrome for Developers, 17 November 2026: [Build and import agent skills in Gemini in Chrome](https://developer.chrome.com/blog/skills-in-gemini-in-chrome)
- Google Chrome Help: [Customize your Gemini in Chrome experience](https://support.google.com/chrome/answer/16988996)
- TechCrunch, 10 December 2026: [Gemini in Chrome can now automatically apply saved AI skills](https://techcrunch.com/2026/12/10/gemini-in-chrome-can-now-automatically-apply-saved-ai-skills/)
