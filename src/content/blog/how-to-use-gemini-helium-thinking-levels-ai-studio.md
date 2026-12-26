---
title: "How to Use Gemini Helium Thinking Levels in AI Studio"
description: "Step-by-step guide to select Gemini Helium thinking levels in Google AI Studio to reduce token costs and speed coding while matching Hydrogen quality."
pubDate: 2026-12-26T10:00:00
heroImage: "https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "google", "developer"]
noindex: false
---

Google released Gemini Helium on December 18, 2026, as the efficient successor to Gemini 4 Hydrogen. It matches Hydrogen's top intelligence score at the default thinking level while using over 40% fewer output tokens. Developers get five thinking levels to balance quality, latency, and cost for coding and other tasks.

Helium is available in Google AI Studio, the Gemini API, Antigravity, and the Gemini app. Its model ID is `gemini-helium`. Pricing stays at $1.50 per million input tokens and $7.50 per million output tokens. The unified context window is 1,048,576 tokens covering input, thinking, and output.

This guide shows how to select and test thinking levels for coding work inside Google AI Studio.

## What Gemini Helium thinking levels do

Thinking levels control how much internal reasoning the model performs before answering. Higher levels improve multi-step accuracy on hard coding problems but increase token use and latency. Lower levels keep responses fast and cheap for routine tasks.

Helium supports these levels:

- **minimal**: Near-zero thinking for the lowest latency. Best for extraction, classification, or high-volume simple calls. Available on Helium (API and Studio) but not on all other Gemini 4 models.
- **low**: Light reasoning with few thinking tokens. Suitable for straightforward summarization or simple tool calls.
- **medium**: Balanced option. Google notes it often lowers estimated live coding costs 20-30% versus higher settings while remaining responsive.
- **high** (default): Deeper multi-step reasoning. Recommended starting point for most coding, agent, and multimodal work.
- **xhigh**: Deepest reasoning. Use for the hardest multi-file or multi-step coding problems where high is not enough.

At the default high level, Helium matches Hydrogen's top intelligence score with over 40% fewer output tokens. Internal tests also show coding turns completing up to twice as fast at xhigh compared with Hydrogen.

![Developer coding on a laptop at night](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## Access Gemini Helium in Google AI Studio

1. Open [Google AI Studio](https://aistudio.google.com) and sign in with your Google account.
2. Click **Create new prompt** (or open an existing one).
3. In the right-hand panel, open the model picker.
4. Select **Gemini Helium** (`gemini-helium`).
5. Locate the **Thinking level** dropdown. Options are minimal, low, medium, high (default), and xhigh.
6. Choose a level and enter your prompt. The token counter on the right updates as you adjust settings.

AI Studio provides a free tier with rate limits for testing. Attach a Cloud Billing account for pay-as-you-go usage beyond free quotas. You can upload files, PDFs, or short videos and test them with different thinking levels before writing any code.

For Android app integration using the same model, see our guide on [adding Gemini Helium to Android with Firebase AI Logic](/blog/add-gemini-helium-android-firebase-ai-logic/).

## Test thinking levels on a coding task

Start with a concrete prompt so you can compare results side by side.

Example prompt:

"Write a clean Python function that reads a CSV, filters rows where the 'status' column equals 'active', and returns a summary of counts by category. Include type hints, a docstring, and basic error handling for missing columns."

Steps to compare:

1. Set thinking level to **medium** and run the prompt. Note response time and the token count shown in AI Studio.
2. Clear the output, switch to **high**, and run the identical prompt.
3. Repeat with **xhigh** if the high result needs more thorough edge-case handling.
4. Compare correctness, completeness, and the output token numbers.

Medium often produces a solid, usable function with lower token spend. High adds more defensive checks or clearer structure. xhigh may explore alternative implementations or catch subtle edge cases, at higher cost and latency.

Repeat the test with your own code snippets or error messages. Paste a failing function and ask Helium to debug it at medium versus high. Measure which level gives the best accuracy-to-cost ratio for your typical tasks.

![Laptop screen showing code](https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=800&q=80)

## Tips for coding with Helium thinking levels

Use medium as the practical default for interactive coding sessions where speed matters. Move to high or xhigh only when the task involves multi-file reasoning, complex refactoring, or debugging subtle logic errors.

Keep prompts specific. State the language, desired output format, constraints, and what "done" looks like. Vague prompts force the model to spend extra thinking tokens guessing intent.

Watch the token counter. Thinking tokens count toward the output cost. A prompt that looks short can become expensive at xhigh if the model generates long internal reasoning.

For parallel subagent workflows, run Helium at medium or low as the worker while a larger model such as Gemini Neon handles planning. This combination finishes big jobs faster and cheaper.

Test minimal on high-volume classification or extraction jobs (for example, labeling hundreds of code comments). Verify accuracy on a sample before scaling, because minimal skips most reasoning.

Export the best prompt and settings once you find a reliable level. You can then reproduce the same configuration in the Gemini API by setting the `thinking_level` parameter.

## When to choose a different model

Helium is the right choice for most everyday coding, document work, and parallel subagent tasks. Switch to Gemini Neon (`gemini-4-neon`) when you need maximum depth on the hardest problems and can accept higher cost and latency. Use Gemini Carbon or Argon for specialized workloads that match their strengths.

Helium remains the default model for the new Gemini agent in the Gemini app, so the same efficiency gains apply there.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/9lP8adok1t0"
    title="Google Gemini Agent Tutorial (FREE)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Helium gives developers fine control over reasoning depth through five thinking levels inside Google AI Studio. Start with the default high level to match previous Hydrogen quality at lower token cost, then drop to medium for faster interactive coding or raise to xhigh for the toughest problems. Test with your own prompts, watch the token counter, and lock in the level that delivers the best results for your workflow.

Official details and the latest pricing live on the Gemini Helium developer guide and the model card.

**Sources**

- Blog.google: Introducing Gemini Helium (December 18, 2026)
- Google Cloud: Developer's guide to Gemini Helium
- Google Cloud: Gemini Helium model page
- Google AI Studio: Choosing a model and What's new in Gemini Helium
- Artificial Analysis Intelligence Index results cited by Google (Helium score of 55 at xhigh)
