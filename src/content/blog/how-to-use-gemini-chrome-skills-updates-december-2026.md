---
title: "How to Use December 2026 Gemini in Chrome Skills Updates"
description: "Step-by-step guide to the three Gemini in Chrome skills updates from December 10, 2026: add reference files, build by chat, and auto-apply skills."
pubDate: 2026-12-13T19:30:00
heroImage: "https://images.unsplash.com/photo-1664575602276-acd073f104c1?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "google", "how-to"]
noindex: false
---

Google rolled out three updates to skills in Gemini in Chrome on December 10, 2026. Skills are reusable instruction sets that help you run the same tasks on web pages without retyping long prompts. People have created millions of them since the April launch for jobs like comparing products or summarizing research.

The new features let you attach reference files to a skill, create a skill by chatting with Gemini, and let Gemini apply a saved skill automatically when it fits the page and your request. All three are rolling out gradually on Chrome desktop (Mac, Windows, and Chromebook Plus) in regions and languages where Gemini in Chrome is available. Update Chrome and check the skills manager if you do not see them yet.

This guide shows how to use each update with official steps from Google.



![Person working at a desk with a laptop and documents](https://images.unsplash.com/photo-1664575602276-acd073f104c1?auto=format&fit=crop&w=800&q=80)



## What the three updates change

Skills previously stored a name and a saved prompt. You invoked them by typing a forward slash (/) or clicking the plus button in the Gemini side panel. The December updates expand that:

- **Reference files.** Attach files such as a style guide, checklist, writing samples, or template next to the instructions. Gemini draws on that context without a long prompt.
- **Build by chat.** Describe what you want the skill to do. Gemini drafts it and asks clarifying questions. You can also customize skills from Chrome’s library or import/download them in the open SKILL.md format.
- **Automatic use.** Gemini applies a saved skill (one you built, imported, or added from the library) when it matches the page you are viewing and the task. You can turn automatic use on or off for each skill. Gemini still asks for confirmation before sensitive actions such as sending an email or adding a calendar event.

Chrome supports up to 100 active skills. Before a skill is saved, it is scanned by VirusTotal for issues such as prompt injection or links to known malware.

If you are still migrating from Gems, see [Gemini Gems to Skills: How to Prepare Before Nov 17](/blog/gemini-gems-to-skills/) for the parallel changes in the Gemini app.

## Step 1: Update Chrome and open the skills manager

1. Update Chrome to the latest version on a Mac, Windows computer, or Chromebook Plus. Go to `chrome://settings/help` to check.
2. Sign in with your Google Account and confirm Gemini in Chrome is available.
3. Open the Gemini side panel by clicking the sparkle icon in the toolbar.
4. Type `/` or click the plus button to open the skills picker, or go to Chrome’s three-dot menu → **Extensions and skills** → **Manage skills**. You can also visit `chrome://skills`.

If the new options are missing, wait a day or two for the gradual rollout and check again after updating.

## Step 2: Add reference files to a skill

Reference files give Gemini persistent context. Early testers use them to check drafts against a style guide, turn open tabs into a structured brief with a personal template, or compare products against a budget.

1. In the skills manager or while creating a skill, look for the option to attach files alongside the instructions.
2. Upload a PDF, text file, CSV, or other supported document (style guide, checklist, writing samples).
3. Save the skill. Gemini will reference the attached files whenever the skill runs.

Test it on a real page. For example, open a product page and ask Gemini to compare it against your budget file. The skill should use the numbers from the file instead of requiring you to restate them.



![Close-up of hands typing on a laptop keyboard](https://images.unsplash.com/photo-1587659562169-0274b0cdc1a4?auto=format&fit=crop&w=800&q=80)



## Step 3: Build a skill by chatting with Gemini

You no longer have to write the full instructions yourself.

1. Open the Gemini side panel in Chrome.
2. Tell Gemini what you want: “Create a skill that drafts email replies in my usual tone using the writing samples I attach, and flags any missing action items.”
3. Answer Gemini’s clarifying questions.
4. Review the draft skill, attach any reference files, and save it.

You can also start from a ready-made skill in Chrome’s library and customize it the same way. Once saved, download it as a SKILL.md package if you want to use the same instructions in other compatible tools.

## Step 4: Turn on automatic use and stay in control

Automatic use is the change most people will notice first.

1. Open the skills manager.
2. Find the skill and toggle automatic use on or off. Leave it on for background checks (recipe flags, writing style). Turn it off for skills you prefer to start manually with `/` or `+`.
3. Browse a page that matches the skill. Ask Gemini a related question. It should apply the skill without you naming it.

Google’s examples: a writing-sample skill kicks in when you ask for an email draft; a food-restrictions skill flags incompatible ingredients while you view a recipe. Gemini still prompts for confirmation on actions that send mail or modify your calendar.

## Practical tips

- Name skills clearly so automatic matching works. “Brand-check against style guide” is better than “Helper 1.”
- Keep one job per skill. Stack two skills when a task has separate constraints.
- Review generated skills before relying on them. Chat-built instructions are a starting point.
- Check automatic use after the first few runs. Toggle it off if it applies too broadly.
- Update Chrome regularly. The rollout is gradual, and managed accounts may see different timing.
- Desktop only for now. Skills and these updates are not yet on Chrome for Android or iOS.

## Conclusion

The December 10 updates make skills in Gemini in Chrome faster to build and more useful on everyday pages. Attach a reference file so you stop pasting the same context, chat to create the skill instead of writing it from scratch, and let Gemini apply the right one automatically when the page matches. Start with one skill you already run by hand, add the file or chat-build step, and test automatic use on a real tab. The gradual desktop rollout means some accounts see the options a few days later than others—update Chrome and check the skills manager if they have not appeared yet.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/UM9IKnnTTfw"
    title="Use Gemini in Google Chrome: AI Skills Tutorial!"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- [Get more done in Chrome with 3 updates to skills](https://blog.google/products-and-platforms/products/chrome/gemini-chrome-skills-update/) — Google Keyword Blog, December 10, 2026
- [Build and import agent skills in Gemini in Chrome](https://developer.chrome.com/blog/skills-in-gemini-in-chrome) — Chrome for Developers
- [Skills in Chrome](https://blog.google/products-and-platforms/products/chrome/skills-in-chrome/) — Original April 2026 launch post
