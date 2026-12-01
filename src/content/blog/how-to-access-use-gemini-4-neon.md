---
title: "How to Access and Use Gemini 4 Neon"
description: "Step-by-step guide to select Gemini 4 Neon in the Gemini app, Google AI Studio, and API. Requirements for Pro and Ultra users plus pricing."
pubDate: 2026-12-01T14:00:00
heroImage: "https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "developer"]
noindex: false
---

Google introduced Gemini 4 Neon on November 18, 2026. The model targets complex software engineering, knowledge work, and science tasks with fast end-to-end completion. It sits in the Gemini 4 family alongside Argon, Carbon, and Hydrogen.

This guide shows how to access Neon today. It covers the Gemini app, Google AI Studio, and the Gemini API. All steps come from Google’s official announcement and model documentation.

## Who Can Use Gemini 4 Neon

Neon is not on the free tier. Google AI Pro and Ultra subscribers can select it in the Gemini app. Developers reach it through the paid Gemini API in Google AI Studio. Enterprises access it via Gemini for business and Google Antigravity.

The model uses a 1 million token context window. Pricing is $3 per million input tokens and $15 per million output tokens. Cached input tokens cost $0.15 per million. These rates appear in the official launch post.

Check your subscription status before you start. Free accounts do not see Neon in the model selector.

![Programmer coding at a multi-monitor desk](https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=800&q=80)

## Select Neon in the Gemini App

Open the Gemini app on Android, iOS, or the web. Sign in with a Google AI Pro or Ultra account.

Look for the model drop-down near the prompt box. It usually shows the current model name. Tap or click it and choose Gemini 4 Neon from the list.

The option appears only after the rollout reaches your account. Google noted that Pro and Ultra subscribers can select it. If you do not see it, update the app from the Play Store or App Store and try again later.

Once selected, Neon handles longer reasoning and multi-step work. You can still switch back to Hydrogen or another model for lighter tasks.

## Try Neon in Google AI Studio

Developers start in Google AI Studio. Open aistudio.google.com and sign in.

Create a new chat or open an existing project. In the model selector, pick gemini-4-neon. The official model page links directly to a chat with Neon pre-selected.

AI Studio requires billing enabled for the paid API tier. Neon does not run on the free quota. After you enable billing, the model becomes available for prompt testing.

Use the Get code button to export a working request once your prompt succeeds. This gives you Python, JavaScript, or REST examples that call the model ID gemini-4-neon.

![Abstract neon digital landscape](https://images.unsplash.com/photo-1762279388956-1c098163a2a8?auto=format&fit=crop&w=800&q=80)

## Call Neon Through the Gemini API

For production apps, use the Gemini API with the model string gemini-4-neon. The official quickstart in AI Studio shows the pattern.

Install the Google GenAI client library. Create a client with your API key. Then call interactions.create or the generate method with model="gemini-4-neon".

Neon supports text, images, audio, video, and PDF inputs. The unified context window holds up to 1 million tokens across input, thinking, and output. Default synchronous output is 64K tokens. Longer generations use the long decode option.

Thinking levels range from low to xhigh. Higher thinking improves complex reasoning at the cost of more tokens. Start with the default high setting and adjust based on your latency and cost needs.

## Use Neon in Google Antigravity and Business

Paid Google AI Pro and Ultra subscribers can try Neon inside Google Antigravity, the agent-first development platform. Select the model from the available options when you start an agent session.

Enterprises use Gemini for business. The model appears in the API and the model drop-down. Google Cloud documentation covers regional endpoints and additional controls.

These surfaces share the same model ID and pricing. Confirm your organization’s access before you build workflows that depend on Neon.

## Practical Tips for Better Results

Keep prompts specific. Neon handles multi-step instruction following well, but clear goals and constraints reduce back-and-forth. Mention the desired output format and any hard limits.

Monitor token use. The 1 million context is large, yet long inputs still cost money at $3 per million. Use caching for repeated system prompts to take advantage of the $0.15 rate.

Test edge cases in AI Studio first. Export the working code only after you confirm quality and cost. For Android developers, pair Neon with existing Firebase AI Logic setups. See our guide on [building Android apps with Google AI Studio](/blog/build-android-apps-google-ai-studio/) for related steps.

Update your client libraries regularly. Google ships model improvements after launch, and the model card lists known limitations and safety details.

## Conclusion

Gemini 4 Neon gives Pro and Ultra subscribers frontier-level reasoning for coding, analysis, and scientific work. Access it by selecting the model in the Gemini app, choosing gemini-4-neon in AI Studio, or calling the API with that model ID.

Confirm your subscription, enable billing for developer use, and start with a focused prompt. The official blog post and model card remain the best sources for the latest availability and pricing details.

## Sources

- [Introducing Gemini 4 Neon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/) — Google Blog, November 18, 2026
- [Gemini 4 Neon model page](https://aistudio.google.com/models/neon) — Google AI Studio
- [Gemini 4 Neon Model Card](https://deepmind.google/models/model-cards/gemini-4-neon/) — Google DeepMind

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/PxljkirVeCw"
    title="Gemini 4 Neon Just Shocked The AI Industry"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
