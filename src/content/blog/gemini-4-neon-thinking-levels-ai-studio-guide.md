---
title: "How to Use Gemini 4 Neon Thinking Levels in AI Studio"
description: "Step-by-step guide to setting Gemini 4 Neon thinking levels in Google AI Studio for better coding, research, and analysis results."
pubDate: 2026-12-06T14:00:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials"]
noindex: false
---

Google released Gemini 4 Neon in mid-November 2026 as the model that balances frontier-level intelligence with faster end-to-end task completion. It sits between Gemini 4 Hydrogen and Gemini 4 Carbon, with a unified 1 million-token context window and four thinking levels that let you control how much reasoning the model applies.

This guide shows how to access Neon in Google AI Studio, choose the right thinking level, and run practical workflows for coding and research. All details come from Google’s official announcement and AI Studio documentation.

## What Gemini 4 Neon Offers

Neon is priced at $3 per million input tokens and $15 per million output tokens on the paid Gemini API tier. Cached input tokens cost $0.15 per million. It is not available on the free tier. The model supports text, images, audio, video, and documents as inputs, and produces text output. It includes function calling, code execution, computer use, structured outputs, and grounding with Google Search and Maps.

Google states that Neon delivers frontier-level performance on coding agent benchmarks while using fewer tokens than larger models for many tasks. It is available in Google AI Studio for Google AI Pro and Ultra subscribers, in the Gemini API for paid users, in Google Antigravity for Pro and Ultra users, and in the Gemini app for Pro and Ultra subscribers.

![Developer working on a laptop with code on the screen](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## Access Gemini 4 Neon in Google AI Studio

1. Go to [aistudio.google.com](https://aistudio.google.com) and sign in with a Google account that has Google AI Pro or Ultra.
2. Start a new chat. In the model selector, choose Gemini 4 Neon. You can also use the direct link: https://aistudio.google.com/prompts/new_chat?model=gemini-4-neon
3. Confirm the model appears as gemini-4-neon. The interface shows the thinking level control near the prompt box.
4. If you are on a free plan, upgrade to Pro or Ultra or use a paid API key to access Neon.

Once selected, Neon is ready for prompts. You can upload files, use tools, or switch to Build mode for app generation.

## Understanding the Four Thinking Levels

Neon offers four thinking levels: low, medium, high (default), and xhigh. These levels control the amount of internal reasoning before the model produces a response. Higher levels increase depth and token use. Google recommends testing all four on your tasks and keeping the lowest level that meets quality needs.

- **Low**: Fastest responses with minimal reasoning. Suitable for simple edits or straightforward questions.
- **Medium**: Balanced speed and depth for most everyday coding and analysis.
- **High** (default): Strong reasoning for complex multi-step tasks. Google highlights this as the daily driver for many workflows.
- **xhigh**: Deepest multi-step reasoning for the hardest engineering, research, or scientific problems. Uses the most tokens.

Thinking tokens are billed as output tokens. Setting a higher max output token limit helps when using elevated levels.

## Step-by-Step: Run a Coding Task with Neon

Open a new chat with Gemini 4 Neon selected.

1. Choose the thinking level. Start with high for a multi-file refactor or debugging task.
2. Paste your code or upload relevant files. Describe the goal clearly: “Refactor this Python function to use async I/O and add error handling. Keep the public interface unchanged.”
3. Add constraints if needed: “Use only the standard library. Include type hints.”
4. Submit the prompt. Watch the response. If the result is too shallow, increase to xhigh and rerun. If it is slower than needed, drop to medium.
5. Use the “Get code” button to export the request for API use once the prompt works.

For long outputs, enable long decode in the settings if available, or raise the max output tokens. Neon supports up to roughly 1 million output tokens with long decode, though synchronous calls default lower.

![Laptop screen showing programming code](https://images.unsplash.com/photo-1517694712202-14dd9538aa97?auto=format&fit=crop&w=800&q=80)

## Compare Levels on the Same Prompt

Run the identical prompt at low, medium, high, and xhigh. Note response length, accuracy, and time. Google’s evaluations show Neon at high thinking often matches or exceeds larger models on quality while finishing faster and at lower cost per task.

Document which level works for your common tasks. Many coding sessions stay at high. Research synthesis or multi-document analysis may need xhigh.

## Tips for Better Results

Keep prompts specific. Include the desired output format and any constraints up front. Neon handles large contexts well, so you can paste entire modules or papers.

Use grounding with Google Search when you need current information. It is available and billed separately after free quotas.

For agent-style work, combine Neon with tools in AI Studio or move to Google Antigravity, where Neon can act as an orchestrator directing faster Hydrogen sub-agents.

If you are migrating older prompts, remove temperature, top_p, and top_k parameters, as they are ignored or can cause errors on Gemini 4 models. Explicit caching is not supported; rely on implicit caching.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Q0ShBenKyqo"
    title="Gemini 4 Neon Is Here, And It’s a Beast!"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Related Resources on Yum News

If you want to build full Android apps with Neon, see our guide on [building Android apps with Gemini 4 Neon in AI Studio](/blog/build-android-apps-gemini-4-neon-ai-studio/).

## Sources

- Introducing Gemini 4 Neon, Google Blog, 18 November 2026: https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/
- Gemini 4 Neon model page, Google AI Studio: https://aistudio.google.com/models/neon
- What’s new in Gemini 4 Neon, Google AI Studio docs: https://aistudio.google.com/docs/whats-new-gemini-4-neon
- Gemini Developer API pricing, Google AI Studio: https://aistudio.google.com/docs/pricing

Neon gives developers a practical middle ground: strong reasoning without the full cost of the largest models. Testing the thinking levels on your own tasks is the fastest way to find the right balance for daily work.
