---
title: "How to Use Gemini Helium Thinking Levels for Efficient Coding"
description: "Set Gemini Helium thinking levels, enable AUTO video processing, and run parallel subagents for lower-cost coding workflows."
pubDate: 2026-12-29T10:00:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials"]
noindex: false
---

Google released Gemini Helium on December 18, 2026. The model matches Hydrogen's top intelligence score at the default thinking level while using over 40% fewer output tokens. Developers get five thinking levels, automatic video processing, and strong support for parallel subagent work.

Helium targets high-volume coding, document analysis, mixed-length video, and everyday agent tasks. It is available in the Gemini API, Google AI Studio, Antigravity, and the Gemini app.

![Developer coding on a laptop with code on the screen](https://images.unsplash.com/photo-1555949963-aa79dcee981c?auto=format&fit=crop&w=800&q=80)

## What Gemini Helium delivers

At the default high thinking setting, Helium matches Hydrogen's top intelligence score on internal tests while cutting output tokens by more than 40%. Google reports lower estimated coding costs of 20% to 30% at medium thinking and up to two times faster coding turns at the xhigh level.

On the Artificial Analysis Intelligence Index v5.1, Helium scores 55 at xhigh thinking, up from 50 for Hydrogen. It also leads its class on Arena's Code Arena: WebDev leaderboard with a score of 1,755 versus Hydrogen's 1,699.

The model ID is gemini-helium. It supports a 1,048,576-token context window shared by input, thinking, and output. Pricing is $1.50 per million input tokens and $7.50 per million output tokens. Thinking tokens count as output.

## Set thinking levels for cost and speed

Helium offers five thinking levels: minimal (API only), low, medium, high (default), and xhigh. Medium and high are retuned for higher accuracy with fewer tokens than earlier models.

Use minimal or low for high-volume routing, classification, and simple summarization. Switch to high or xhigh for coding tasks, multi-step agents, and document analysis where accuracy matters more than latency.

In Google AI Studio, select the model and adjust the thinking level in the settings panel. Through the API, pass the thinking level in the request configuration.

```python
from google import genai
from google.genai import types

client = genai.Client()

response = client.models.generate_content(
    model="gemini-helium",
    contents="Refactor this function to handle edge cases cleanly.",
    config=types.GenerateContentConfig(
        thinking_config=types.ThinkingConfig(thinking_level="MEDIUM")
    )
)
print(response.text)
```

Test minimal on classification jobs first. Google notes it can raise hallucination rates, so verify outputs before relying on it for factual work.

## AUTO video processing and multimodal inputs

Helium sets video processing to AUTO by default. Short clips use static processing. Longer videos switch to agentic processing. This avoids manual duration checks and can cut tokens on long recordings by up to 88% according to Google documentation.

You can override the mode per video part if needed. The model also accepts Microsoft Office and OpenDocument files (.docx, .pptx, .xlsx, .odt, and others) as inputs, either inline or from Cloud Storage URIs.

For mixed queues of short clips and long meetings, leave the default AUTO setting. Explicit overrides help when you need consistent static frame sampling for short demos.

![Abstract visualization of data and neural network connections](https://images.unsplash.com/photo-1485827404703-89b55fcc595e?auto=format&fit=crop&w=800&q=80)

## Run parallel subagents with the Interactions API

Helium works well as a worker under a larger planner such as Gemini Neon or Carbon. The Interactions API supports server-side state for multi-turn agent loops.

Create an interaction with store set to true, then chain follow-up calls with previous_interaction_id. This keeps context for parallel research, file inspection, or unit-test writing while a frontier model coordinates the overall plan.

```python
interaction = client.interactions.create(
    model="gemini-helium",
    input="Inspect the repository structure and list files that import the auth module.",
    store=True
)

# Later turn
follow_up = client.interactions.create(
    model="gemini-helium",
    input="Draft a unit test for the first matching file.",
    previous_interaction_id=interaction.id
)
```

Internal coding tests showed developers cancel or revert Helium edits 40% less often than with Hydrogen. Pair it with Neon for complex architecture work and Helium for scoped implementation steps.

## Pricing tips and deployment

Implicit caching applies automatically on shared prefixes of 4,096 tokens or more, with a 95% read discount. Explicit caching is not supported.

Batch inference halves both input and output rates. Use it for non-interactive document queues or overnight code reviews. The free tier exists in AI Studio but may use data to improve products; switch to a paid project for production workloads that require data isolation.

Regions are limited to global and us. EU endpoints are not available for Helium. Long decodes support up to 1,048,576 output tokens when max_output_tokens exceeds 65,536 on the v1beta1 API.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/uuG2Jw5yYAg"
    title="Gemini Helium: All You Need to Know"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini Helium gives developers a practical default for everyday coding and subagent work. Match the thinking level to the task, leave video on AUTO for mixed media, and use the Interactions API when you need stateful parallel workers. The result is lower token spend and faster turns compared with Hydrogen at the same price.

For related setup steps, see our guide on [efficient coding with Gemini Helium](/blog/gemini-helium-efficient-coding-guide/).

## Sources

- [Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) - Google Blog, December 18, 2026
- [Developer's guide to Gemini Helium](https://docs.cloud.google.com/gemini/platform/models/guides/gemini-helium) - Google Cloud Documentation
- [What's new in Gemini Helium](https://aistudio.google.com/docs/whats-new-gemini-helium) - Google AI Studio
