---
title: "How to Create 2D and 3D Games with Google Pillowfort"
description: "Step-by-step guide to Google Labs Pillowfort: turn ideas or sketches into playable 2D and 3D games with Gemini 4, edit on canvas, and share."
pubDate: 2026-12-05T09:30:00
heroImage: "https://images.unsplash.com/photo-1511512578047-dfb367046420?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "gemini", "google"]
noindex: false
---

Google Labs launched Pillowfort on December 3, 2026. It is an experimental web canvas powered by the Gemini 4 model family that turns a text idea, a hand-drawn sketch, or a remix into a playable 2D or 3D game in the browser.<grok type="render_inline_citation" citation_id="534" />

You stay in control. Pillowfort handles repetitive setup, code, and asset generation while you focus on mechanics, pacing, art, and feel. Uploads are not used to train Google’s models. The tool is free during the preview (with weekly and session limits) and available now for users 18 and older in the US, India, Japan, Mexico, Nigeria, Pakistan, and the Philippines. Everyone else can join the waitlist at labs.google/pillowfort.

This guide shows how to start a project, edit directly on the canvas, playtest, remix showcase games, and export your work. It draws only from the official December 3 announcement and the public demo.

## Start a New Game

Open labs.google/pillowfort and sign in with a personal Google Account. You have three starting points:

1. Describe an idea in plain language.
2. Upload hand-drawn sketches or custom assets.
3. Remix an existing game from the showcase gallery.

For a fresh idea, use Guided Creation. Pillowfort asks a short set of questions about your concept, mechanics, the player, and visual style. Answer them clearly and specifically. Vague answers produce vaguer results. Then generate the first playable version.

![Person sketching game concepts on paper with pencils and a controller nearby](https://images.unsplash.com/photo-1493711662062-fa541adb3fc8?auto=format&fit=crop&w=800&q=80)

Example starting prompt: “A short 3D puzzle where a lighthouse keeper collects light orbs while avoiding a sea monster.” Or upload two drawings—one of the character and one of the island map—and ask it to turn them into a playable game.

The first generation usually appears in under a minute. You can switch between play and edit modes immediately. Start with a single clear goal for the player so the core loop is easy to test.

## Edit Directly on the Canvas

The standout feature is on-screen editing. Pause the live game, then use the brush, shape, or comment tools to mark exactly what should change. Pair the mark with a short text instruction.

Examples that work well:

- Circle a character and type “make this yellow and give it a cape.”
- Draw a path on the ground and write “add a wooden bridge here.”
- Pin a comment on a UI element: “move the score to the top-right and make it larger.”
- Sketch a new platform and say “add a jumpable ledge that leads to the collectible.”

You can keep playtesting while updates process in the background. Pillowfort also runs basic playtesting to catch broken rules or collision issues. Make one focused change at a time so you can see the effect clearly.

For more advanced Gemini 4 control patterns in other contexts, see our guide on [mid-conversation system instructions in the Gemini API](/blog/how-to-use-mid-conversation-system-instructions-gemini-api/).

## Play, Remix, and Share

Once the core loop feels right, share a hosted link. Anyone with the link can play the game in a browser. Other users can remix your game into their own editable copy. This makes it easy to get quick feedback from friends or collaborators.

Google launched with a showcase that includes:

- Prism Garden and Hoard by ustwo studios
- Bloom by plai
- Bedtime Bounce and The Great Mochi Escape by Google Labs

Open any of them, play for a minute, then hit Remix to fork your own version. This is the fastest way to learn the tool’s strengths and limits. Studying how the showcase games handle camera, movement, and interaction gives useful patterns for your own projects.

You can also export the full project as a ZIP file for further work in other engines or code editors. The export includes the assets and code Pillowfort generated, so you can continue development outside the browser canvas if you prefer.

![Close-up of a game controller with colorful buttons](https://images.unsplash.com/photo-1550745165-9bc0b252726f?auto=format&fit=crop&w=800&q=80)

## Tips for Better Results

- Start small. One clear mechanic and a short session length produce cleaner first drafts than a large open world.
- Supply reference images early. Character sheets, level sketches, or style frames improve consistency across generations.
- Edit one major change at a time. Large simultaneous requests sometimes drift from the original vision.
- Playtest after every edit. Note what feels off, then mark it directly on screen.
- Check usage limits. The preview has weekly and per-session caps; high-demand periods may queue generations.
- Use concrete language. “Make the jump higher and the enemy move slower” works better than “make it more fun.”
- Iterate on art and mechanics separately. Fix movement and collision first, then refine colors and models.

Publishing directly to Google’s Playground is planned for the coming months but is not available yet. Until then, the hosted link and ZIP export are the main ways to share or continue work.

## Watch the Official Demo

Google Labs released a short walkthrough that shows the full flow from sketch to playable game and on-canvas edits. Watch it before your first session so the interface and edit gestures are familiar.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/3Jp1vckrxhs"
    title="Meet Pillowfort"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Current Limits and Availability

Pillowfort is an early Labs experiment. Features, limits, and availability can change. It currently requires a personal Google Account and is restricted to users 18 and older in the seven launch countries. Outside those markets, join the waitlist.

Google states that uploaded files are not used to train its models. Full project export is available as a ZIP. Monetization paths and long-term pricing have not been announced. Treat the current version as a prototype tool for exploration rather than a production pipeline.

## Conclusion

Pillowfort lowers the barrier between a game idea and a playable prototype. You can start from text or your own drawings, direct changes by circling elements on the live game, and share or export the result the same day. Studios such as ustwo and plai already used it during development, and the showcase games demonstrate both 2D and 3D styles.

Open labs.google/pillowfort if you are in a supported country, or join the waitlist. Try a five-minute experiment with a single mechanic, then iterate with on-canvas marks. That is the fastest way to see whether the tool fits your creative process. Start small, mark changes directly on the screen, and playtest often. Those three habits produce the clearest results with the current version of Pillowfort.

## Sources

- Google Labs, “Try Pillowfort, an experimental game creation tool built with game creators,” December 3, 2026: https://blog.google/innovation-and-ai/models-and-research/google-labs/try-pillowfort/
- Google Labs YouTube: Meet Pillowfort — https://www.youtube.com/watch?v=3Jp1vckrxhs
- Official site: https://labs.google/pillowfort
