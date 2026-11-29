---
title: "How to Use Gemini 4 Neon in AI Studio and API"
description: "Step-by-step guide to accessing Gemini 4 Neon in Google AI Studio and via the Gemini API, including pricing, thinking levels, and code examples."
pubDate: 2026-11-29T19:15:00
heroImage: "https://images.unsplash.com/photo-1607799279861-4dd421887fb3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "developer", "google"]
noindex: false
---

Google released Gemini 4 Neon on November 18, 2026. It sits between Gemini 4 Hydrogen and Gemini 4 Carbon. Neon delivers frontier-level reasoning for complex software engineering, knowledge work, and science tasks with faster end-to-end completion and lower cost than larger models.

It features a unified 1 million-token context window that covers input, thinking, and output. Pricing is $3 per million input tokens and $15 per million output tokens. Cached input tokens cost $0.15 per million. The model is available only on the paid tier of the Gemini API.

This guide shows how to try Neon in Google AI Studio and call it from code.

## Access Gemini 4 Neon in Google AI Studio

Open Google AI Studio and sign in with a Google account that has billing enabled. Neon is not available on the free tier.

Navigate to a new chat. Select `gemini-4-neon` from the model dropdown. You can also use the direct link from Google’s announcement: aistudio.google.com/prompts/new_chat?model=gemini-4-neon.

Set the thinking level in the model settings. Options are low, medium, high (default), and xhigh. Higher levels increase reasoning depth and token use.

Paste a prompt that requires multi-step work. Examples include refactoring a multi-file codebase, analyzing a long PDF with charts, or generating production-ready code with tests. Click Get code once the result looks correct. AI Studio exports the request for the Gemini API.

Pro and Ultra subscribers can also select Neon in the Gemini app model dropdown and in Google Antigravity.

![Laptop screen showing programming code](https://images.unsplash.com/photo-1607799279861-4dd421887fb3?auto=format&fit=crop&w=800&q=80)

## Call Gemini 4 Neon with the Gemini API

Install the latest Google Gen AI SDK. Create an API key in Google AI Studio and enable billing on the associated Google Cloud project.

Use the model ID `gemini-4-neon`. The following Python example sends a coding prompt with the default high thinking level:

```python
from google import genai
from google.genai import types

client = genai.Client(api_key="YOUR_API_KEY")

response = client.models.generate_content(
    model="gemini-4-neon",
    contents="Refactor this Python function for clarity and add type hints and a docstring.",
    config=types.GenerateContentConfig(
        thinking_config=types.ThinkingConfig(
            thinking_level=types.ThinkingLevel.HIGH
        )
    )
)
print(response.text)
```

Neon accepts text, images, audio, video, and PDFs. Output is text. The unified context window is 1,048,576 tokens. Synchronous responses default to a 64K output limit. Use long decode, background execution, or continuation tokens for longer outputs up to the remaining context window.

Thinking tokens count as output tokens and are billed at the $15 rate. Setting thinking_budget or thinking_level="MINIMAL" returns an HTTP 400 error.

For Android apps, Firebase AI Logic supports Gemini 4 models. See our guide on [adding Gemini 4 Hydrogen to Android with Firebase AI Logic](/blog/add-gemini-4-hydrogen-android-firebase-ai-logic/) for the client SDK pattern. Change the model name string to `gemini-4-neon` and ensure the project uses the paid tier.

![Code on a computer monitor](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## Configure thinking levels

Neon supports four thinking levels that scale from low to xhigh. High is the default.

- Low suits high-throughput classification, routing, and summarization.
- Medium fits general coding, document Q&A, and balanced tool use.
- High handles multi-step agentic loops, complex coding, and multimodal analysis.
- Xhigh adds deeper multi-step reasoning for the hardest engineering, analytical, and scientific workloads.

Google reports that at the default high level, Neon pairs strong benchmark scores with lower cost per task than Gemini 4 Carbon. Xhigh produces the highest intelligence score while remaining more cost-efficient than competing frontier models at their top settings.

Start with high. Lower the level when latency or cost matters more than extra reasoning depth. Raise it only for tasks that benefit from extended exploration.

## Tips for production use

Enable billing and monitor token usage in the Google Cloud console. Set budget alerts because thinking tokens can increase output costs on complex tasks.

Write prompts that specify the desired output format, constraints, and success criteria. For long-running agent workflows, Neon shares progress and handles context compaction reliably.

Test with real documents, codebases, and multimodal inputs. Neon synthesizes across spreadsheets, PDFs, charts, audio, and video inside the 1M context window.

Review the official model card and safety report for known limitations and mitigation approaches. Neon maintains strong protections against severe misuse and prompt injection while reducing over-refusal on legitimate work.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Q0ShBenKyqo"
    title="Gemini 4 Neon Is Here, And It’s a Beast!"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Gemini 4 Neon is available today in Google AI Studio and the paid Gemini API. It balances frontier-level capability with speed and cost for complex coding, knowledge work, and science tasks.

Select the model in AI Studio, export working prompts as code, and control reasoning depth with thinking levels. Pair it with faster models like Hydrogen for everyday execution or deeper models like Carbon for the longest-horizon projects.

Check Google’s announcement, AI Studio documentation, and the Gemini 4 Neon model card for the latest pricing, limits, and availability details.

**Sources**

- Blog.google: Introducing Gemini 4 Neon (November 18, 2026)
- Google AI Studio: Gemini 4 Neon model page and developer guide
- Google Cloud documentation: Gemini 4 Neon model details and developer’s guide
- Google DeepMind: Gemini 4 Neon model card
