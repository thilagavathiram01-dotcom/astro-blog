---
title: "How to Use Gemini Helium in App and AI Studio"
description: "Step-by-step guide to select and use Gemini Helium in the Gemini app and Google AI Studio for faster, more efficient AI tasks."
pubDate: 2026-12-22T14:00:00
heroImage: "https://images.unsplash.com/photo-1677442136019-21780ecad995?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "google", "productivity"]
noindex: false
---

Google released Gemini Helium on December 18, 2026, as the successor to Hydrogen. It matches Hydrogen's top intelligence score at the default thinking level while using over 40% fewer output tokens. Pricing stays the same at $1.50 per million input tokens and $7.50 per million output tokens, with a 1 million-token context window.

Helium targets high-volume workloads, parallel subagents, and complex everyday tasks. It is available today in the Gemini app for all users (via Auto for free accounts), Google AI Studio, the Gemini API, Antigravity, and select Workspace features for Pro and Ultra subscribers. This guide shows how to access and use it in the Gemini app and AI Studio.

## What Gemini Helium improves

Helium scores 55 on the Artificial Analysis Intelligence Index v5.1 at its xhigh thinking level, up from Hydrogen's 50. It leads its class on multi-step business workflows and reduces unrequested actions and fabricated claims compared with Hydrogen in internal tests. Coding turns complete up to twice as fast at xhigh in Google's live internal tests, with 20-30% lower estimated costs at medium thinking.

It serves as the default model for the new Gemini agent. Free users reach it through Auto model selection when the prompt fits. Paid Google AI Pro and Ultra users can select it directly in the model menu.

If you develop Android apps, see our guide on [adding Gemini Helium to Android with Firebase AI Logic](/blog/add-gemini-helium-android-firebase-ai-logic/).

![Person working on laptop with code on screen](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Use Helium in the Gemini app

Open the Gemini app on Android, iOS, or the web at gemini.google.com. Sign in with your Google Account.

On free accounts, Auto model selection routes suitable prompts to Helium automatically. You cannot force it for every chat. Paid Pro and Ultra subscribers see Helium in the model picker.

To select it manually:

1. Start a new chat.
2. Tap or click the model name near the input box (it may show Auto or the current model).
3. Choose Gemini Helium from the list. Options typically include Auto, Helium, Neon, and Carbon depending on your plan and region.
4. Type your prompt and send.

Helium works well for multi-step to-dos such as turning notes into talking points, comparing options, or drafting and refining documents. Responses arrive faster with fresher grounding. For longer or more complex reasoning, the higher thinking levels available in AI Studio or the API give more control.

You can also use it with the new Gemini agent for continuous conversations that handle tasks across connected Google apps.

## Try Helium in Google AI Studio

Google AI Studio is free to use with a Google Account and lets you pick Helium by name even on free tiers (subject to rate limits). It also exposes thinking levels so you can compare results.

1. Go to aistudio.google.com and sign in.
2. Create a new prompt.
3. Open the model selector in the settings panel and choose Gemini Helium (gemini-helium).
4. Set the thinking level. Options are minimal (API-focused low-latency), low, medium, high (default), and xhigh.
5. Optionally enable grounding with Google Search or upload files, images, or short video.
6. Enter your prompt and run it.

Watch the token counter as you change thinking levels. Higher levels use more thinking tokens, which count toward output cost on paid tiers. Start with high or medium for most tasks. Drop to low or minimal for high-volume labeling or routing.

AI Studio also lets you export code or create an API key to call the model from your own projects. Treat the API key like a password.

![Laptop showing AI interface and coding](https://images.unsplash.com/photo-1551288049-bebda4e38f71?auto=format&fit=crop&w=800&q=80)

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/MXwKRu3hSow"
    title="Gemini Helium is here with faster replies, stronger reasoning, and more help with everyday tasks"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Thinking levels explained

Helium offers five thinking levels:

- Minimal: Lowest latency for high-volume simple calls (primarily API).
- Low: Fast responses for straightforward tasks.
- Medium: Balances speed and quality; often reduces coding costs 20-30% versus higher settings in Google's tests.
- High: Default. Matches Hydrogen's top intelligence while using fewer tokens.
- Xhigh: Maximum reasoning for complex multi-step or long-context work.

In the Gemini app, free users do not get the full slider. Paid users and AI Studio/API users do. Test the same prompt at different levels to see the quality-speed-cost trade-off for your use case.

## Tips for better results

Write clear prompts that state the desired output format and any constraints. For coding, ask for targeted edits rather than full rewrites. Helium prefers precise changes and reduces unnecessary re-reads of files.

Upload PDFs, images, or short videos when relevant. The model supports multimodal input and handles long context well (up to 1M tokens combined).

Use Helium as a parallel subagent while a larger model such as Neon handles planning. This combination finishes big jobs faster at lower cost.

Enable grounding when you need current information from the web. Check safety ratings and verify important facts, as with any generative model.

Monitor usage in AI Studio or the Google Cloud console if you move to paid tiers. Set budget alerts to avoid surprises.

## Limitations and availability

Free Gemini app users get Helium only through Auto selection. Direct selection requires a Google AI Pro or Ultra plan in supported regions. AI Studio and the API offer broader access with rate limits on the free tier.

Helium does not support audio generation. Context caching is implicit. Tuning is not available. Availability can vary by region and account type.

For the latest model details, check the Gemini Helium model card on DeepMind and the developer's guide on Google Cloud.

## Conclusion

Gemini Helium brings stronger performance at lower practical cost for high-volume and agentic work. Start in the Gemini app with Auto or direct selection if you have a paid plan. For testing thinking levels and building prototypes, open Google AI Studio and select gemini-helium.

Experiment with medium or high thinking on your real tasks, then adjust. Developers can call it via the Gemini API or integrate it into Android apps through Firebase AI Logic.

**Sources**

- Blog.google: Introducing Gemini Helium (December 18, 2026)
- Google DeepMind: Gemini Helium model card
- Google Cloud: Developer's guide to Gemini Helium
- Google AI Studio documentation for Gemini Helium
