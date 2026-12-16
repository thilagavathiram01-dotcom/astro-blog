---
title: "How to Create Skills in Gemini for Chrome"
description: "Step-by-step guide to creating, managing, and auto-applying reusable Skills in Gemini for Chrome, including reference files and SKILL.md imports."
pubDate: 2026-12-16T14:00:00
heroImage: "https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "google", "productivity"]
noindex: false
---

Repeating the same instructions for Gemini in Chrome wastes time. Skills solve that by storing reusable instructions you can trigger on any page.

Google rolled out three updates on December 10, 2026. You can now attach reference files, build skills by chatting with Gemini, and let the model apply the right skill automatically when it fits the page and your request. Skills work on the active tab and can pull from multiple open tabs.

This guide shows how to create them, add context, control automatic use, and import or export in the open SKILL.md format.

## What Skills do in Gemini for Chrome

Skills are reusable instruction packages. At minimum they contain a name, a description, and the steps Gemini should follow. You can add optional reference files such as a style guide, budget list, or template.

When you run a skill, Gemini reads the content of the current page (and any tabs you select) and applies your saved instructions. Google scans new skills with VirusTotal before they are saved to check for prompt injection and known malicious links.

You need the latest version of Chrome, Gemini in Chrome enabled in a supported language and region, and a personal Google account. Skills are not available on managed or Enterprise accounts unless an administrator enables them. Updates are rolling out gradually.

![Laptop on a desk showing a code editor](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Create a skill by chatting with Gemini

The simplest method is conversational.

1. Open Chrome and click the Ask Gemini button in the top-right corner.
2. Describe the repeatable task. For example: “Create a skill called product-compare that compares the items on the open tabs against a $200 budget and lists the three best options with links.”
3. Attach any reference files with the Add attachments button if you want Gemini to use them.
4. Answer any clarifying questions Gemini asks.
5. Review the skill it generates and confirm to save it.

Gemini writes the name, description, and instructions for you. You can edit them later. The same chat also works if you start from a ready-made skill in the library and ask Gemini to customize it.

## Add reference files for better results

Reference files give Gemini persistent context without forcing you to paste long text every time. Supported types include HTML, Markdown, PDF, CSV, and plain text. Scripts and code files are not allowed.

To add files to a new skill, attach them in the chat while you describe the skill. For an existing skill:

1. Type chrome://skills/yourskills in the address bar.
2. Open the skill.
3. Click Edit with Gemini.
4. Attach the file and ask Gemini to include it.

Early users already apply this for checking marketing drafts against a brand guide, turning research tabs into a structured brief with a personal template, or comparing products against a family budget.

## Let Gemini apply skills automatically

After the December 10 update, Gemini can choose a relevant skill on its own when the page and your request match the skill’s description. If you have a skill based on your writing samples, asking Gemini to draft an email can trigger it automatically. A food-restrictions skill can flag unsuitable recipes while you browse.

You stay in control. Gemini still asks for confirmation before sensitive actions such as sending email or adding a calendar event. You can turn automatic use off for any skill:

1. Go to chrome://skills.
2. Open the skill.
3. Turn off “Activate during relevant chats.”

You can still call that skill manually at any time by typing / followed by its name.

![Person working at a computer with multiple screens](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## Run a skill manually and browse the library

To run a skill yourself:

1. Click Ask Gemini.
2. Type / or click the plus button in the prompt box.
3. Select the skill.
4. Press Enter.

Chrome includes a library of ready-made skills. Type / then click Browse skills, or go directly to chrome://skills/browse to filter by category or search by name. Hover over any skill to see what it does. You can add one and then edit it.

## Import, export, and manage skills

Skills use the open SKILL.md format so you can move them between compatible tools. A minimal SKILL.md looks like this:

```
---
name: product-compare
description: Compare products on open tabs against a fixed budget and return the top three options with links.
---

Compare the products shown on the current and selected tabs.
Use the attached budget file if present.
Return a short list of the three best matches with prices and links.
```

Name must be lowercase letters, numbers, and hyphens, up to 64 characters. Description is required and up to 1,024 characters.

To import:

1. Go to chrome://skills.
2. Click Create + then Upload file.
3. Select a SKILL.md file, a skill folder, or a zip.

You can download a skill from the same page to share it. To edit or delete, open chrome://skills/yourskills, select the skill, and choose Edit with Gemini, Edit manually, or More > Delete.

A master switch under Manage settings lets you turn Skills in Chrome on or off entirely.

## Tips for better skills

Keep each skill focused on one job. A clear description helps automatic selection work. Specify the exact output format you want (table, five bullets, short email). Test on a representative page before relying on it daily. Combine skills with the broader Gemini agent features covered in our guide to [using the new Gemini agent for daily productivity](/blog/how-to-use-gemini-agent-for-daily-productivity/).

Watch the short walkthrough below for a visual of the slash menu and creation flow.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/KBOA_tQ3vX8"
    title="How to Create Reusable Skills in Gemini for Chrome"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Skills turn repeated Gemini prompts into one-click or automatic actions inside Chrome. Create them by chatting, attach reference files for lasting context, and decide which ones run automatically. Start with one task you do every week, save the skill, and measure the time you save on the next run.

## Sources

- [How to create Skills in Gemini in Chrome](https://blog.google/products-and-platforms/products/chrome/gemini-chrome-skills-update/) — Google Blog, December 10, 2026
- [Build and import agent skills in Gemini in Chrome](https://developer.chrome.com/blog/skills-in-gemini-in-chrome) — Chrome for Developers
- [Customize your Gemini in Chrome experience](https://support.google.com/chrome/answer/16988996) — Google Chrome Help
