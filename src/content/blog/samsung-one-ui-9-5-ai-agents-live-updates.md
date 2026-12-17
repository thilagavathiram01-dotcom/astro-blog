---
title: "How Samsung One UI 9.5 Preps Live Updates for 20 AI Agents"
description: "One UI 9.5 Beta 3 lists 20 AI agent apps including Gemini and Claude for special Live Updates in the Galaxy status bar."
pubDate: 2026-12-17T22:30:00
heroImage: "https://images.unsplash.com/photo-1678911820864-e2c567c655d7?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["samsung", "android", "ai", "tutorials"]
noindex: false
---

Samsung is preparing a clearer way to show when AI agents are working on your Galaxy phone. Code in One UI 9.5 Beta 3 reveals a list of 20 AI agent apps. These apps could get a distinct look in a new status bar feature expected on the Galaxy S27.

The feature builds on Live Updates. It aims to make agent activity visible at a glance around the front camera, similar to Apple's Dynamic Island. Regular apps keep their icons inside colored tiles. Listed AI agents display bare icons instead.

![Samsung Galaxy phone close-up](https://images.unsplash.com/photo-1721864429288-f77b22fdc9ea?auto=format&fit=crop&w=800&q=80)

## What the AI agent list includes

One UI 9.5 Beta 2 started with seven entries. Those were the Google app, ChatGPT, Microsoft Copilot, Perplexity, Bixby, and two Samsung test apps.

Beta 3 expands the list to 20. Bixby, ChatGPT, Copilot, and Perplexity remain. The Google app and the two test apps are removed. Gemini takes the Google app's place.

New entries include Anthropic's Claude and Claude Duet, Meta AI and Muse, xAI's Grok, DeepSeek, Kimi, Qwen and its Chinese version Qianwen, Doubao, Manus, Genspark, Pickle, Butterfly, and SK Telecom's A. app.

The package names appear in the system code. Examples include com.google.android.apps.bard for Gemini, com.anthropic.claude for Claude, and ai.x.grok for Grok. Samsung can update the list from its servers without a full software update. Google Play Services also maintains related lists for app functions, Computer Control, and personal context agents. In testing, this brought the Google app back in, raising the total to 21.

## How the status bar treatment works

Tipsters spotted an Apple-style pill around the camera cutout in earlier betas. When testers forced the hidden pill on a Galaxy S26 Ultra, the difference was clear. Non-listed apps showed icons inside a blue rounded box. AI agents on the list appeared as plain icons.

This gives a quick visual cue that an agent is active. You can see ongoing work without opening the app. The system includes animation code for the pill, but only for two apps right now: a Google effect and one for Bixby. Other agents, including Gemini, fall into a third-party group with no custom animation yet.

The feature stays disabled in the current beta. It appears tied to Samsung's next Galaxy AI version, expected to ship with the Galaxy S27 series in early 2027. The underlying code already works on existing hardware when enabled for testing.

## Step-by-step: what Galaxy owners can expect

You cannot turn the special AI agent Live Updates on yet. The code is present but hidden. Here is how the system is structured based on the teardown:

1. Samsung maintains a built-in list of AI agent package names.
2. The system checks this list when an app posts a Live Update.
3. Matching apps receive the bare-icon treatment in the new status bar pill.
4. Non-matching apps keep the standard colored tile.
5. Server-side updates can add or remove apps from the list at any time.
6. Google Play Services can supply additional names through its own AI-related lists.

On current Galaxy S26 devices running the One UI 9.5 beta, the new status bar remains off by default. Stable One UI 9.5 is expected after the Galaxy S27 launch. Owners of recent Galaxy phones should receive the update later in 2027.

## Tips for tracking agent activity today

While waiting for the special status bar, you can still monitor AI agents on Galaxy phones:

- Use the existing Now Bar for live activities such as media, timers, and Now Brief.
- Open the Gemini or ChatGPT app to see ongoing tasks.
- Check Modes and Routines for the Ask AI assistant action, which works with Gemini or Perplexity.
- Watch for Bixby Actions if you are on a recent beta, where recurring background tasks appear in the app.

These options give partial visibility today. The One UI 9.5 change aims to surface agent status system-wide.

![Person holding a smartphone](https://images.unsplash.com/photo-1523474438810-b04a2480633c?auto=format&fit=crop&w=800&q=80)

## Relation to broader agentic AI on Android

Google has rolled out agentic capabilities in Gemini, including background task handling. Samsung is extending similar ideas through Bixby and its system-level Personal Agent Core. The Live Updates list shows Samsung wants third-party agents from multiple companies to feel native on Galaxy devices.

This fits a wider trend. AI assistants are moving from chat windows to background work across apps. Making that work visible in the status bar reduces the chance you lose track of a multi-step task.

For more on agentic voice features, see our guide to [agentic Gemini Live on Android and iOS](/blog/agentic-gemini-live-android-ios-guide/).

## Conclusion

One UI 9.5 Beta 3 makes clear that Samsung is treating a growing set of AI apps as first-class agents. The 20-app list and the planned bare-icon Live Updates give Galaxy owners a simple way to know when those agents are active. The feature is not live yet, but the code is in place and aimed at the Galaxy S27.

Expect more details as the stable release approaches in early 2027. Until then, the existing Now Bar and individual AI apps remain the practical ways to follow agent work.

## Sources

- Android Authority: One UI 9.5 code readies AI agent Live Updates for Galaxy S27
- SammyGuru: Galaxy S27 Could Bring Dynamic Island-Style Alerts for Over 20 AI Agents
- Android Headlines: Galaxy S27 May Give AI Agents Custom Status Icons

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/zrToJG5msk8"
    title="OneUI 9.5: The Biggest Samsung Update of 2026!"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
