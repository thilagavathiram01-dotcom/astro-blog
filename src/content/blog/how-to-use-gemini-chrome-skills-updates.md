---
title: "How to Use New Gemini in Chrome Skills Features"
description: "Step-by-step guide to Gemini in Chrome skills updates: add reference files, build by chat, and enable automatic application on desktop."
pubDate: 2026-12-12T14:00:00
heroImage: "https://images.unsplash.com/photo-1758874384232-cfa79a5babf1?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "tutorials", "how-to", "ai-tools", "productivity", "google"]
noindex: false
---

Google rolled out three updates to skills in Gemini in Chrome on December 10, 2026. These changes make reusable instructions more powerful, simpler to create, and ready to apply themselves when they fit the page you are viewing.<grok type="render_inline_citation" citation_id="178" />

Skills started as saved prompts for repeat web tasks. People have built millions of them for product comparisons, research summaries, and style checks. The new tools let you attach context files, describe a skill in conversation, and turn on automatic use while you stay in control.

This guide shows how to access the updates on Chrome desktop, create a skill with a reference file, build one by chatting, and manage automatic application. All steps come from Google’s official announcement and related documentation.

## Access the Skills Updates

The updates roll out gradually on Chrome desktop across regions and languages that support Gemini in Chrome. Mobile is not included yet.<grok type="render_inline_citation" citation_id="178" />

Open Chrome and make sure it is up to date. Then try one of these entry points:

1. Click the Gemini icon or open the side panel with the keyboard shortcut (often Control+G or Command+G).
2. Ask Gemini directly: “Help me create a skill.”
3. Open the three-dot menu, choose Extensions and skills, then Manage skills. You can also type chrome://skills in the address bar.

If the new options do not appear, wait a day or two and update Chrome again. Managed enterprise accounts may see different availability depending on admin settings.

![Person working on a laptop at a desk](https://images.unsplash.com/photo-1749048574079-5d6a12e6cd0c?auto=format&fit=crop&w=800&q=80)

## Add Reference Files to a Skill

Many repeat tasks need details that do not fit in a short prompt: a brand style guide, a family allergy list, or a writing sample set. You can now attach reference files to a skill so Gemini draws on that context automatically.<grok type="render_inline_citation" citation_id="178" />

Early users already apply this for checking drafts against a checklist, turning open tabs into a structured brief with a personal template, or comparing products against a set budget.

### Steps to add a reference file

1. Open the skills manager (three-dot menu > Extensions and skills > Manage skills, or chrome://skills).
2. Create a new skill or edit an existing one.
3. Write the core instructions in the skill field.
4. Attach one or more reference files (PDF, text, or other supported formats).
5. Save the skill. Chrome scans it with VirusTotal before it is stored, checking for prompt injection, malware links, or phishing domains.<grok type="render_inline_citation" citation_id="178" />

Once saved, the skill keeps the file context available whenever you invoke it or when automatic use triggers it.

## Build a Skill by Chatting with Gemini

You no longer have to write the full instruction set yourself. Explain what you want the skill to do, and Gemini builds the skill, asking clarifying questions as needed.<grok type="render_inline_citation" citation_id="178" />

This works for new skills or for customizing ready-made ones from Chrome’s library. You can also import skills in the open SKILL.md format from other compatible tools.

### Example conversation flow

1. Open Gemini in Chrome and say: “Create a skill that checks marketing drafts against our brand guide for tone, length, and required sections.”
2. Gemini may ask: “Do you want me to flag missing sections or rewrite them?” Answer with your preference.
3. Review the generated skill text.
4. Attach the brand guide file if you have one.
5. Save. The skill is scanned and stored.

You can still edit the finished skill manually afterward. The chat path simply removes the blank-page barrier for first-time skill builders.

## Turn On Automatic Application

Gemini in Chrome can now select and apply a relevant saved skill without you typing a slash command or clicking the plus button. It looks at the current page and the task you describe.<grok type="render_inline_citation" citation_id="178" />

Examples from Google:

- You saved a skill trained on your writing samples. Next time you ask Gemini to draft an email, the skill applies and the draft matches your voice.
- You saved a skill with your family’s food restrictions. While you view a recipe page, Gemini flags incompatible ingredients.

You remain in control. Automatic use can be switched off per skill. Gemini still asks for confirmation before sensitive actions such as sending an email or creating a calendar event.<grok type="render_inline_citation" citation_id="178" />

### Manage automatic use

1. Go to Manage skills.
2. Open a skill and toggle automatic application on or off.
3. To run any skill manually, type / in the Gemini panel and select it, or click the plus sign.

The combination of reference files, chat-based creation, and optional auto-apply turns skills into persistent, context-aware helpers that reduce repeated prompting.

![Modern desk setup with laptop and monitor](https://images.unsplash.com/photo-1648554091527-890fcf687aab?auto=format&fit=crop&w=800&q=80)

## Practical Tips for Daily Use

Start with one high-frequency task. A style-check skill or a multi-tab research brief usually shows value fastest.

Keep reference files focused. A 2-page style guide works better than a 50-page brand book for most checks. Update the file when guidelines change; the skill will use the latest attached version.

Review the VirusTotal scan result if Chrome surfaces a warning. Legitimate skills from your own files or trusted libraries normally pass.

Combine skills with existing Gemini in Chrome features such as multi-tab context and Google app integrations. For deeper model tips, see our earlier guide on [working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/).

Test automatic application on a low-stakes page first. Confirm it selects the skill you expect, then expand to more workflows.

## Watch a Skills Overview

The video below demonstrates creating and running skills in Gemini in Chrome. While it predates the December 2026 updates, the core interface and slash-command method remain the same, and the new chat and file features build on that foundation.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/OcssRAYgZQY"
    title="The Lesser-Known Gemini in Chrome Feature SEOs HAVE to Try! (Skills)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

The three December 2026 updates turn skills from static saved prompts into flexible, context-rich tools. Attach a reference file so Gemini always has the latest checklist or style guide. Build the skill by describing it in chat instead of writing every line. Enable automatic application so the right skill activates when the page and task match.

Open Gemini in Chrome today, create one skill that removes a repeated step, and measure the time you save. For the latest availability and any regional differences, check the official Chrome skills page or the blog post linked below.

## Sources

- Google Chrome blog: Get more done in Chrome with 3 updates to skills (December 10, 2026)
- Chrome developer documentation on skills in Gemini in Chrome
- Google’s announcement of skills scanning via VirusTotal before save
