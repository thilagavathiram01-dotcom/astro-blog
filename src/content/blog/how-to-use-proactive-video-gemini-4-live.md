---
title: "How to Use Proactive Video in Gemini 4 Live"
description: "Enable proactive video in Gemini 4 Live via AI Studio toggle or Live API. Get real-time camera and screen analysis that speaks up on scene changes."
pubDate: 2026-12-03T10:00:00
heroImage: "https://images.unsplash.com/photo-1704364610940-52b509d3951f?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to"]
noindex: false
---

Google released Gemini 4 Live with a feature that changes how voice agents handle vision. Proactive video lets the model watch a live camera or screen feed and speak up only when the scene changes in a useful way. No prompt required.

This is different from standard video input. The agent stays quiet while you work. It steps in when visual guidance helps, such as spotting a missed step or describing a new object that enters the frame.

Developers can try it now in Google AI Studio with a simple toggle. The same capability is available in preview through the Gemini Live API on the `gemini-4-live` model. Aira is already testing a prototype that describes surroundings and identifies items for people who are blind or have low vision.

## What Proactive Video Does

Proactive video is off by default. When you turn it on, Gemini 4 Live analyzes incoming video frames in real time. It decides when to speak based on scene changes rather than waiting for a question.

Google reports strong results on public benchmarks designed to measure this behavior. OmniInteract tests Q&A-style interactions about streaming video. ProactiveVideoQA evaluates instruction-following for moment retrieval. Gemini 4 Live leads reported scores among streaming-capable systems on both.

The feature requires proactive audio (enabled by default on Gemini 4 Live) and appropriate turn coverage settings. Generation frequency scales with your video frame rate, which also increases token usage. Frames are sent as JPEG or PNG images at a maximum of 1 frame per second.

![Webcam mounted on a monitor for live video input](https://images.unsplash.com/photo-1701664368345-e3bec90acd53?auto=format&fit=crop&w=800&q=80)

## Enable It in Google AI Studio

The fastest way to test proactive video is through Google AI Studio.

1. Open the Live page in Google AI Studio.
2. Start a session with Gemini 4 Live.
3. Share your camera or screen.
4. Find the proactive video toggle and turn it on.

Once enabled, the agent watches the feed. It remains silent during normal activity and speaks when a change warrants a response. You can experiment with different scenes to see when it chooses to engage.

This setup is useful for quick validation before you write code. It shows the timing and relevance of unprompted responses without any API configuration.

## Use Proactive Video in the Live API

For production apps, enable the feature in your Live API session configuration. Use the `gemini-4-live` model and set `proactivity.proactive_video` to true.

Here is the Python configuration:

```python
from google import genai
from google.genai import types

client = genai.Client(http_options={"api_version": "v1beta"})

config = types.LiveConnectConfig(
    response_modalities=["AUDIO"],
    proactivity=types.ProactivityConfig(
        proactive_audio=True,
        proactive_video=True,
    ),
)

async with client.aio.live.connect(model="gemini-4-live", config=config) as session:
    # Stream video frames and audio here
    pass
```

The JavaScript equivalent is similar:

```javascript
const config = {
  responseModalities: [Modality.AUDIO],
  proactivity: {
    proactiveAudio: true,
    proactiveVideo: true,
  },
};
```

Send frames continuously with `send_realtime_input`:

```python
await session.send_realtime_input(
    video=types.Blob(
        data=frame,  # JPEG or PNG bytes
        mime_type="image/jpeg"
    )
)
```

The model watches the stream and generates audio only when the scene changes in a way that visual help is useful. You still handle normal conversation turns as usual.

Proactive video works alongside other Gemini 4 Live capabilities, including configurable thinking levels and the expanded voice library of more than 2,000 preset voices.

![Person working at a desk with a computer setup](https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=800&q=80)

## Practical Tips for Implementation

Start with a low frame rate. One frame per second is the maximum, but slower rates reduce token costs while still capturing meaningful changes.

Test with real user workflows. The model is designed to avoid unnecessary interruptions. Observe how often it speaks during typical tasks and adjust your system instructions if you need more or less proactivity.

Combine it with tool calling for richer responses. The model can describe a scene change and then call a tool to look up related information or take an action.

Monitor token usage. Because the model processes every frame for decision-making, longer sessions with higher frame rates consume more tokens than standard audio-only conversations.

For accessibility use cases like Aira’s, the feature removes the need for constant re-prompting. The agent can call out new details as they appear in the camera view.

## When to Use It

Proactive video fits applications where visual context changes over time and the user benefits from occasional guidance. Examples include assembly or repair assistance, inventory checks, navigation help, and educational demonstrations.

It is less suitable for scenarios that require constant commentary or where privacy concerns make continuous camera analysis undesirable. Users should always control when the camera or screen share is active.

If you are already building with Gemini Live, this feature extends existing real-time voice sessions with vision that knows when to contribute. See our guide on [how to use Gemini 4 Live and Live Translate](/blog/how-to-use-gemini-4-live-and-live-translate/) for the broader setup.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/J9ATZajHujo"
    title="Google's Gemini 4 Live Now Speaks Before You Ask (I Tested It)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Proactive video in Gemini 4 Live gives developers a way to build assistants that observe and respond at the right moment. Enable the toggle in Google AI Studio for immediate testing, or set `proactive_video: true` in the Live API for your applications.

The feature is available now on the `gemini-4-live` model. Start with a simple camera share, observe when the model chooses to speak, and expand from there.

## Sources

- [Introducing Gemini 4 Live and Gemini 4 Live Translate](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/)
- [Live API capabilities guide](https://aistudio.google.com/docs/live-api/capabilities)
- [Get started with Gemini Live API](https://aistudio.google.com/docs/live-api/get-started-sdk)
