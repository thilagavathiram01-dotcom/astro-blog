---
title: "How to Use Gemini Helium for Fast Everyday Tasks"
description: "Step-by-step guide to Gemini Helium in the app, AI Studio and API. Learn thinking levels, pricing and tips for coding and agents."
pubDate: 2026-12-20T16:00:00
heroImage: "https://images.unsplash.com/photo-1677442136019-21780ecad995?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials"]
noindex: false
---

Google released Gemini Helium on December 18, 2026 as the faster, more efficient successor to Gemini Hydrogen. It handles high-volume workloads, parallel subagents, and complex everyday tasks while matching or beating Hydrogen’s intelligence scores at lower cost and latency.

Helium is available today in the Gemini API, Google AI Studio, Google Antigravity, the Gemini app, and for Google AI Pro and Ultra users in AI Mode in Search. Free users can access it through automatic model selection or the free tier in AI Studio.

## What Gemini Helium Offers

Helium brings best-in-class speed for its intelligence class. At the default high thinking level it matches Hydrogen’s top score while using over 40% fewer output tokens. In internal coding tests it cut estimated costs 20–30% at medium thinking and finished turns up to twice as fast at xhigh.

Key specs from Google:

- Model ID: `gemini-helium`
- Context window: 1 million tokens
- Pricing: $1.50 per million input tokens and $7.50 per million output tokens (thinking tokens count as output)
- Thinking levels: minimal (API only), low, medium, high (default), xhigh
- Inputs: text, images, audio, video, PDFs and Office documents
- Outputs: text

It leads its class on the Artificial Analysis Intelligence Index v5.1 (score of 55 at xhigh) and scores well on multi-step business workflows and agent benchmarks. Helium is also the default model for the new Gemini agent that keeps everything in one continuous conversation.

![Person working on a laptop with code on the screen](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## How to Use Gemini Helium in the Gemini App

Open the Gemini app on mobile or go to gemini.google.com on the web and sign in with your Google account.

On free accounts the model selector usually stays on Auto. Google routes suitable prompts to Helium automatically when the task fits. Some accounts already see Helium listed in the selector during rollout. Paid users and certain work accounts can select it more directly.

1. Start a new chat.
2. Check the model button near the prompt box. Leave it on Auto or select Helium if available.
3. Type a multi-step request such as “Summarise this PDF and turn the key points into a short presentation outline.”
4. Review the reply. Helium tends to produce shorter, more targeted answers than earlier models.

Because Helium powers the new Gemini agent, you can also open the Agent tab for ongoing tasks that continue across sessions. For more on agent workflows, see our guide to the [Gemini agent](/blog/how-to-set-gemini-agent-as-default-startup/).

## How to Use Gemini Helium in Google AI Studio

Google AI Studio gives the clearest control. Open aistudio.google.com, sign in, and start a new prompt.

1. In the model selector choose Gemini Helium (`gemini-helium`).
2. Set the thinking level. High is the default and works for most tasks. Drop to medium or low for faster replies on simple jobs. Use xhigh for hard multi-step coding or analysis. Minimal is available via the API for the lowest latency.
3. Optionally turn on tools such as Grounding with Google Search, code execution, or function calling.
4. Enter your prompt and run it.
5. Click “Get code” when you are ready to move the same prompt into an application.

AI Studio is free to try on both free and paid tiers. Free-tier data may be used to improve Google products; paid-tier data is not.

## How to Call Gemini Helium via the API

Install the Google Gen AI SDK and set your API key (create one in AI Studio).

```python
from google import genai

client = genai.Client()

interaction = client.interactions.create(
    model="gemini-helium",
    input="Explain the difference between thinking levels in Gemini Helium and when to use each."
)

print(interaction.output_text)
```

You can also set thinking level in the request. Helium supports parallel tool calls, structured outputs, and computer use. It defaults to automatic video processing, routing short clips one way and longer videos another for efficiency.

Pricing matches the headline rates above. Implicit caching is available at a steep discount; explicit caching is not supported on Helium. Batch and Flex tiers cut the price in half. Priority is higher.

## Tips for Best Results

Start with the high thinking level for most work. Switch to medium when you want faster iteration on code or documents. Reserve xhigh for tasks where accuracy on multi-step reasoning matters more than speed.

Helium is strong as a parallel subagent. Pair it with a larger model such as Gemini Neon for planning, then let Helium handle the high-volume execution, file lookups, and targeted edits.

For everyday tasks in the app, be specific about the output format you want. Helium responds well to requests that combine tools—search, documents, and structured summaries—in one prompt.

If you previously used Gemini Hydrogen, the transition is straightforward. Same pricing, higher efficiency, and the new minimal thinking option for latency-sensitive routing. Our earlier [guide to Gemini 4 Hydrogen](/blog/how-to-use-gemini-4-hydrogen-in-google-ai-studio/) covers the previous model if you need to compare.

![Abstract digital interface representing AI processing](https://images.unsplash.com/photo-1555949963-aa79dcee981c?auto=format&fit=crop&w=800&q=80)

## Watch a Related Demo

Google’s team has shown how AI Studio turns prompts into working applications. The same workflow applies when you select Helium.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/83zI20VYCiY"
    title="Google AI Studio: Your fastest path from prompt to production"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Helium gives you Hydrogen-class intelligence at lower latency and cost, with flexible thinking levels and strong agent support. Start in the Gemini app with Auto selection or jump into AI Studio to pick the model and thinking level yourself. From there you can export code and build with the API.

The model is rolling out globally. Check the model selector in the app or AI Studio to confirm it is available on your account.

## Sources

- [Introducing Gemini Helium – Google Blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)
- [What’s new in Gemini Helium – Google AI Studio docs](https://aistudio.google.com/docs/whats-new-gemini-helium)
- [Developer’s guide to Gemini Helium – Google Cloud](https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium)
