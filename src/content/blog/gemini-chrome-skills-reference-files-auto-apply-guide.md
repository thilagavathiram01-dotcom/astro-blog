---
title: "How to Use Updated Gemini Skills in Chrome"
description: "Add reference files, build skills by chat, and auto-apply Gemini skills in Chrome for faster consistent web tasks on desktop."
pubDate: 2026-12-11T09:30:00
heroImage: "https://images.unsplash.com/photo-1522199696220-f42195d8b7fb?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "how-to", "google", "productivity"]
noindex: false
---

Google rolled out three updates to skills in Gemini in Chrome on 10 December 2026. You can now attach reference files, create a skill by chatting with Gemini, and let Gemini apply a saved skill automatically when it fits the page and your request.

Skills are reusable instruction packages. They live in the Gemini side panel on desktop Chrome (Mac, Windows, and ChromeOS). You do not need a paid plan. Sign in with a personal Google Account and keep Gemini in Chrome enabled.

These changes sit on top of the open SKILL.md format that Chrome already supports. For stacking skills inside a single Gemini chat (outside the browser), see the guide on [stacking Gemini skills in one prompt](/blog/stack-gemini-skills-one-chat/).

## What the three updates change

Reference files let a skill draw on a style guide, checklist, writing samples, or template without a long prompt every time. Chat-based creation means you describe the job and Gemini writes the skill, asking clarifying questions. Automatic application means Gemini reads the skill name and description, decides if it fits, and uses it (at most one skill per request) without you typing a slash.

You can still turn automatic use off per skill. You can still invoke any skill manually by typing `/` or clicking the plus button in the side panel. Chrome asks for confirmation before sensitive actions such as sending an email or creating a calendar event. Every skill is scanned by VirusTotal before it is saved.

Chrome supports up to 100 active skills. Skills can contain only instructions and reference files (HTML, Markdown, PDF, CSV, or TXT). Executable scripts are not allowed.

![Person working on a laptop viewing a webpage](https://images.unsplash.com/photo-1746712241471-614b914f9c23?auto=format&fit=crop&w=800&q=80)

## Add a reference file to a skill

Open the Gemini side panel (sparkle icon or Ctrl/Cmd+G). Type `/` or click the plus button, then open Manage skills (or go to chrome://skills).

Create a new skill or edit an existing one. In the skill editor you can attach files alongside the instructions. Examples Google highlights:

- A brand or style guide PDF so drafts match your voice.
- A checklist TXT or Markdown so Gemini flags missing items in a spec or draft.
- A template HTML or Markdown so open research tabs become a structured brief.

Keep the SKILL.md description precise. Gemini sees only the name and description when it decides whether to use the skill. State what the skill does and when to use it (“Use when the user asks to review a draft against the brand guide”).

Save the skill. Chrome scans it. The next time the page and your request match the description, Gemini can load the full instructions and open the reference file only if the instructions call for it.

## Build a skill by chatting

You no longer have to write SKILL.md by hand for every skill.

1. Open the Gemini side panel on any page.
2. Describe the repeated task. Example: “Create a skill called brand-check that reviews marketing drafts against this brand guide. Ask me clarifying questions if anything is unclear.”
3. Attach the reference file in the same conversation if the panel offers it.
4. Gemini proposes the skill, asks follow-ups, and saves it when you confirm.

You can also start from a ready-made skill in the library at chrome://skills, customise it, or import a SKILL.md folder or zip from another tool that uses the same format. After import, Chrome may add a short description if one is missing so automatic matching works. Review and edit that description.

Download a skill from the three-dot menu on the skills page if you want a local copy for other compatible tools.

## Turn automatic application on or off

Automatic use is on by default for new skills. Gemini applies a skill when the page content and your request match the skill’s description. It uses at most one skill per request and shows the skill name while generating the answer.

To control it:

1. Go to chrome://skills or Extensions and skills > Manage skills.
2. Open a skill and toggle automatic use.
3. Leave narrow, high-value skills on. Turn off broad ones that rewrite text you did not intend to change.

You can always force a skill by typing `/` and selecting it, even if automatic use is off.

Gemini still asks before sensitive actions. The same safeguards that apply to ordinary Gemini prompts in Chrome apply to skills.

![Laptop screen showing a webpage on a wooden desk](https://images.unsplash.com/photo-1658297063569-162817482fb6?auto=format&fit=crop&w=800&q=80)

## Practical steps for a useful skill

Write for a type of task, not one specific page. “Turn any list of closed issues into release notes using the team template” is reusable. “Write the notes for version 4.2” is not.

Tell Gemini what to look for on the current page and any shared tabs. Do not ask it to navigate away and fetch content.

Keep the instructions short. List the steps, the output format, and common mistakes. Put long material (full style guide, sample writing) in a reference file.

Example SKILL.md skeleton:

```
---
name: brand-check
description: Checks marketing drafts against brand guidelines. Use when the user asks to review, check, or validate a marketing draft or copy.
---

# Brand check

1. Read the draft on the current page and any shared tabs.
2. Compare tone, terminology, and structure against the attached brand-guide.pdf.
3. List mismatches with suggested fixes.
4. Do not rewrite the whole draft unless asked.
```

Attach brand-guide.pdf. Save. On a draft page, ask “Review this copy.” Gemini can apply the skill automatically if the description matches.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/87JpIntYzpw"
    title="Chrome Skills in 12 Minutes (One-Click Gemini Prompts)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips that keep skills reliable

Put the trigger condition in the description. A vague description means the skill never runs automatically.

Test with the manual slash command first, then enable automatic use.

Update reference files by re-uploading the whole skill folder. Chrome does not live-sync external files.

If automatic application surprises you, turn it off for that skill and invoke it only when you type `/`.

The updates are rolling out on desktop Chrome wherever Gemini in Chrome is available. Android is not included in this rollout.

## Conclusion

The December 2026 skills updates make Gemini in Chrome more practical for repeated web work. Attach the reference material once, let Gemini help you write the skill, and decide whether it should apply that skill on its own. Start with one narrow skill that uses a file you already have, confirm the output, then add automatic use if it behaves as expected.

## Sources

- Google blog, 10 December 2026: [Get more done in Chrome with 3 updates to skills](https://blog.google/products-and-platforms/products/chrome/gemini-chrome-skills-update/)
- Chrome for Developers, 17 November 2026: [Build and import agent skills in Gemini in Chrome](https://developer.chrome.com/blog/skills-in-gemini-in-chrome)
- TechCrunch, 10 December 2026: [Gemini in Chrome can now automatically apply saved AI skills](https://techcrunch.com/2026/12/10/gemini-in-chrome-can-now-automatically-apply-saved-ai-skills/)
