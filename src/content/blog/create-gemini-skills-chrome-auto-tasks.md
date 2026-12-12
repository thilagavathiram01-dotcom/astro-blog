---
title: "How to Create Gemini Skills in Chrome for Auto Tasks"
description: "Step-by-step guide to Gemini Skills in Chrome: add reference files, build by chat, and enable automatic use for faster web workflows."
pubDate: 2026-12-12T14:00:00
heroImage: "https://images.unsplash.com/photo-1664575602276-acd073f104c1?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to", "google", "productivity"]
noindex: false
---

Google rolled out three updates to Skills in Gemini in Chrome on December 10, 2026. You can now attach reference files, create skills by chatting with Gemini, and let the assistant apply the right skill automatically when it fits the page and your request.

Skills are reusable instruction packages. They store the prompts and steps you repeat so you do not retype them every time. Since the original launch earlier in 2026, users have created millions of skills for product comparisons, research summaries, and other web tasks. The latest changes make them more useful and easier to build.

This guide shows how to access the features, create a skill with a reference file, turn on automatic use, and manage your collection. All steps come from Google’s official announcement and Chrome documentation.

## Access Gemini in Chrome and open Skills

Gemini in Chrome appears in the side panel on desktop. Click the Ask Gemini sparkle icon in the toolbar or press Alt+G (or the equivalent shortcut on your system). Sign in with your Google account if prompted.

Skills roll out on Chrome desktop in every region and language where Gemini in Chrome is available. Update Chrome to the latest version if the options do not appear. You can also go directly to chrome://skills or open the three-dot menu → Extensions and skills → Manage skills.

From the skills manager you can browse Chrome’s library, view your saved skills, create new ones, or import skills in the open SKILL.md format.

![Person working at a desk with a laptop showing charts and notes](https://images.unsplash.com/photo-1664575602276-acd073f104c1?auto=format&fit=crop&w=800&q=80)

## Add reference files to a skill

Many repeated tasks need extra context that does not fit in a short prompt. A marketing style guide, a family food-restriction list, or sample writing can live as a reference file attached to the skill.

When you create or edit a skill, attach the file in the Gemini conversation. Gemini reads the instructions first, then pulls the reference only when the skill calls for it. Early examples from Google include:

- Checking drafts against a team checklist or brand guide.
- Turning open research tabs into a structured brief that follows your template.
- Comparing products across tabs against a personal budget or criteria document.

To add a file to an existing skill, open chrome://skills/yourskills, select the skill, choose Edit with Gemini, attach the file, and ask Gemini to include it. Before any skill is saved, Chrome scans it with VirusTotal for prompt injection, malware links, malicious domains, or phishing sites.

## Build a skill by chatting with Gemini

You no longer have to write the full instructions yourself. Open Gemini in Chrome, describe the task you repeat, and ask it to create a skill. Gemini asks clarifying questions, drafts the instructions, and saves the skill.

Example prompt: “Create a skill called product-compare that looks at the current page and any other tabs I share. Score each product against the criteria in the attached checklist and list the top three options with reasons.”

You can also start from a ready-made skill in Chrome’s library and customize it, or import a skill another tool exported in SKILL.md format. The open format lets you move skills between compatible assistants.

After Gemini builds the skill, review the name, description, and instructions. A clear description helps automatic matching later. Test the skill on a real page before relying on it.

## Turn on automatic skill application

Gemini can now choose a saved skill when it matches the page you are viewing and the task you request. You do not have to type the slash command every time.

If you have a writing-style skill based on sample emails, the next time you ask Gemini to draft a message it applies that skill. A food-restriction skill can flag problem ingredients when you open a recipe. Automatic use works for skills you built, imported, or added from the library.

You stay in control. Turn automatic use on or off for each skill in the manager. You can still invoke any skill manually by typing / or clicking the plus button in the Gemini panel. Gemini always asks for confirmation before sensitive actions such as sending an email or creating a calendar event.

Chrome supports up to 100 active skills and applies at most one per request. Write precise descriptions so the right skill is selected.

![Laptop and phone on a desk during online shopping](https://images.unsplash.com/photo-1732258357094-57cd3d659fd6?auto=format&fit=crop&w=800&q=80)

## Step-by-step: create a research-summary skill

1. Open a research article or product page in Chrome and click Ask Gemini.
2. Type: “Create a skill named research-brief that summarizes the main claims, lists supporting evidence, and notes any missing data. Use the attached template for the output format.”
3. Attach a short template document (PDF or text) that shows the heading structure you prefer.
4. Answer any clarifying questions Gemini asks.
5. Review the saved skill, then test it on two or three different pages.
6. Open the skills manager and leave automatic use enabled if you want Gemini to apply it on similar pages.

You can edit the skill later through the same chat interface or by importing an updated SKILL.md file.

## Tips for better results

Keep reference files focused. A 2–3 page style guide works better than a 50-page brand book. Update the file when your standards change.

Write descriptions that say both what the skill does and when to use it. “Summarize product pages for a buying decision using my budget criteria” is clearer than “product helper.”

Test automatic matching. Open a page that should trigger the skill and ask a related question. If the wrong skill (or none) appears, tighten the description or disable automatic use for that skill.

Combine skills with other Gemini in Chrome features such as Connected Apps when they become available in your region. For related productivity tips see our guide on [developer tips for Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/).

## Manage and share skills

In the skills manager you can edit, disable automatic use, or delete skills. Export a skill as SKILL.md to share with teammates or move it to another compatible tool. Imports accept the markdown file, a folder, or a zip; scripts and code files are not supported.

Skills remain tied to your Google account on desktop Chrome. They do not yet appear in the mobile Gemini app or Chrome on Android.

## Watch a walkthrough

The video below demonstrates the core Gemini in Chrome skills workflow, including creating and running a skill from the side panel.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/UM9IKnnTTfw"
    title="Use Gemini in Google Chrome: AI Skills Tutorial!"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

The December 2026 Skills updates turn Gemini in Chrome into a more practical assistant for repeated web tasks. Attach the context you already use, describe the workflow in plain language, and let Gemini apply it when the page matches. Start with one high-frequency task, test it, then expand your collection.

## Sources

- Google Chrome Blog: How to create Skills in Gemini in Chrome (December 10, 2026)
- Chrome Developers: Build and import agent skills in Gemini in Chrome
- Google’s official Skills in Chrome launch announcement (earlier 2026)
