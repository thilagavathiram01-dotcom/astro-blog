---
title: "How to Build Playable Games with Google Pillowfort"
description: "Step-by-step guide to creating 2D and 3D games in Google Labs Pillowfort using Gemini 4. No coding required."
pubDate: 2026-12-05T14:00:00
heroImage: "https://images.unsplash.com/photo-1511512578047-dfb367046420?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "google"]
noindex: false
---

Google Labs launched Pillowfort on December 3, 2026. It is an experimental browser canvas that turns a short description, a hand-drawn sketch, or an existing showcase game into a playable 2D or 3D title. Gemini 4 handles the setup, code, and assets so you stay focused on mechanics, pacing, and feel.

You need a personal Google Account, to be 18 or older, and to be in the US, India, Japan, Mexico, Nigeria, Pakistan, or the Philippines. Everyone else can join the waitlist at labs.google/pillowfort. Uploaded images are never used for model training. The preview is free with weekly and per-session generation limits.

## What Pillowfort Actually Does

Pillowfort sits between pure prompt tools and full game engines. You start with guided questions, your own art, or a remix. Once the first playable version appears, you switch between Play mode and Edit mode. Pause the game, circle a problem on the canvas, sketch a fix, or pin a comment, then add a short typed request. The model updates the live build while you keep testing.

Studio partners including ustwo studios and plai built showcase titles during development. Launch examples include Prism Garden, Hoard, Bloom, Bedtime Bounce, and The Great Mochi Escape. You can play them in the browser and remix a copy into your own workspace.

Projects stay private by default. Share a hosted link for others to play (they must sign in with an eligible account), enable remixing if you want others to fork an editable copy, or export the full project as a ZIP to continue outside the tool. Direct publishing to Google Playground is planned for later.

## Step-by-Step: Make Your First Game

1. Open labs.google/pillowfort and sign in with your personal Google Account.
2. Choose a starting point. Describe the core action the player performs (“catch falling ingredients and dodge burnt toast”), answer the optional guided questions about concept, mechanics, player, and visual style, upload sketches or assets, or hit Remix on a showcase game.
3. Wait for the initial generation. You can keep chatting with the agent while it builds. The first version may take longer than later iterations.
4. Switch to Play mode and test the result. Note what feels off: jump height, timing, missing feedback, or unclear goals.
5. Pause and enter Edit mode. Use the Brush, Shape, or Comment tools to mark the exact spot on screen. Pair the annotation with a short instruction such as “make the platform wider and add a collectible coin.”
6. Iterate in small rounds. Add one mechanic, one level, or one piece of polish at a time. Playtest after every change.
7. When the game feels solid, share the hosted link, enable remixing, or download the ZIP.

Keep the first prompt focused on the main loop. Add levels, scoring, and extra characters in later passes. Google notes that leading with the player action produces stronger starting builds.

![Person holding a game controller in front of a screen](https://images.unsplash.com/photo-1729160731582-edcf5995cc3c?auto=format&fit=crop&w=800&q=80)

## Canvas Editing vs Chat Only

The standout feature is direct annotation. Instead of writing another long prompt that tries to describe a visual problem, you mark the frame. This reduces miscommunication and speeds up the loop between test and fix. You can still use conversational edits for broader changes such as “add a second level with moving platforms” or “switch the art style to pixel art.”

Because the game stays playable during updates, you catch issues immediately rather than waiting for a full rebuild. Showcase games demonstrate both 2D platformers and lighter 3D scenes, complete with generated characters, animations, backgrounds, music, and sound effects.

## Sharing, Remixing, and Export

A shared play link lets eligible users run the game in any browser. Remixing is off by default; when you turn it on, recipients get their own editable copy that includes any assets you uploaded. The ZIP export gives you the project files so you can continue development in other tools if you want more control later.

Google is also building direct publishing to Playground in the coming months. Until then, the hosted link and ZIP are the main ways to move a game beyond your own account.

![Laptop screen showing code](https://images.unsplash.com/photo-1607799279861-4dd421887fb3?auto=format&fit=crop&w=800&q=80)

## Practical Tips for Better Results

Start small. A single clear mechanic with simple win and lose conditions produces cleaner first versions than an ambitious multi-genre idea. Use your own sketches when you have a specific look in mind; the model treats them as style guidance rather than training data.

Test on both desktop and mobile if you plan to share widely. Showcase games are marked for desktop play, but shared titles can run on phones. Watch the usage limits. If generation queues or stops, wait for the next window or join the Google Labs Discord to see how others are working around them.

If you have already experimented with other Google AI tools, the workflow will feel familiar. For related interactive experiences, see our guide to [accessing Google Genie 4](/blog/access-google-genie-4-interactive-worlds/).

## Current Limits and What Comes Next

Pillowfort is an early Labs experiment. Game types and mechanics are still expanding. Europe and other regions remain on the waitlist. Weekly and session limits apply, and Google may queue requests during high demand. Audio and video responses include SynthID watermarks where relevant.

The combination of guided starts, canvas annotation, live playtesting, and export already lets individuals and small teams produce shareable browser games without writing code. As more mechanics and the Playground publishing path arrive, the tool will cover a wider range of projects.

## Sources

- Google Labs announcement: [Try Pillowfort](https://blog.google/innovation-and-ai/models-and-research/google-labs/try-pillowfort/)
- Pillowfort help page: [labs.google/pillowfort/help](https://labs.google.com/pillowfort/help)
- Google Labs YouTube: [Meet Pillowfort](https://www.youtube.com/watch?v=3Jp1vckrxhs)

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/3Jp1vckrxhs"
    title="Meet Pillowfort"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
