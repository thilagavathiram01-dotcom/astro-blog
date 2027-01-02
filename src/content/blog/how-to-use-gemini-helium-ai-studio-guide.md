---
title: "How to Use Gemini Helium in AI Studio for Fast Results"
description: "Step-by-step guide to Gemini Helium in Google AI Studio. Select the model, set thinking levels, and prompt for coding or everyday tasks using official Google details."
pubDate: 2027-01-02T12:00:00
heroImage: "https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "developer"]
noindex: false
---

Google released Gemini Helium on December 18, 2026 as a faster, more token-efficient model for high-volume work and everyday tasks. It matches prior peak scores from Gemini Hydrogen while using over 40% fewer output tokens at the default thinking level.<grok type="render_inline_citation" citation_id="95" />

Developers and power users can test it immediately in Google AI Studio on both free and paid tiers. The model ID is gemini-helium. It supports a unified 1-million-token context window, multimodal inputs, and five thinking levels from minimal to xhigh.<grok type="render_inline_citation" citation_id="141" />

This guide walks through access, configuration, and practical prompting so you can start getting faster results today.

## What Gemini Helium Offers

Helium targets high-volume workloads, parallel subagents, computer use, coding, and complex everyday tasks. At its default high thinking level it delivers the same intelligence score as Hydrogen’s top setting while cutting output tokens. Coding turns complete up to 2x faster at xhigh in internal tests.<grok type="render_inline_citation" citation_id="95" />

Pricing on the paid tier is $1.50 per million input tokens and $7.50 per million output tokens (including thinking tokens). Free tier access is available with standard rate limits. Video processing defaults to automatic mode: short clips use static processing and longer ones switch to agentic frame selection.<grok type="render_inline_citation" citation_id="100" />

![Laptop with code on screen](https://images.unsplash.com/photo-1517433456452-f9633a875f6f?auto=format&fit=crop&w=800&q=80)

## Access Helium in Google AI Studio

1. Open [aistudio.google.com](https://aistudio.google.com) in a browser and sign in with your Google account.
2. Accept any terms if this is your first visit.
3. Create a new prompt or open an existing project.
4. In the model selector (usually top-right or in run settings), choose Gemini Helium (gemini-helium).
5. Confirm the model appears in the header before you type.

Both free and paid accounts can select it. Free users stay within project rate limits (RPM, TPM, RPD). Paid users unlock higher quotas and features such as grounding with Search or Maps.<grok type="render_inline_citation" citation_id="87" />

## Configure Thinking Levels

Helium exposes five levels:

- **Minimal**: Near-off thinking for lowest latency. Best for simple classification or routing. Higher hallucination risk on factual questions.
- **Low**: Light reasoning. Fast for straightforward edits.
- **Medium**: Balanced. Good default for most coding and document work.
- **High** (default): Matches prior top intelligence with fewer tokens.
- **XHigh**: Maximum reasoning for hard multi-step coding or analysis.

Open run settings or the model menu and pick the level before you send the prompt. Start with high or medium, then drop to low or minimal once you confirm quality on your specific task.<grok type="render_inline_citation" citation_id="141" />

## Prompt for Coding and Everyday Tasks

Keep prompts concrete. State the desired output format and any constraints.

Example coding prompt:

“Write a Python function that validates an email address using regex and returns True or False. Include a docstring and two example calls.”

For documents:

“Summarize the attached PDF in five bullet points. Quote the exact sentences you rely on. If a fact is not stated, reply ‘not stated.’”

Helium handles images, audio, video, and Office/PDF documents as inputs and returns text. For long videos it automatically selects relevant frames to save tokens.<grok type="render_inline_citation" citation_id="109" />

![Code on multiple monitors](https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=800&q=80)

## Move from Studio to the API

Once a prompt works in AI Studio, generate an API key under the API Keys page and switch to code.

Install the SDK:

```bash
pip install --upgrade google-genai
```

Minimal Python example:

```python
from google import genai

client = genai.Client(api_key="YOUR_KEY")

response = client.models.generate_content(
    model="gemini-helium",
    contents="Explain this code snippet in three sentences.",
)
print(response.text)
```

You can also use the Interactions API for multi-turn or agent-style sessions. Set thinking_level explicitly if you need something other than the high default. Helium is the default model for managed Antigravity agents as well.<grok type="render_inline_citation" citation_id="101" />

## Tips for Better Results

- Compare the same prompt at medium versus high thinking. Note speed and token count in the Studio inspector.
- For code, ask for targeted edits rather than full rewrites. Helium excels at scoped changes with fewer reverts.
- Attach files directly in Studio to test document or image understanding before writing API code.
- On free tier, watch rate limits. Switch to paid or batch mode for production volume.
- Pair Helium with the new Gemini agent for multi-step errands. Helium is the default model behind the agent’s continuous conversation.<grok type="render_inline_citation" citation_id="95" />

If you already use the Gemini agent for daily productivity, see our guide to [setting it up on mobile and web](/blog/how-to-use-new-gemini-agent-app/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/8olBU_vS62c"
    title="Everything You Need to Know About the New Gemini Agent"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Helium gives you a practical speed and cost upgrade for coding, document work, and everyday agent tasks. Open AI Studio, select the model, choose a thinking level, and run a short test prompt. Once the output matches your needs, move the same settings into the API or Antigravity.

Official details and migration notes stay on the Google AI Studio docs and the December 18 launch post.

## Sources

- Introducing Gemini Helium, Google blog, December 18, 2026. https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/
- What’s new in Gemini Helium, Google AI Studio docs. https://aistudio.google.com/docs/whats-new-gemini-helium
- Gemini Helium model page, Google AI Studio. https://aistudio.google.com/docs/models/gemini-helium
- Developer’s guide to Gemini Helium, Google Cloud. https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium
