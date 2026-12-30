---
title: "How to Use Gemini Helium Thinking Levels for Better Results"
description: "Choose the right Gemini Helium thinking level from minimal to xhigh in the app, AI Studio, or API to balance speed, cost, and accuracy on everyday and coding tasks."
pubDate: 2026-12-30T16:00:00
heroImage: "https://images.unsplash.com/photo-1618477388954-7852f32655ec?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to"]
noindex: false
---

Gemini Helium gives you five thinking levels so you can match reasoning depth to the task. At its default high setting it matches the top intelligence score of the previous Hydrogen model while using over 40% fewer output tokens. Lower levels cut latency and cost further for simple work.

Helium launched on December 18, 2026 as the fast everyday model that replaced Gemini 4 Hydrogen. It is available in the Gemini app (via Auto for free users, selectable on paid plans), Google AI Studio, the Gemini API, Antigravity, and AI Mode in Search for Pro and Ultra subscribers. The model ID is gemini-helium and the context window is 1 million tokens shared across input, thinking, and output.

This guide shows how to select each level and when to use it. For cybersecurity-specific access through the Fairwind Program, see our [Gemini Helium for cyber guide](/blog/access-gemini-helium-for-cyber-fairwind-guide/).

## What the Five Thinking Levels Do

Helium offers minimal, low, medium, high (default), and xhigh. Minimal is new compared with Hydrogen and is available in the API (not always shown in every UI). Higher levels spend more tokens on internal reasoning before the final answer, which improves accuracy on complex problems but increases latency and cost.

Google states that at the default high level Helium matches Hydrogen’s top intelligence score with over 40% fewer output tokens. In internal live coding tests it lowers estimated costs by 20% to 30% at medium thinking and completes coding turns up to two times faster at xhigh. On the Artificial Analysis Intelligence Index v5.1 it scores 55 at xhigh (up from Hydrogen’s 50).

Use minimal or low for high-volume classification, extraction, or routing. Use medium for everyday interactive work. Stay on high for most coding and multi-step tasks. Reserve xhigh for hard debugging or long analysis when latency does not matter.

![Person coding on a laptop at night with city lights in the background](https://images.unsplash.com/photo-1764452008254-eed469a4fad3?auto=format&fit=crop&w=800&q=80)

## Step 1: Select Thinking Levels in the Gemini App

Open the Gemini app or gemini.google.com. Free accounts use Auto, which can route suitable prompts to Helium. Paid Google AI Plus, Pro, or Ultra plans let you pick Helium from the model menu at the bottom of the chat box.

After selecting Helium, look for the thinking control next to the model name. Available options are usually Low, Medium, and High. The app defaults to Low if you do not choose. Xhigh and minimal may not appear in the consumer app.

Test a short rewrite on Low, then the same prompt on High. High produces more careful output at the cost of a few extra seconds. Gemini keeps your model and thinking choice for the rest of that conversation.

The new Gemini agent (available in supported countries) runs on Helium by default. You cannot switch models inside an ongoing agent chat, but you can start a new one.

## Step 2: Configure Levels in Google AI Studio

Google AI Studio is the clearest place to experiment. Go to aistudio.google.com, start a new prompt, and open the model picker. Choose Gemini Helium.

The Thinking level dropdown lists Minimal, Low, Medium, High (default), and Xhigh. Change it and re-run the same prompt. Upload a PDF or short video to see how higher levels handle multimodal context.

Studio is free for testing within rate limits. Paid API tiers remove limits. This is also where you can inspect thought summaries on supported levels to understand the model’s intermediate steps.

## Step 3: Set Thinking Levels in the Gemini API

Install the Google Gen AI SDK and create a client with your API key. Pass the thinking level in the generation config.

```python
from google import genai
from google.genai import types

client = genai.Client(api_key="YOUR_API_KEY")

response = client.models.generate_content(
    model="gemini-helium",
    contents="Extract the order ID and total from this receipt text.",
    config=types.GenerateContentConfig(
        thinking_config=types.ThinkingConfig(thinking_level="MINIMAL")
    )
)
print(response.text)
```

Valid values are MINIMAL, LOW, MEDIUM, HIGH, and XHIGH. HIGH is the default if you omit the config. Minimal is API-only and best for latency-sensitive high-volume calls. For longer outputs set background=true and raise the max output tokens.

Pricing is $1.50 per million input tokens and $7.50 per million output tokens (Batch and Flex are half price). Thinking tokens count toward the output cost, so lower levels reduce the bill on repetitive work.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/MXwKRu3hSow"
    title="Gemini Helium is here with faster replies, stronger reasoning, and more help with everyday tasks"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Step 4: Match Levels to Common Tasks

Start simple and raise the level only when quality falls short:

1. Classification or JSON extraction — use MINIMAL or LOW.
2. Short rewrites, translations, or email drafts — LOW or MEDIUM.
3. Everyday coding edits and tool calls — MEDIUM or HIGH.
4. Multi-step agent workflows or document analysis — HIGH.
5. Complex debugging or long-horizon planning — XHIGH.

Google notes that MEDIUM and HIGH were retuned for higher accuracy with fewer tokens than earlier models. Independent checks show hallucination rates rise at lower levels, so avoid minimal for factual questions you will rely on.

When you need frontier depth, run Helium as a worker subagent under Neon or Carbon. Helium handles the high-volume steps while the larger model plans.

![Laptop screen showing an AI code editor interface](https://images.unsplash.com/photo-1746286720965-cccf57e56c68?auto=format&fit=crop&w=800&q=80)

## Tips for Better Results

- Ask for sources or quotes on factual tasks and allow the model to say it does not know.
- Supply clear constraints. “Use only the attached document” reduces errors more than raising the thinking level alone.
- Monitor token usage in AI Studio or API logs. The 40% output reduction at high is real only when the task fits Helium’s strengths.
- For video, Helium defaults to automatic processing that routes short clips statically and longer ones agentically.
- Test the same prompt across two levels before locking in a production default.

## Conclusion

Gemini Helium’s thinking levels let you trade a little latency for large savings in tokens and cost. Start on high for most work, drop to medium or low for volume, and use xhigh only when the extra reasoning pays off. The model is already rolling out across the Gemini app, AI Studio, and the API.

Pick the level that matches the verification you can afford, then measure the difference on your own tasks. For specialized defensive cybersecurity use, check Fairwind eligibility in our related guide.

## Sources

- Introducing Gemini Helium — https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/
- Developer's guide to Gemini Helium — https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium
- Gemini Helium model card — https://deepmind.google/models/model-cards/gemini-helium/
- Google AI Studio Gemini Helium docs — https://aistudio.google.com/docs/models/gemini-helium
