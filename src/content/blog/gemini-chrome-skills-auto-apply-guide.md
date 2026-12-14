---
title: "How to Use Gemini Skills in Chrome for Auto Workflows"
description: "Step-by-step guide to creating Skills in Gemini for Chrome, adding reference files, and letting them apply automatically on relevant pages."
pubDate: 2026-12-14T16:30:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "productivity", "google"]
noindex: false
---

Google rolled out three updates to Skills in Gemini in Chrome on December 10, 2026. You can now attach reference files, build Skills by chatting with Gemini, and let the assistant apply the right Skill automatically when it matches the page and your request.

Skills started as saved prompts you triggered with a slash command. The new version turns them into reusable instruction packages that carry context and run when relevant. Millions of Skills already exist for tasks like product comparison and research summaries. These changes make them stronger for everyday work.

## What the three updates change

Reference files let a Skill pull from a style guide, budget list, or writing samples without stuffing everything into the prompt. Chat-based creation means you describe the job and Gemini writes the Skill, asking questions until the instructions match what you need. Automatic application checks the page and your request, then loads the matching Skill if you have it enabled.

You stay in control. Each Skill has its own automatic-use switch. You can still invoke any Skill manually with / or the + button. Gemini asks for confirmation before sensitive actions such as sending email or adding a calendar event. Before a Skill is saved, Chrome scans it with VirusTotal for prompt injection and known malicious links.

![Person working on a laptop with code on the screen](https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=800&q=80)

## Requirements and how to open Skills

Skills work on Chrome desktop (Mac, Windows, Chromebook Plus) where Gemini in Chrome is available. Update Chrome, sign in with a personal Google account, and make sure Gemini in Chrome is turned on. The feature rolls out gradually, so if you do not see it yet, check chrome://settings/help and restart.

Open the Gemini side panel by clicking the sparkle icon. Type / or click + to see your Skills and the library. To manage them, go to the three-dot menu → Extensions and skills → Manage skills, or visit chrome://skills/yourskills.

## Build a Skill by chatting

The fastest way to create one is to describe it in the side panel. Tell Gemini what the Skill should do and when it should run. It will ask clarifying questions and then propose the name, description, and instructions.

Example prompt: “Create a skill called budget-compare. Use it when I have two or more product pages open. Make a table with name, price, battery life, weight, and warranty. Flag anything over $300. If a price is missing, write ‘not listed’.”

Review the draft, edit if needed, and save. You can also start from a ready-made Skill in the library and customize it, or import a SKILL.md file that follows the open format supported by other agents.

## Add reference files for richer context

Attach files so Gemini uses specific background without long prompts. Open the Skill editor or create a new one, then add the documents. Early testers use this for style guides, checklists, and personal writing samples.

A marketing team can upload their brand guide and create a Skill that checks drafts against it. A parent can attach a list of food restrictions so Gemini flags unsuitable recipes while they browse meal sites. The files stay linked to that Skill and load only when the Skill is selected.

## Turn on automatic application

After you save a Skill, open Manage skills and enable automatic use for the ones you want. Gemini reads only the name and description first. If they match the current page and your request, it loads the full instructions. It applies at most one Skill per request.

A writing-style Skill based on your samples will shape an email draft without you naming it. A food-restriction Skill will note conflicts while you plan dinner. You can disable automatic use for any Skill at any time and still run it manually.

![Analytics dashboard on a computer screen](https://images.unsplash.com/photo-1551288049-bebda4e38f71?auto=format&fit=crop&w=800&q=80)

## Practical examples that save time

**Product research across tabs.** Open several product pages, share the tabs with Gemini, and let the budget Skill produce a comparison table.

**Drafting in your voice.** Upload three of your past emails or posts as reference files. Ask Gemini to draft a reply; the Skill applies the style automatically.

**Research brief from open tabs.** Create a Skill that turns selected tabs into a structured summary using your preferred template. Attach the template file once.

**Job-fit check.** Build a Skill that compares a job description against your background notes. Attach a short CV or experience list so the analysis stays consistent.

These patterns match the uses Google highlighted: work checklists, research templates, and everyday comparisons.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/UM9IKnnTTfw"
    title="Use Gemini in Google Chrome: AI Skills Tutorial!"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for reliable Skills

Keep each Skill focused on one job. A clear description helps automatic matching. Name the exact output format (table, five bullets, short email) so results stay predictable. Test on a representative page before you rely on it.

Review automatic Skills after the first few runs. Gemini can still make mistakes; the confirmation step for sensitive actions is there for a reason. If a Skill starts behaving oddly, turn automatic use off and edit the instructions.

Skills sync across signed-in Chrome desktop devices. You can export or import them in the open SKILL.md format to use with other compatible tools. For more advanced agent patterns, see how developers structure reusable guidance in our [guide to analyzing data with Gemini and BigQuery](/blog/analyze-data-gemini-bigquery-step-by-step/).

## What comes next

The December updates make Skills practical for repeated web work. Reference files remove the need to retype context. Chat creation lowers the barrier to a good first version. Automatic application means the right instructions appear when the page and task fit.

Start with one high-frequency task you already do in Chrome. Describe it to Gemini, attach any needed files, enable automatic use, and run it a few times. Most people who try Skills keep expanding the set because the time saved compounds quickly.

## Sources

- Google Chrome blog: Get more done in Chrome with 3 updates to skills (December 10, 2026)
- Chrome for Developers: Build and import agent skills in Gemini in Chrome
- Google support documentation on Skills in Gemini in Chrome
