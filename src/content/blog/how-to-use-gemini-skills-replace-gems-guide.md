---
title: "How to Use Gemini Skills: Free Custom Instructions"
description: "Step-by-step guide to creating and using Gemini Skills that replace Gems. Free for all users, stack multiple instructions, and invoke with / in any chat."
pubDate: 2026-12-26T12:00:00
heroImage: "https://images.unsplash.com/photo-1677442136019-21780ecad995?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "gemini", "google", "productivity"]
noindex: false
---

Google is replacing Gemini Gems with Skills. Skills are reusable sets of custom instructions you can call inside any chat. They work for free users and paid plans alike.

Unlike Gems, which opened as separate assistants, Skills stay inside your regular conversation. You type / followed by the skill name, or Gemini applies an active skill automatically when your request matches its description. You can also stack several skills in one prompt.

This change started rolling out in October 2026. For personal Google accounts aged 18 and over, Gems became read-only in mid-November and were removed in mid-December. Business and education Workspace accounts follow in 2027. Existing Gems convert to draft skills that you review and activate.

## What Skills Do Better Than Gems

Skills use the open SKILL.md format. You can copy instructions from other tools or export a skill as a zip file. They support reference files up to 100 MB total for text, PDFs, and images.

You no longer switch between Gem windows. One chat can draw on a writing-style skill and a formatting skill at the same time. Gemini can also decide to load a skill without you typing the slash command, based on the description you wrote.

Official Google Workspace documentation lists the advantages: availability across the Gemini app and Workspace surfaces, direct use in chat with / or @, the ability to combine multiple skills, and the open Markdown standard.

![Person working on a laptop with code on the screen](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## How to Create a Gemini Skill

Open gemini.google.com on a computer. In the sidebar, click Customize (click More first if you do not see it), then Skills at the top.

You have several ways to create a skill:

1. **Create with Gemini.** Click Create, then Create with Gemini. Describe what the skill should do. Gemini drafts the name, description, and instructions. You refine them before saving.
2. **Create manually.** Fill in three fields: a short lowercase name with hyphens, a description that starts with “Use when…”, and the full instructions.
3. **Use a template.** Pick one of Google’s recommended starters under Recommended and edit it.
4. **Upload.** Add a SKILL.md file or a zip package that contains one.

A good name is short and action-oriented, such as summarize-meeting-notes. The description tells Gemini when to apply the skill, so make it specific. The instructions should read like a clear job brief: role, output format, tone, and any rules.

You can attach reference files. Supported types include plain text, PDF, and images. Keep the total under 100 MB. After you click Create, the skill appears under Active or Installed.

For developers building agents, see our related guide on [adding Gemini Helium to Android with Firebase AI Logic](/blog/add-gemini-helium-android-firebase-ai-logic/).

## How to Use a Skill in Chat

Start any new or existing conversation. Type / in the prompt box. A menu lists your active skills. Select one, then type your request.

You can also type /skill-name directly. On newer interfaces the @ symbol works the same way. Gemini inserts the skill’s instructions for that turn.

To stack skills, invoke more than one in the same message or let Gemini choose based on the descriptions. For example, call a brand-voice skill and a weekly-report skill together.

Skills can also activate automatically. If you leave a skill turned on and your prompt matches its description, Gemini loads it without the slash command. You control this by editing the description and by turning skills on or off from the Skills page.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/zHNIBTVAh64"
    title="Gemini Skills Are Replacing Gems: How to Use Them"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for Better Skills

Write the description as a trigger. “Use when I paste meeting notes and need action items and owners” is clearer than a generic summary.

Keep instructions focused on one job. A skill that both writes code and edits marketing copy tends to underperform. Create two separate skills and stack them when needed.

Test immediately. After creating a skill, open a fresh chat, invoke it, and give it a realistic task. Adjust the instructions based on the first result.

Download a backup. From the Skills page, open the three-dot menu on a skill and choose Download. You receive a zip that contains the SKILL.md file. Store it if you want a portable copy.

Review migrated Gems. Converted Gems arrive as inactive drafts under Customize > Skills. Open each one, check the instructions and any attached files, then activate it. Some file types (GitHub links, audio, video, older Office formats, and archives) do not transfer, so download those from the original Gem before the cutoff if they still appear.

![Analytics dashboard on a computer screen](https://images.unsplash.com/photo-1551288049-bebda4e38f71?auto=format&fit=crop&w=800&q=80)

## Timeline and Availability

Skills began rolling out in the Gemini app on 13 October 2026. They are available to all users, including free accounts, once the rollout reaches your region.

For personal accounts aged 18 and over, Gems moved to Settings on 17 November 2026 and were removed in December 2026. Remaining Gems convert automatically to draft skills.

Workspace Business and Enterprise accounts complete the switch no sooner than 1 March 2027. Education accounts follow no sooner than 1 June 2027. Skills in the Gemini app do not automatically sync to Workspace; you create them separately if you need both.

Sharing skills and direct Google Drive file attachment are still rolling out. Check the Skills page for the latest options on your account.

## Conclusion

Gemini Skills give you reusable custom instructions without leaving your main chat. They are free, stackable, and based on an open format. If you relied on Gems, review the converted drafts and activate the ones you still need. Then build one or two focused skills for the tasks you repeat most often.

Start with a single clear job, test it in a real conversation, and refine the description so Gemini knows exactly when to load it. That is the practical way to get consistent results from the same instructions every time.

## Sources

- Google Workspace Help: About the transition from Gems to skills (last updated November 2026, page timestamp December 2026).
- Google Workspace Updates blog: Introducing skills in the Gemini app and Workspace (September 30, 2026, with later updates).
- Gemini Apps Help: Create and manage skills for Gemini Apps.
- Coverage confirming personal-account removal dates from Wired and other reports, December 2026.
