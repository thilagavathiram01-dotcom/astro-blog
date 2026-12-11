---
title: "Practical Guide to Gemini Skills Updates in Chrome"
description: "Step-by-step how-to for the December 2026 Gemini in Chrome Skills updates: add reference files, build by chat, and enable automatic application for daily productivity."
pubDate: 2026-12-11T22:05:00
heroImage: "https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "tutorials", "ai-tools", "productivity", "google", "how-to"]
noindex: false
---

Google released three practical upgrades to Skills in Gemini in Chrome on December 10, 2026. These changes turn reusable prompts into smarter, context-aware tools that work better with everyday browsing.

Skills are saved instruction sets that run on the current page or selected tabs. The updates let you attach reference files, create skills through conversation, and have Gemini apply the right skill automatically when it matches your task.

This guide shows exactly how to use each feature on desktop Chrome with real examples for work and personal tasks.

## Access the new Skills features

Open Gemini in Chrome by clicking the sparkle icon in the top-right corner. You can also go to chrome://skills or choose Extensions and skills > Manage skills from the three-dot menu.

The updates roll out gradually on Chrome desktop (Windows, Mac, and ChromeOS) in every region and language that supports Gemini in Chrome. Update Chrome to the latest version if the options do not appear. Skills require a personal Google account and are not yet available on mobile.

![Programmer working at a multi-monitor desk](https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=800&q=80)

## Add reference files for lasting context

Many repeated tasks need details that do not fit in a short prompt. A marketing style guide, family dietary list, or writing samples are hard to retype each time.

Now attach those files directly to a skill. Gemini uses them as context whenever the skill runs.

Supported formats include PDF, Markdown, CSV, plain text, and HTML. Code files are not allowed. Chrome scans every skill with VirusTotal before saving to check for prompt injection, malware links, malicious domains, or phishing sites.

Example: Create a brand-check skill. Open Gemini, say "Create a skill called brand-check that reviews marketing drafts against this brand guide," and attach your PDF. Later, when you ask Gemini to review copy on a page, the skill applies the guide automatically or on demand.

To add a file to an existing skill, go to chrome://skills, select the skill, choose Edit with Gemini, and attach the file in chat.

## Build skills by chatting with Gemini

Writing perfect prompts used to be the main barrier. Now describe what you want and Gemini builds the skill.

Open the Gemini side panel. Type something like: "Build a skill that turns open research tabs into a structured brief using my template." Gemini asks clarifying questions, generates the skill, and saves it after you confirm.

You can also start from Chrome’s skills library, customize a ready-made skill, or import and export in the open SKILL.md format. A skill needs a name (lowercase, hyphens, up to 64 characters) and a description (up to 1,024 characters) that explains what it does and when to use it.

This conversational method works well for personal workflows. For developers who also use agent skills in coding tools, the SKILL.md format lets you move skills between environments. See related tips in our [guide on working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/).

## Enable automatic skill application

The biggest productivity gain comes from automatic use. Gemini can apply a saved skill when it matches the page and your request without you typing a slash command.

After saving a skill, toggle automatic use on or off in its settings at chrome://skills. When on, Gemini checks the current page and your message. A writing-sample skill activates when you ask to draft an email. A dietary-restriction skill flags recipe issues while you plan meals.

You stay in control. Turn automatic use off for any skill. Trigger any skill manually by typing / or clicking the + button. Gemini still asks for confirmation before sensitive actions such as sending email or adding a calendar event.

Start with one or two high-value skills on automatic. Test them on low-stakes pages first. A label in the side panel shows which skill is active.

![Laptop displaying code on a desk with glasses nearby](https://images.unsplash.com/photo-1763568258187-a0d90864ed66?auto=format&fit=crop&w=800&q=80)

## Practical productivity examples

These workflows show the updates in action.

**Brand-check drafts:** Attach your style guide PDF to a skill. Ask Gemini to review a blog post or email on the current tab. The skill checks tone, terminology, and formatting against the guide and suggests fixes.

**Recipe filtering:** Upload a simple text file listing family food restrictions. When you open a recipe page and ask Gemini to check it, the skill flags conflicting ingredients automatically if auto-use is enabled.

**Tab-to-brief:** Create a skill that summarizes selected open tabs into a structured research brief using your preferred template. Attach the template file. Select multiple tabs, describe the goal, and Gemini applies the skill to produce a clean summary.

Each example reduces repeated typing and keeps context consistent across sessions. Skills sync across signed-in desktop devices.

## Step-by-step: create and use your first skill

1. Update Chrome and open the Gemini side panel with the sparkle icon.
2. Describe the skill clearly and attach any reference file. Example: "Create a skill that extracts key points and action items from a long article for my role."
3. Answer Gemini’s questions and confirm the save. VirusTotal scans it automatically.
4. Visit chrome://skills. Review the name and description. Toggle automatic use if it fits your workflow.
5. Open a relevant page. Type a natural request in Gemini. Watch for the skill label if automatic use is on, or type / to select it manually.
6. Edit later via Edit with Gemini or download the SKILL.md file for use elsewhere.

Repeat for additional skills. Chrome supports up to 100 active skills.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/KBOA_tQ3vX8"
    title="How to Create Reusable Skills in Gemini for Chrome"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for reliable results

Write descriptions that include both what the skill does and when to use it. Gemini relies on the description to decide automatic application.

Keep reference files focused and short. A concise checklist or style guide produces better results than a long document.

Test automatic use on skills you understand well. Disable it for tasks that require strong personal judgment until you trust the results.

Combine skills with multiple tabs when comparing products or summarizing research. Select the tabs before running the skill.

Check chrome://skills regularly. The library grows with ready-made options you can customize.

## Conclusion

The December 2026 Skills updates make Gemini in Chrome more practical for daily work. Reference files supply lasting context, chat-based creation removes prompt barriers, and automatic application surfaces the right skill at the right time while keeping you in control.

Start with one repeated task that benefits from a reference file. Build it through chat, test both manual and automatic triggers, and expand from there. The features roll out gradually, so update Chrome and check chrome://skills if they do not appear immediately.

**Sources**

- [Get more done in Chrome with 3 updates to skills – Google Blog](https://blog.google/products-and-platforms/products/chrome/gemini-chrome-skills-update/)
- [Build and import agent skills in Gemini in Chrome – Chrome for Developers](https://developer.chrome.com/blog/skills-in-gemini-in-chrome)
- [Customize your Gemini in Chrome experience – Google Chrome Help](https://support.google.com/chrome/answer/16988996)
