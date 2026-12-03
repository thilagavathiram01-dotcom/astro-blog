---
title: "How to Configure Thinking Levels in Gemini 4 Live"
description: "Set thinking_level in Gemini 4 Live for 0.39s fast voice replies or background reasoning on multi-step tasks via AI Studio and the Live API."
pubDate: 2026-12-03T15:00:00
heroImage: "https://images.unsplash.com/photo-1678298661282-127049e41eed?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to", "developer"]
noindex: false
---

Gemini 4 Live starts speaking in 0.39 seconds by default. Developers can raise the thinking level so the model reasons in the background on complex requests while still talking to the user. This guide shows exactly how to choose and set that level in Google AI Studio and the Live API.

The model uses one endpoint, gemini-4-live. Omitting the thinking_level parameter or setting it to MINIMAL keeps the lowest latency. Setting it to LOW, MEDIUM, or HIGH enables background reasoning, conversational fillers, and non-blocking tools. Official docs confirm the 79.6% Tau Voice v2 score at high thinking, up from 65.1% on Gemini 3.8 Live.

## Understand the two modes

Fast default mode (MINIMAL or omitted) suits simple voice chats, quick commands, and tools that return in milliseconds. The model answers immediately. turnComplete signals the end of the turn.

Deeper thinking mode (LOW, MEDIUM, or HIGH) fits multi-step support, booking agents, code tutoring, and any workflow with tools that take seconds. The model speaks updates such as “Checking options now” while it works. You track server_content.interaction_status instead of relying only on turnComplete. Status moves from IN_PROGRESS to IDLE when the full task finishes.

![Person speaking into a microphone while wearing headphones](https://images.unsplash.com/photo-1694881227503-ddc502d4b4cc?auto=format&fit=crop&w=800&q=80)

## Set thinking levels in AI Studio

1. Open [Google AI Studio Live](https://aistudio.google.com/live) and sign in.
2. Select the gemini-4-live model.
3. Look for the thinking level control. Leave it on the default fast setting or choose LOW, MEDIUM, or HIGH.
4. Start a voice session. Speak a simple question first to hear the 0.39-second response. Then try a multi-step request such as “Find flights to Seattle for next week and compare two options.”
5. With a higher thinking level the model acknowledges the request and continues speaking while it works.

You can also audition any of the 2,000+ voices and toggle proactive video in the same interface. Proactive video is covered in more detail in our [proactive video guide](/blog/how-to-use-proactive-video-gemini-4-live/).

## Configure thinking levels in the Live API

Use the GenAI SDK. For the fastest replies, omit thinking_level or set it to MINIMAL.

```python
from google import genai
from google.genai import types

client = genai.Client()

config = types.LiveConnectConfig(
    response_modalities=["AUDIO"],
)

async with client.aio.live.connect(model="gemini-4-live", config=config) as session:
    await session.send_realtime_input(
        audio=types.Blob(data=audio_bytes, mime_type="audio/pcm;rate=16000")
    )
    # Handle responses
```

For background reasoning, add a ThinkingConfig:

```python
config = types.LiveConnectConfig(
    response_modalities=["AUDIO"],
    thinking_config=types.ThinkingConfig(
        thinking_level="MEDIUM",
    ),
)
```

Replace MEDIUM with LOW or HIGH as needed. thinking_budget and XHIGH are not supported on this model.

![Close-up of a microphone and headphones in a recording setup](https://images.unsplash.com/photo-1638389746430-82c12a2d0bb2?auto=format&fit=crop&w=800&q=80)

## Handle tools and session state

In deeper thinking mode every function declaration must use behavior="NON_BLOCKING". Blocking tools and function-response scheduling raise an error.

```python
search_flights = types.FunctionDeclaration(
    name="search_flights",
    description="Searches for available flights.",
    behavior="NON_BLOCKING",
    parameters={
        "type": "OBJECT",
        "properties": {
            "destination": {"type": "STRING"},
        },
        "required": ["destination"],
    },
)
```

Track interaction status so your UI stays accurate:

```python
if message.server_content:
    status = message.server_content.interaction_status
    if status == types.InteractionStatus.IDLE:
        set_ui_state("listening")
    elif status == types.InteractionStatus.IN_PROGRESS:
        set_ui_state("thinking")
```

In fast mode you can still use both blocking and non-blocking tools plus response scheduling. The same gemini-4-live model string works for both modes.

## Choose the right level

Start with MINIMAL for customer triage, language practice, or sensor-style tools. Move to LOW when you need light planning. Use MEDIUM for typical multi-step agents. Reserve HIGH for complex diagnostics or parallel tool workflows where the 79.6% Tau Voice v2 result matters.

Higher levels increase output tokens because thinking tokens are billed as output. Test your real prompts at each level and keep the lowest setting that meets quality needs. Latency stays low because the model speaks fillers instead of going silent.

For a broader look at starting sessions, see our [Gemini 4 Live real-time voice guide](/blog/gemini-4-live-real-time-voice-guide/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/J9ATZajHujo"
    title="Google's Gemini 4 Live Now Speaks Before You Ask (I Tested It)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for production

- Always declare tools as NON_BLOCKING when thinking_level is LOW or higher.
- Update UI based on interaction_status, not only turnComplete.
- Monitor token usage; thinking tokens count toward output pricing.
- Combine with the 2,000+ voice library by setting speechConfig.voiceConfig.
- For custom brand voices, Tier 3 projects can use voice replication after consent checks.
- Roll out gradually: keep most sessions on MINIMAL and raise the level only for complex intents.

## Conclusion

Gemini 4 Live removes the old tradeoff between speed and reasoning. Set thinking_level to MINIMAL for the 0.39-second replies, or raise it to LOW, MEDIUM, or HIGH when the agent must plan and call tools. The same model and API handle both cases once you track interaction status and use non-blocking functions.

Open AI Studio, try the levels with a multi-step request, then copy the config into your Live API code. The result is a voice agent that stays conversational while it works.

## Sources

- [Introducing Gemini 4 Live and Gemini 4 Live Translate](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/) — Google, 2 December 2026
- [Thinking in the Live API](https://aistudio.google.com/docs/live-api/thinking) — Google AI Studio documentation
- [Gemini 4 Live model page](https://aistudio.google.com/docs/models/gemini-4-live) — Google AI Studio
- [Live API capabilities](https://aistudio.google.com/docs/live-api/capabilities) — Google AI Studio
