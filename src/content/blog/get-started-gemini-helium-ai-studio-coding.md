---
title: "Get Started with Gemini Helium for Fast Coding"
description: "Step-by-step guide to using Gemini Helium in Google AI Studio for efficient coding with thinking levels and lower token use."
pubDate: 2026-12-24T17:00:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "ai", "productivity"]
noindex: false
---

Gemini Helium arrived on 18 December 2026 as Google's efficient model for high-volume coding and everyday tasks. At its default thinking level it matches Gemini Hydrogen's top intelligence score while using more than 40% fewer output tokens. In internal coding tests it cut estimated costs 20-30% at medium thinking and finished turns up to twice as fast at the highest setting.

You can try it free in Google AI Studio with any Google account. The model ID is gemini-helium. It supports a unified 1 million token context window, five thinking levels, and automatic video processing. Pricing on the API is $1.50 per million input tokens and $7.50 per million output tokens.

This guide shows how to open AI Studio, select Helium, adjust thinking levels, run coding prompts, and move results into a project. No code setup is required for the first tests.

![Developer workspace with multiple screens and keyboard](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## Open Google AI Studio and Select Helium

1. Go to aistudio.google.com and sign in.
2. Click Create new prompt or open Build mode if you want an app prototype.
3. In the model selector on the right, choose Gemini Helium (gemini-helium).
4. Confirm the thinking level is set to High (the default) for balanced results.

Free and paid tiers both support Helium in AI Studio. Free users also see it via Auto selection in the Gemini app for multi-step work. Pro and Ultra subscribers can pick it directly and use it in AI Mode in Search.

## Choose a Thinking Level

Helium offers five levels: Minimal, Low, Medium, High (default), and XHigh. Minimal is API-only and best for low-latency high-volume calls. Higher levels spend more tokens on reasoning before the final answer.

- Minimal or Low: quick fixes, simple refactors, short explanations.
- Medium: everyday bug fixes and unit tests. Google notes 20-30% lower estimated live coding costs versus Hydrogen here.
- High: default for most coding sessions. Matches Hydrogen intelligence with far fewer output tokens.
- XHigh: complex multi-file changes or when you need the strongest reasoning. Completes coding turns up to 2x faster in internal tests.

Start with High. Switch down if responses feel verbose or up if the model misses edge cases. The UI shows the token counter so you can compare runs.

## Run Your First Coding Prompt

Paste a short function or describe the change you want. Example prompts that work well:

- "Fix the off-by-one error in this Python function and add a unit test."
- "Refactor this React component to use fewer re-renders. Keep the same props."
- "Generate a SQL query that finds duplicate emails and shows the count."

Helium returns focused edits. Review the diff, copy the useful parts, and paste them back into your editor. For longer tasks, attach a file or paste more context; the 1M window handles full modules or small repos.

Turn on Grounding with Google Search if you need current library docs or API changes. The model cites sources when it uses them.

![Laptop showing code editor on a desk](https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=800&q=80)

## Tips for Lower Token Use and Better Results

- Be specific about the output format. Ask for "only the changed function" or "a unified diff".
- Break large changes into steps. Helium works well as a worker under a larger model like Neon for planning.
- Use Medium thinking for high-volume loops or CI checks.
- Clear the chat or start a new prompt when the context grows large; long histories increase input tokens.
- Compare side-by-side with Hydrogen on the same prompt to see the token difference.

In Google's live internal coding tests, medium thinking lowered costs while keeping quality high. XHigh finished turns faster on complex agentic coding.

## Move from AI Studio to Your Project

Once the prompt works, click the code button or copy the API snippet. The model ID is gemini-helium. In the Google Gen AI SDK set thinking_level in the generation config.

For Android apps, pair Helium with Firebase AI Logic the same way earlier models work. See our guide on [adding Gemini Helium to Android with Firebase AI Logic](/blog/add-gemini-helium-android-firebase-ai-logic/).

You can also open the same prompt in Google Antigravity for agentic coding sessions. Helium is available there for high-frequency tool calls.

## Watch a Hands-On Test

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/fxDoksmr29Y"
    title="Gemini Helium Review: I Tested Google's New AI vs Hydrogen"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Helium gives developers a fast, efficient model for daily coding without sacrificing intelligence at the default setting. Open Google AI Studio, select the model, try a thinking level, and run a real prompt from your current project. The lower token use shows up immediately in the counter. Once the workflow feels solid, move the same prompts to the API or Firebase for production apps.

## Sources

- Introducing Gemini Helium, Google Blog, 18 December 2026: https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/
- Developer's guide to Gemini Helium, Google Cloud Documentation
- Gemini Helium model page, Google AI Studio docs
