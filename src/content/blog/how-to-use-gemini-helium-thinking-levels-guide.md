---
title: "How to Use Gemini Helium: Thinking Levels for Everyday Tasks"
description: "Practical guide to Gemini Helium in the app and AI Studio. Set thinking levels, compare to Hydrogen, and get better results on multi-step work."
pubDate: 2027-01-01T14:00:00
heroImage: "https://images.unsplash.com/photo-1677442136019-21780ecad995?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to", "productivity"]
noindex: false
---

Google released Gemini Helium on 18 December 2026. It replaces Hydrogen as the everyday model for high-volume work and multi-step tasks. At its default thinking setting it matches Hydrogen’s top intelligence score while using over 40 percent fewer output tokens.

Helium is available in the Gemini app, Google AI Studio, the Gemini API, Antigravity and selected Workspace features. Free users reach it through Auto. Paid plans let you pick it by name and adjust thinking depth.

This guide shows how to access it, choose the right thinking level and get reliable results on ordinary tasks.

## Access Gemini Helium

Open gemini.google.com or the Gemini mobile app and sign in. On free accounts leave the model selector on Auto. Gemini routes suitable multi-step prompts to Helium automatically.

On Google AI Plus, Pro or Ultra plans open the model picker next to the prompt box and select Gemini Helium. In AI Studio create a new prompt, open the model menu and choose gemini-helium. The same model ID works in the Gemini API.

Helium carries a 1 million token context window shared across input, thinking and output. Standard API pricing is $1.50 per million input tokens and $7.50 per million output tokens (including thinking tokens).

![Laptop on a desk with notes](https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=800&q=80)

## Understand the five thinking levels

Helium supports five thinking levels. Higher levels spend more tokens on reasoning before the answer appears. Lower levels answer faster and cost less.

- Minimal (API only): lowest latency for high-volume routing or simple classification.
- Low: quick answers for straightforward queries.
- Medium: balance of speed and depth for everyday writing and analysis.
- High (default): stronger reasoning for multi-step work, coding turns and document review.
- Xhigh: maximum depth for complex debugging, long-horizon agent tasks or hard analysis.

In the Gemini app paid plans expose Low, Medium and High. AI Studio and the API expose all five. Start at High for most tasks, then drop to Medium or Low if speed matters more than depth.

## Use Helium for everyday multi-step tasks

Paste a meeting transcript or project notes and ask Helium to extract actions, owners and deadlines. At High thinking it tracks dependencies better than earlier Flash models while using fewer output tokens than Hydrogen.

For coding, open a file in AI Studio or Antigravity, select Helium and request a scoped edit. Internal tests showed medium thinking lowered estimated live coding costs 20–30 percent versus Hydrogen and finished turns up to twice as fast at xhigh.

Upload a PDF or short video. Helium processes short clips in static mode and longer ones agentically by default. Ask for a summary or specific facts; the unified context window keeps the whole document available.

## Compare with other models

Helium sits between lighter Flash models and frontier models such as Neon or Carbon. Use it for the bulk of daily work, parallel subagents and high-volume pipelines. Switch to Neon or Carbon when you need deeper single-pass reasoning on the hardest problems.

On the Artificial Analysis Intelligence Index v5.1 Helium scores 55 at xhigh versus Hydrogen’s 50. It also leads its class on several automation and coding benchmarks while remaining cheaper per task than larger competitors.

## Tips for better results

- State the goal, audience and format in one message. Helium follows structured prompts more reliably.
- Raise thinking level only when the task has multiple steps or high cost of error. Minimal and Low stay cheaper for simple work.
- Ask for sources or quotes when facts matter, and allow the model to say it does not know.
- In multi-turn chats keep the same thinking level so the model maintains consistent reasoning depth.
- For Android developers integrating Helium via Firebase AI Logic, see the related guide: [/blog/add-gemini-helium-android-firebase-ai-logic/](/blog/add-gemini-helium-android-firebase-ai-logic/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/MXwKRu3hSow"
    title="Gemini Helium is here with faster replies, stronger reasoning, and more help with everyday tasks"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Helium gives everyday users and developers a faster, more token-efficient model without dropping intelligence. Free accounts reach it through Auto. Paid plans and AI Studio let you pick the model and set thinking depth from Minimal to Xhigh.

Open the Gemini app, leave Auto on or select Helium, and try a multi-step request. Adjust the thinking level only after you see whether the default High setting already solves the task cleanly.

## Sources

- Google blog: Introducing Gemini Helium (18 December 2026)
- Google Cloud documentation: Developer's guide to Gemini Helium
- Gemini API model page for gemini-helium
- Artificial Analysis Intelligence Index results cited by Google
