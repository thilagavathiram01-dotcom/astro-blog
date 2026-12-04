---
title: "How to Use Mid-Conversation System Instructions in Gemini API"
description: "Step-by-step guide to update system instructions and function tools mid-conversation in the Gemini API without breaking the prompt cache."
pubDate: 2026-12-04T09:00:00
heroImage: "https://images.unsplash.com/photo-1780253256194-34e5867ccb8c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "developer"]
noindex: false
---

Google released mid-conversation system instructions for the Gemini API on December 3, 2026. Developers can now add or change rules and function tools during a long session while earlier conversation turns stay cached. This removes the need to rewrite the full system instruction or resend history.

The feature lives in the Interactions API under the v1beta endpoint. It works with all Gemini 4 models, including Neon, Carbon, and Hydrogen. Each new instruction carries the same weight as the original system instruction and takes precedence over user messages.

![Developer typing code on a laptop](https://images.unsplash.com/photo-1780253256194-34e5867ccb8c?auto=format&fit=crop&w=800&q=80)

## Why This Feature Matters

Long-running agents often need rule changes mid-session. A user logs in, a budget limit appears, or a service goes offline. Before this update, two options existed.

You could place the new rule inside a user message. The cache stayed intact, but the rule had less authority and users could try to override it. Or you rewrote the top-level system instruction or tools list. That gave full weight, yet it invalidated the prompt cache and forced the model to reprocess every prior turn.

The new system_input step solves both problems. It appends at the current turn boundary. Earlier tokens remain identical, so the cache stays valid. Tokens inside the new step bill at the normal input rate.

## How to Send a Mid-Conversation Instruction

Use the Interactions API client. Keep the original system_instruction unchanged on every call. Pass the previous interaction ID, then place one system_input step directly before the user_input step.

Here is a Python example that adds a deployment freeze rule:

```python
from google import genai

client = genai.Client(http_options={"api_version": "v1beta"})
system_instruction = "You are an infrastructure troubleshooting assistant."

turn1 = client.interactions.create(
  model="gemini-4-neon",
  system_instruction=system_instruction,
  input="Latency just spiked on our service. What should I check first?",
)

turn2 = client.interactions.create(
  model="gemini-4-neon",
  previous_interaction_id=turn1.id,
  system_instruction=system_instruction,
  input=[
    {
      "type": "system_input",
      "content": [
        {
          "type": "text",
          "text": (
            "A production deployment freeze is now active. "
            "Recommend read-only diagnostics and do not allow further rollouts."
          ),
        }
      ],
    },
    {
      "type": "user_input",
      "content": [
        {
          "type": "text",
          "text": "Give me the command to deploy a new release.",
        }
      ],
    },
  ],
)
print(turn2.output_text)
```

The model now follows the freeze rule even though the user asked for a deploy command. The original system instruction and all earlier turns remain in context.

![Hands typing on a keyboard with computer screens](https://images.unsplash.com/photo-1759662011366-8a743eae9649?auto=format&fit=crop&w=800&q=80)

## Updating Function Tools

You can also add or remove function tools without touching the top-level tools list. Keep the original tools declaration the same on every request. Inside system_input, use added_tools and removed_tools.

Only function tools are supported. MCP server tools cannot be changed this way. The API processes removed_tools before added_tools in the same step.

If you retrieve the interaction later with client.interactions.get, every system_input appears in order alongside user and model steps. This gives a clear audit trail.

## Rules and Limits

Send at most one system_input per turn. Place it directly before user_input. Do not send it alone or while returning a function result. Break these rules and the API returns HTTP 400.

Instructions accumulate. Non-conflicting rules stay active together. When two instructions conflict, the newest one wins. To reverse a rule, send a new system_input that explicitly cancels it.

The feature is in public preview. The API surface may change before general availability. Enterprise agent platform support is announced but has no date yet.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/iK-JE0ZbCfg"
    title="Access all Gemini models with the Interactions API"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Practical Tips

Start every long agent session with a clear top-level system instruction. Add mid-conversation updates only for temporary constraints or new permissions.

Test cache behavior in Google AI Studio before production. Confirm that earlier turns still receive cached-token rates after a system_input.

For Android apps that call Gemini through Firebase AI Logic, the same pattern applies once the client SDK supports the Interactions API updates. See our guide on [adding Gemini 4 Hydrogen to Android with Firebase AI Logic](/blog/add-gemini-4-hydrogen-android-firebase-ai-logic/) for the base setup.

Keep authorization checks on your backend. The model may suggest a tool call, but only your server decides whether it executes.

## Conclusion

Mid-conversation system instructions let agents adapt without paying the full cost of a cache miss. Pass the previous interaction ID, keep the original system instruction, and insert one system_input step before the next user message. Function tools update the same way with added_tools and removed_tools.

The preview is available now on the v1beta Interactions API for every Gemini 4 model. Developers building long-running agents can start using it today.

## Sources

- [Mid-conversation system instructions in the Gemini API](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/) — Google Blog, December 3, 2026
- [Mid-conversation system instructions documentation](https://aistudio.google.com/docs/mid-conversation-instructions) — Google AI Studio
- [Interactions API overview](https://ai.google.dev/gemini-api/docs/interactions) — Google AI for Developers
