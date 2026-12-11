---
title: "How to Use New Gemini Skills Updates in Chrome"
description: "Step-by-step guide to Gemini Skills in Chrome: add reference files, build by chat, and enable auto-apply for faster daily workflows."
pubDate: 2026-12-11T14:00:00
heroImage: "https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "google", "productivity", "how-to"]
noindex: false
---

Google rolled out three updates to Skills in Gemini in Chrome on December 10, 2026. You can now attach reference files to a skill, create one by chatting with Gemini, and let Gemini apply the right skill automatically when it fits the page and your request.

Skills are reusable instruction sets that teach Gemini to handle repeated web tasks the same way each time. People have already created millions of them for product comparisons, research summaries, and more.

This guide shows how to access the new features, build a skill with a reference file, turn on automatic use, and keep control over sensitive actions. All details come from Google’s official announcement.

## What the three updates change

Reference files let you attach a style guide, checklist, writing samples, or template. Gemini draws on that context every time the skill runs, so you skip long prompts.

Chat-based building means you describe the skill in plain language. Gemini asks clarifying questions and saves the finished skill. You can still use or customize skills from Chrome’s library, or import and export them in the open SKILL.md format.

Automatic use lets Gemini pick a saved skill when it matches the current page and your task. A writing-style skill activates on email drafts. A food-restrictions skill flags incompatible recipes. You control which skills can run automatically.

Before any skill is saved, Chrome scans it with VirusTotal for prompt injection, malware links, or phishing sites.

![Laptop on a desk showing a code editor and browser window](https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=800&q=80)

## How to access and manage Skills

The updates roll out to Chrome desktop users in every region and language where Gemini in Chrome is available. Update Chrome first, then sign in with your Google account.

1. Click the Ask Gemini sparkle icon at the top right of the browser window.
2. To manage skills, open the three-dot menu, go to Extensions and skills, then Manage skills. Or type chrome://skills in the address bar.
3. From there you can create, edit, turn automatic use on or off, or delete skills.
4. Type a forward slash (/) or click the plus (+) in the Gemini panel to run a skill manually.

Gemini still asks for confirmation before sensitive actions such as sending an email or adding a calendar event.

## Build a skill with a reference file

Start with a clear, repeatable task. Early testers use skills to check drafts against a brand checklist, turn open tabs into a structured brief with a personal template, or compare products against a budget.

1. Open the Gemini panel in Chrome.
2. Describe the skill you want. Example: “Create a skill called brand-check that reviews marketing drafts against our brand guide for voice, tone, and prohibited phrases.”
3. When Gemini asks for more detail, attach your reference file (PDF, Markdown, or plain text works well).
4. Answer any clarifying questions. Gemini confirms the skill name and description before saving.
5. Test it on a real page. Ask Gemini to review a draft and confirm it uses the attached guide.

You can also start from a ready-made skill in the library and customize it with your own reference files.

![Person working at a computer with multiple screens in a modern office](https://images.unsplash.com/photo-1486312338219-ce68d2c6f44d?auto=format&fit=crop&w=800&q=80)

## Turn on automatic use and stay in control

Automatic use is optional per skill. Turn it on for skills that should activate without a slash command. Leave it off for any skill that changes tone or makes judgment calls until you have tested it.

When Gemini applies a skill automatically, a label with the skill name appears while it generates the response. You can still override or run any skill manually.

Examples that work well with auto-apply:

- Writing samples skill for email and document drafts.
- Family food restrictions skill that flags recipe pages.
- Project checklist skill that reviews specs against your team template.

Keep the skill description clear about when it should run. Gemini reads that description to decide whether to apply it.

## Tips for better Skills

- Write the skill description so it states both what the skill does and when to use it.
- Attach only the reference files needed for that skill. Extra context can dilute results.
- Test on a few real pages before enabling automatic use.
- Export useful skills in SKILL.md format so you can reuse them in other compatible tools.
- Combine Skills with tab sharing (type @ or use the plus button) for multi-page tasks.

These updates sit alongside other Gemini in Chrome features such as auto-browse for multi-step web tasks. For multi-step work inside Google Workspace, see our guide on [using the Gemini agent and minis](/blog/use-gemini-agent-minis-google-workspace/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/eV222Xz4Qu4"
    title="How to Use Gemini in Chrome: Ask About Any Page and Share Tabs"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

The new Skills updates make Gemini in Chrome more practical for everyday repeatable work. Attach a reference file once, build the skill by chat, and let Gemini apply it when the page matches.

Update Chrome, open the Gemini panel, and try creating one skill with a file you already use. Official details live on the Google Chrome blog.

**Sources**

- Google Chrome blog: Get more done in Chrome with 3 updates to skills (December 10, 2026)
- TechCrunch coverage of the automatic-apply and reference-file updates
- Chrome for Developers documentation on Skills and the SKILL.md format
