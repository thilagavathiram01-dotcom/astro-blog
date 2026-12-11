---
title: "How to Use Updated Gemini Skills in Chrome"
description: "Add reference files, chat to build skills, and enable auto-apply for Gemini in Chrome. Step-by-step guide for desktop users on Mac, Windows, and ChromeOS."
pubDate: 2026-12-11T09:30:00
heroImage: "https://images.unsplash.com/photo-1486312338219-ce68d2c6f44d?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "how-to", "google", "productivity"]
noindex: false
---

Google rolled out three updates to Skills in Gemini in Chrome on December 10, 2026. You can now attach reference files to a skill, create one by chatting with Gemini, and let Gemini apply a saved skill automatically when it fits the page and your request.

Skills launched in April 2026 as saved prompts you run with one click. Millions of people already use them for tasks like comparing products or summarizing research. These changes remove the need for long prompts and manual selection on desktop Chrome.

## Requirements and access

The updates roll out to Chrome desktop on Mac, Windows, and ChromeOS. They cover every region and language where Gemini in Chrome is available. Managed work or school accounts need an administrator to enable Gemini in Chrome and skills first.

Open the Gemini side panel by clicking the sparkle icon. Type a forward slash (/) or click the plus button to reach skills. You can also go to chrome://skills or choose Extensions and skills > Manage skills from the three-dot menu.

Chrome supports up to 100 active skills. Skills use the open SKILL.md format. They contain only instructions and reference files. Packages with executable scripts such as JavaScript or Python are blocked. VirusTotal scans every skill before it is saved for prompt injection, malware links, and phishing sites.

If you already stack skills inside the Gemini app, the same idea works here with page context. See the guide on [stacking Gemini skills in one chat](/blog/stack-gemini-skills-one-chat/) for the chat-side workflow.

![Person working at a laptop in a bright workspace](https://images.unsplash.com/photo-1522199755839-a2bacb67c546?auto=format&fit=crop&w=800&q=80)

## Add reference files to a skill

Reference files give Gemini context that is hard to fit in a prompt. Attach a style guide, checklist, writing samples, budget sheet, or template. Supported types include PDF, CSV, TXT, HTML, and Markdown.

Early testers use them in three ways:

- Work: check drafts and project specs against a team checklist or style guide.
- Research: turn open tabs into a structured brief with your own template.
- Everyday decisions: compare products across tabs against a personal budget.

To add files:

1. Open Gemini in Chrome and start a new skill or edit an existing one.
2. Describe the skill or open the editor.
3. Attach the reference files alongside the instructions.
4. Save. Gemini draws on those files when the skill runs.

A brand-check skill can load your PDF style guide and flag issues in marketing drafts on the current page. A family recipe skill can load a list of food restrictions and mark incompatible ingredients while you browse dinner ideas.

Keep files focused. Long material belongs in a reference file, not the main instructions. Gemini reads the full SKILL.md only when the skill fits, and opens a reference file only when the instructions call for it.

## Build a skill by chatting with Gemini

You no longer have to write the full instructions yourself. Describe what you want the skill to do in plain language. Gemini asks clarifying questions and builds the skill for you.

Example prompts:

- Create a skill that checks marketing drafts against this brand guide. Attach the PDF when prompted.
- Build a skill that turns the open research tabs into a brief using my template.
- Make a skill that drafts emails in my writing style based on these samples.

Gemini creates the skill, saves it, and lets you review or edit it later. You can still start from Chrome's ready-made library and customize those skills. Import or download skills in the SKILL.md format to move them between compatible tools.

Best practices from the Chrome for Developers guide:

- Put the trigger in the description. Gemini sees only the name and description when it decides whether to use a skill.
- Write for a type of task, not one specific task.
- Tell Gemini what to look for on the current page and shared tabs.
- Keep instructions short. List the steps, the output format, and common mistakes.

## Let Gemini apply skills automatically

Gemini can now pick a saved skill on its own when the skill matches the page and what you are trying to do. This applies to skills you built, imported, or added from the library.

If you saved a skill based on your writing samples, the next time you ask Gemini to draft an email it uses that skill without you naming it. If you saved a skill with your family's food restrictions, Gemini can flag a recipe that will not work while you plan dinners.

You stay in control:

- Turn automatic use on or off for each skill in the skills manager.
- Run any skill manually by typing / or clicking the plus button.
- Gemini asks for confirmation before sensitive actions such as sending an email or adding a calendar event.
- At most one skill runs per request.

A label in the side panel shows the skill name while the response generates.

![Laptop and notebook on a desk with notes](https://images.unsplash.com/photo-1553877522-43269d4ea984?auto=format&fit=crop&w=800&q=80)

## Practical steps to try today

1. Update Chrome and open the Gemini side panel.
2. Chat with Gemini: "Create a skill called brand-check that reviews marketing drafts against a style guide." Attach your PDF.
3. Open a draft page and ask Gemini to review it. Confirm that the skill applies automatically.
4. Go to chrome://skills and toggle automatic use off if you prefer manual control.
5. Download the skill as SKILL.md if you want a local copy or to use it in another tool.

Test with narrow skills first. A skill that only checks headings against a style guide is more reliable than one that tries to rewrite every page.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/87JpIntYzpw"
    title="Chrome Skills in 12 Minutes (One-Click Gemini Prompts)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for reliable results

Name skills after the job. "brand-check" is clearer than "marketing-v2" in the slash menu.

Review the description Gemini generates. A vague description means the skill will not trigger when you expect it.

If automatic application is too aggressive, turn it off for that skill and invoke it with / only when needed.

Skills do not replace your judgment. Read the output before you act on it, especially for emails or calendar changes.

## Conclusion

The December 10 updates make Skills in Gemini in Chrome easier to build and use. Attach reference files so Gemini has the context it needs. Chat to create a skill instead of writing long instructions. Let Gemini apply the right skill automatically, or keep full manual control. Start with one focused skill on desktop Chrome and expand from there.

## Sources

- Google Chrome blog, December 10, 2026: [Get more done in Chrome with 3 updates to skills](https://blog.google/products-and-platforms/products/chrome/gemini-chrome-skills-update/)
- Chrome for Developers, November 17, 2026: [Build and import agent skills in Gemini in Chrome](https://developer.chrome.com/blog/skills-in-gemini-in-chrome)
- TechCrunch, December 10, 2026: Gemini in Chrome can now automatically apply saved AI skills
