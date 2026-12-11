---
title: "Create Gemini Skills in Chrome with Reference Files"
description: "Step-by-step guide to building Gemini Skills in Chrome, adding reference files, chatting to create them, and enabling automatic application."
pubDate: 2026-12-11T21:00:00
heroImage: "https://images.unsplash.com/photo-1746712241471-614b914f9c23?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "tutorials", "ai-tools", "productivity", "google"]
noindex: false
---

Google rolled out three updates to Skills in Gemini in Chrome on December 10, 2026. People have already created millions of these reusable workflows for repeat browser tasks. The new options let you attach reference files, build skills through conversation, and have Gemini apply the right one automatically.

Skills live in the Gemini side panel on desktop Chrome. They turn detailed instructions into one-click or automatic actions on the current page or selected tabs. This guide covers the official changes and how to use them.

## What Skills do in Gemini in Chrome

A Skill is a saved set of instructions plus optional context. When you run it, Gemini reads the open page (and any tabs you select) and follows those instructions. Common uses include comparing products across tabs, summarizing research, or checking drafts against a style guide.

You manage Skills at chrome://skills or through the three-dot menu under Extensions and skills. They sync across your signed-in desktop Chrome devices. Skills work only on desktop for now and require a personal Google account where Gemini in Chrome is available.

![Person working on a laptop viewing a webpage](https://images.unsplash.com/photo-1746712241471-614b914f9c23?auto=format&fit=crop&w=800&q=80)

## Add reference files for richer context

The first update lets you attach files such as PDFs, style guides, checklists, or writing samples directly to a Skill. Gemini draws on that material every time the Skill runs. You no longer need to paste long details into every prompt.

Early testers use this for work tasks like reviewing marketing drafts against a brand guide, turning open tabs into a structured brief with a personal template, or comparing products against a set budget. Family examples include flagging recipes that conflict with food restrictions.

To add a file while creating a new Skill, open Gemini in Chrome, describe the task, and use the attachment option in the chat. For an existing Skill, go to chrome://skills, open it, choose Edit with Gemini, attach the file, and ask Gemini to incorporate it.

## Chat with Gemini to build a Skill

You can now create Skills by describing them in plain language inside the Gemini side panel. Gemini writes the instructions, asks clarifying questions if needed, and saves the result. You can still start from Chrome's ready-made library and customize those, or import and export Skills in the open SKILL.md format.

Before any Skill is saved, Google scans it with VirusTotal. The scan checks for malicious behavior such as prompt injection, plus links to known malware, malicious domains, or phishing sites.

Open the Gemini panel, explain the repeat task you want, and let the conversation refine the Skill. Once saved, it appears in your list for manual or automatic use.

## Let Gemini apply Skills automatically

The third change enables automatic application. Gemini in Chrome checks your saved Skills (built by you, imported, or from the library) and uses a matching one when it fits the current page and your request. A writing-sample Skill can activate when you ask to draft an email. A food-restriction Skill can flag issues while you plan meals.

You control this per Skill. Turn automatic use on or off in the management screen. Manual triggering remains available: type a forward slash (/) or click the plus sign (+) in the Gemini input, then select the Skill. Gemini still asks for confirmation before sensitive actions such as sending an email or adding a calendar event.

![Modern workspace with laptop on a standing desk](https://images.unsplash.com/photo-1741279278827-847b1c81746d?auto=format&fit=crop&w=800&q=80)

## Step-by-step: create and use a Skill

1. Update Chrome to the latest version on desktop. Skills roll out gradually where Gemini in Chrome is supported.
2. Click the Ask Gemini sparkle icon to open the side panel. Sign in with your personal Google account if needed.
3. Describe the task: for example, "Create a skill that checks marketing drafts against this brand guide." Attach any reference file.
4. Answer Gemini's clarifying questions. Review the generated instructions and save.
5. Test it on a relevant page by typing / and selecting the Skill, or wait for automatic application if enabled.
6. Manage everything at chrome://skills. Toggle automatic use, edit with Gemini, download as SKILL.md, or delete.

To import an existing Skill, go to chrome://skills, choose Create, then Upload file, and select your SKILL.md, folder, or zip.

## Tips for better Skills

Keep instructions specific about the output format you want. Reference files work best when they are clear and focused—long style guides or short checklists both help.

Test automatic application on a few pages before relying on it. You can always fall back to the slash menu. For complex workflows, pair Skills with the tips in our guide on [5 developer tips for working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/).

If automatic use does not trigger, the Skill may not match the request closely enough. Edit the instructions or run it manually.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/KBOA_tQ3vX8"
    title="How to Create Reusable Skills in Gemini for Chrome"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

The December 2026 updates make Skills in Gemini in Chrome more practical for everyday repeat tasks. Reference files supply lasting context, conversational creation removes the need to write instructions by hand, and automatic application reduces extra clicks.

Start by describing one frequent browser workflow to Gemini in the side panel. Attach a relevant file if you have one, save the Skill, and enable automatic use if it fits. The official blog post from Google has the full announcement and examples.

**Sources**

- Google Blog: Get more done in Chrome with 3 updates to skills (December 10, 2026)
- Chrome Developers: Build and import agent skills in Gemini in Chrome
- Google Chrome Help: Customize your Gemini in Chrome experience
