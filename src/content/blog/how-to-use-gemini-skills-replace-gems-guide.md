---
title: "How to Use Gemini Skills: Replace Gems Step by Step"
description: "Create and use Gemini Skills that replace Gems. Step-by-step for personal accounts, stacking skills, and migration from Gems in 2026-2027."
pubDate: 2026-12-27T10:00:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "how-to", "tutorials", "google"]
noindex: false
---

Google is replacing Gemini Gems with Skills. Skills are reusable custom instructions you can call in any chat by typing a slash. They work for free users and paid plans alike.

Unlike Gems, which lived in their own chats, Skills run inside regular conversations. You can stack several in one prompt. Gemini can also load a matching Skill automatically.

For personal Google accounts aged 18 and over, Gems became read-only on 17 November 2026 and were removed on 17 December 2026. Workspace business accounts follow in March 2027, and education accounts in June 2027. Google auto-migrates remaining Gems to draft Skills in the Gemini app.

This guide shows how to create Skills, invoke them, and handle the transition. Check the official Workspace help for the latest timeline.

![Person working on a laptop with code and notes](https://images.unsplash.com/photo-1515879218367-8466d910aaa4?auto=format&fit=crop&w=800&q=80)

## What Skills change for you

Skills use the open SKILL.md format. You write plain Markdown instructions once and reuse them. They appear under Customize in the Gemini sidebar.

You invoke a Skill by typing / followed by its name in the prompt bar. Google plans to add @ as another trigger. Gemini can also apply a Skill when the description matches your request.

Stacking means you combine Skills in one message. Pair a writing-style Skill with a brand-guidelines Skill to produce on-brand text in your voice. Reference files such as PDFs, text, and images are supported now; Google Drive links and sharing come later.

Skills created in the Gemini app stay in the app. You must recreate them separately for Workspace apps or Gemini Enterprise.

## Create your first Skill

1. Open gemini.google.com or the Gemini app and sign in.
2. Open the sidebar and go to Customize, then Skills.
3. Select Create or the plus button.
4. Give the Skill a clear name and short description. The description helps Gemini decide when to suggest it.
5. Write the instructions in the main field. Be specific about tone, format, and steps. You can upload reference files from your device.
6. Save the Skill. It appears as active once you confirm.

Test it right away. Start a new chat, type /YourSkillName, and add your actual request. Refine the instructions if the output misses details.

You can also ask Gemini to help draft the Skill from an existing conversation. It extracts the repeated pattern and turns it into a reusable instruction set.

![Smartphone showing multiple apps on screen](https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?auto=format&fit=crop&w=800&q=80)

## Invoke and stack Skills

In any chat, type / and start the Skill name. Select it from the list or finish typing. Add the rest of your prompt after the Skill name.

To stack, mention two or more Skills in the same message. Example: "/WritingStyle /MeetingPrep Summarize the last three emails and draft talking points."

Gemini applies them in order and combines the results. You stay in one conversation instead of switching between separate Gems.

If automatic loading is on, Gemini may insert a relevant Skill without you typing the slash. Turn this off in Settings if you prefer full control.

Only 100 Skills can stay active at once. Archive or delete unused ones to stay under the limit.

## Migrate from Gems

For personal accounts, Google already converted remaining Gems to draft Skills after 17 December 2026. Open Customize > Skills and review each draft.

Activate a draft only after you check the instructions and re-upload any files that did not transfer. Some file types (archives, older Office formats, audio, video, GitHub) do not migrate.

Workspace users still have Gems until March or June 2027. Use the remaining time to rebuild important ones manually as Skills. Skills in the Gemini app do not sync to Workspace, so create separate versions where needed.

Delete test or one-off Gems before auto-migration to keep the Skills list clean. Admins can turn Skills on in Workspace Studio and share the official handbook with teams.

## Tips for better Skills

Write instructions as clear steps rather than long paragraphs. Include examples of the desired output.

Add a one-sentence description that matches how you will actually prompt. This improves automatic suggestions.

Keep reference files small and relevant. Large or unsupported files get dropped during migration.

Test stacking with two Skills before building complex chains. Confirm the combined result matches what you expect.

Review draft Skills after migration and activate only the ones you still use. Update names if they feel too Gem-like.

For developers building with Gemini, see our [5 developer tips for working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/I2rwer4sobU"
    title="Gemini Gems to Gemini Skills: How-To Guide with Dr. Craig Hansen"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Skills make custom instructions available in every Gemini chat and let you combine them on the fly. The switch from Gems is already complete for most personal accounts and continues for Workspace users through mid-2027.

Create a few Skills for the tasks you repeat most, invoke them with a slash, and stack them when a job needs more than one set of rules. Check the Skills list after any migration and activate the drafts that still matter.

Official sources:
- Google Blog: Let skills in Gemini tackle your most repetitive tasks
- Google Workspace Updates: Introducing skills in the Gemini app and Workspace
- Google Workspace Help: About the transition from Gems to skills
