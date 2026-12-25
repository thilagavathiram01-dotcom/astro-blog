---
title: "How to Build and Use Skills in Gemini for Chrome"
description: "Step-by-step guide to creating, managing, and auto-applying Skills in Gemini for Chrome to reuse prompts and boost productivity."
pubDate: 2026-12-25T15:00:00
heroImage: "https://images.unsplash.com/photo-1746712241471-614b914f9c23?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "productivity", "google"]
noindex: false
---

Google rolled out three updates to Skills in Gemini in Chrome on December 10, 2026. You can now attach reference files, build Skills by chatting with Gemini, and let the assistant apply the right Skill automatically when it fits the page and your request.<grok type="render_inline_citation" citation_id="186" />

Skills turn repeated browser tasks into one-click or hands-off actions. Millions of people already use them for comparing products, summarizing research, and drafting content.<grok type="render_inline_citation" citation_id="185" />

![Person working on a laptop viewing a webpage](https://images.unsplash.com/photo-1746712241471-614b914f9c23?auto=format&fit=crop&w=800&q=80)

## What Skills Do in Gemini in Chrome

A Skill is a reusable package of instructions that Gemini applies to the page you are viewing and any tabs you share. At minimum it includes a name, a description, and step-by-step instructions. Optional reference files (style guides, templates, writing samples, checklists) give Gemini the context it needs without a long prompt every time.<grok type="render_inline_citation" citation_id="187" />

Gemini reads Skills in stages. First it sees only the name and description to decide if one fits. Then it loads the full instructions. It opens a reference file only when the instructions call for it. At most one Skill runs per request.<grok type="render_inline_citation" citation_id="187" />

You can run a Skill manually by typing a forward slash (/) or clicking the plus (+) button in the Gemini side panel. Or you can leave automatic use on so Gemini picks the matching Skill itself. Gemini still asks for confirmation before sensitive actions such as sending an email or adding a calendar event.<grok type="render_inline_citation" citation_id="186" />

## Create a Skill by Chatting with Gemini

The simplest path is to describe the task in plain language.

1. Open Chrome on desktop and click the Ask Gemini icon to open the side panel.
2. Tell Gemini what you want the Skill to do. Example: “Create a skill that checks marketing drafts against our brand guide and suggests tone fixes.”
3. Attach any reference files when Gemini asks, or upload them later.
4. Answer clarifying questions. Gemini builds the Skill and saves it.
5. Review the generated instructions at chrome://skills and edit if needed.

You can also start from a ready-made Skill in the library, customize it, or import an existing SKILL.md file or folder. Before any Skill is saved, Chrome scans it with VirusTotal for prompt injection, malware links, and phishing sites.<grok type="render_inline_citation" citation_id="186" />

Chrome supports up to 100 active Skills. The SKILL.md format uses a simple frontmatter with a required name (lowercase, hyphens, max 64 characters) and description (max 1024 characters that states what the Skill does and when to use it). Other fields are stripped on import. Scripts are not allowed—only instructions and reference files.<grok type="render_inline_citation" citation_id="187" />

## Add Reference Files for Better Context

Reference files let Gemini follow detailed rules without bloating the prompt. Supported types include PDF, CSV, TXT, HTML, and Markdown templates.<grok type="render_inline_citation" citation_id="187" />

Common uses:

- Attach a brand style guide so every draft matches voice and tone.
- Add a family’s food restrictions list so Gemini flags incompatible recipes.
- Include a release-notes template and style guide so closed issues turn into formatted HTML notes.

To add a file to an existing Skill, open chrome://skills, choose Edit with Gemini, attach the file, and ask Gemini to incorporate it. Or build the Skill in chat while the file is open in another tab and share that tab.<grok type="render_inline_citation" citation_id="186" />

![Laptop screen showing a webpage in a workspace](https://images.unsplash.com/photo-1658297063569-162817482fb6?auto=format&fit=crop&w=800&q=80)

## Let Gemini Apply Skills Automatically

Automatic use is the biggest time-saver. When you ask Gemini in Chrome to draft an email and you have a writing-style Skill, it applies that Skill without you typing a slash command. On a recipe page, a food-restrictions Skill can flag problems on its own.<grok type="render_inline_citation" citation_id="186" />

You control this per Skill. Open chrome://skills, select the Skill, and toggle automatic activation. You can still force any Skill manually. Gemini never runs more than one Skill per request and always confirms sensitive actions.<grok type="render_inline_citation" citation_id="187" />

## Practical Examples and Sample Prompts

Here are ready-to-adapt prompts you can give Gemini when creating Skills.

**Product comparison Skill**  
“Create a skill that compares the products open in my shopping tabs against my budget of $150. List pros, cons, and a clear recommendation. Use when I ask which one to buy or compare these.”

**Research brief Skill**  
“Build a skill that turns the open research tabs into a one-page brief with key findings, sources, and open questions. Follow the template I will attach. Use when I ask for a summary of these pages or a brief.”

**Tone and brand checker**  
“Make a skill that reviews the current draft against the attached brand guide. Flag tone mismatches, suggest rewrites, and keep the original meaning. Use when I ask to check this draft or make it on-brand.”

**Protein maximizer (library-style)**  
“Analyze the recipe on the current page, estimate protein, and suggest swaps that raise protein while keeping the original flavor. Use on recipe pages when I ask for higher protein options.”

These descriptions matter. Gemini decides whether to use a Skill based on the description alone in the first stage, so make the “when to use it” part explicit.<grok type="render_inline_citation" citation_id="187" />

## How to Manage and Run Skills

Type chrome://skills in the address bar or go to the three-dot menu → Extensions and skills → Manage skills.

From there you can:

- Browse and add library Skills.
- Edit instructions or toggle automatic use.
- Upload a SKILL.md file, folder, or zip.
- Download a Skill to use in other tools that support the format.
- Delete Skills you no longer need.

To run manually:

1. Open the page or share the relevant tabs.
2. Open the Gemini side panel.
3. Type / or click +.
4. Select the Skill and send.

Skills sync across signed-in desktop Chrome devices. They are currently desktop-only (Mac, Windows, ChromeOS). Gemini in Chrome on mobile does not yet support Skills.<grok type="render_inline_citation" citation_id="186" />

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/0nl7iVaRZCc"
    title="Gemini’s New Skills in Chrome Are INSANE! 🤯"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for Better Results

Write descriptions that include both what the Skill does and the trigger phrases or page types. Vague descriptions mean Gemini skips the Skill when you expect it.

Keep instructions short and list the output format plus common mistakes to avoid. Move long material into reference files.

Test every new Skill on a real page before relying on it. Review the output and edit the instructions if needed.

Turn automatic use off for Skills that change tone or make judgment calls until you have seen how often Gemini picks the right one.

Update Chrome and check chrome://skills if the new options do not appear yet. The features are rolling out gradually.<grok type="render_inline_citation" citation_id="186" />

For more ideas on everyday Gemini workflows, see our guide to [Google’s 70 best AI tips and prompts of 2026](/blog/how-to-use-googles-70-best-ai-tips-prompts-2026/).

## Conclusion

Skills in Gemini for Chrome turn one-off prompts into reliable, reusable tools. The December 2026 updates—chat-based creation, reference files, and automatic application—remove the friction of retyping the same instructions. Start with one repeated task, describe it to Gemini, add a reference file if it helps, and test the result. You will spend less time prompting and more time using the output.

## Sources

- [Get more done in Chrome with 3 updates to skills](https://blog.google/products-and-platforms/products/chrome/gemini-chrome-skills-update/) — Google Blog, December 10, 2026
- [Build and import agent skills in Gemini in Chrome](https://developer.chrome.com/blog/skills-in-gemini-in-chrome) — Chrome for Developers, November 17, 2026
- [70 of our most helpful tips and prompts of 2026](https://blog.google/innovation-and-ai/technology/ai/google-ai-tips-2026/) — Google Blog, December 21, 2026
- [Gemini’s New Skills in Chrome Are INSANE!](https://www.youtube.com/watch?v=0nl7iVaRZCc) — YouTube, December 15, 2026
