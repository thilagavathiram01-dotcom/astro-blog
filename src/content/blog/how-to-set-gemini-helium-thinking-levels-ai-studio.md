---
title: "How to Set Gemini Helium Thinking Levels in AI Studio"
description: "Step-by-step guide to choosing Gemini Helium thinking levels in Google AI Studio for balanced coding quality, speed, and cost control."
pubDate: 2026-12-27T16:00:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to"]
noindex: false
---

Google released Gemini Helium on December 18, 2026 as a faster, more efficient successor to Gemini Hydrogen. It matches Hydrogen’s top intelligence scores at the default high thinking level while using over 40% fewer output tokens in Google’s tests. The model supports five thinking levels so you can trade reasoning depth for speed and lower cost.

This guide shows how to select and test those levels inside Google AI Studio, the fastest way to experiment before you move code to the API or an app.

![Person coding on a laptop with code visible on screen](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## What Thinking Levels Control

Thinking levels decide how much internal reasoning the model performs before it returns an answer. Higher levels produce more thorough analysis on complex tasks but generate more thinking tokens, which are billed at the same rate as output tokens ($7.50 per million on the paid tier).

Gemini Helium offers these levels:

- **Minimal**: Near-off thinking for the lowest latency. Best for simple classification, extraction, or routing.
- **Low**: Light reasoning for high-volume tasks such as summaries or quick rewrites.
- **Medium**: Balanced speed and quality for interactive coding and straightforward edits.
- **High** (default): Matches Hydrogen’s peak scores with fewer tokens. Recommended for most multi-step coding and tool use.
- **Xhigh**: Deepest reasoning for hard debugging or multi-document work when latency is secondary.

Google’s internal live coding tests showed 20–30% lower estimated costs at medium thinking versus Hydrogen, and up to 2× faster turns at xhigh in some cases. Independent benchmarks on the Artificial Analysis Intelligence Index place Helium at 55 at xhigh (up from Hydrogen’s 50).

You can read more about adding Helium to Android apps in our [Firebase AI Logic guide](/blog/add-gemini-helium-android-firebase-ai-logic/).

## Set Thinking Levels in Google AI Studio

Google AI Studio lets you switch models and thinking levels without writing code. Follow these steps:

1. Open [Google AI Studio](https://aistudio.google.com/) and sign in with your Google account.
2. Click **Create new prompt** or open an existing playground session.
3. In the right-hand panel, open the model picker and select **Gemini Helium** (model ID `gemini-helium`).
4. Locate the **Thinking level** dropdown. Options are Minimal, Low, Medium, High (default), and Xhigh.
5. Paste a real coding prompt—for example, “Refactor this Python function for thread safety and add unit tests.”
6. Run the prompt, then compare the response quality, token count, and latency across levels. The token counter appears in the UI.

Repeat the same prompt at Medium and High to see the difference in detail and speed. For production decisions, note the output length and any errors before you move to the API.

![Laptop screen showing programming code](https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=800&q=80)

## When to Choose Each Level

Match the level to the task:

- Use **Minimal** or **Low** for bulk processing, classification, or simple JSON extraction where speed matters more than depth.
- Choose **Medium** for live interactive coding sessions, scoped pull-request edits, or when you want lower cost on repetitive tool calls.
- Stick with **High** as the default for everyday multi-step coding, agent loops, code reviews, and document analysis.
- Reserve **Xhigh** for the hardest debugging sessions, architecture decisions, or long multi-document research where accuracy outweighs latency.

Google recommends starting at High for complex tasks, then dropping lower only after you confirm quality holds. Hallucination rates rise at lower levels on knowledge-heavy questions, so verify factual outputs.

## Tips for Better Results and Lower Cost

Test with your own code and data rather than generic examples. Upload a PDF, paste a long function, or include a short video clip to see how the model handles multimodal input at different levels.

Set a high `max_output_tokens` value when you evaluate so the limit does not truncate answers. After you find the lowest level that meets your quality bar, lock it in for similar tasks.

On the free tier, usage is rate-limited. Enable billing only when you move to production. Thinking tokens count toward the output price, so lower levels reduce both latency and spend on high-volume workloads.

You can also watch a short walkthrough of free access methods:

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/RpD7Joof75A"
    title="Use Gemini 4 Helium for FREE ( 2 Platforms )"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Helium’s thinking levels give practical control over the trade-off between intelligence, speed, and cost. Start in Google AI Studio with the High default, then measure the same prompt at Medium and Low on your actual coding tasks. Once you know which level holds quality, move the setting to the Gemini API or your app.

For Android integration details, see our earlier guide on adding Helium via Firebase AI Logic.

## Sources

- [Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) — Google Blog, December 18, 2026
- [What's new in Gemini Helium](https://aistudio.google.com/docs/whats-new-gemini-helium) — Google AI Studio documentation
- [Gemini Helium model page](https://aistudio.google.com/docs/models/gemini-helium) — Google AI Studio
- [Developer's guide to Gemini Helium](https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium) — Google Cloud
