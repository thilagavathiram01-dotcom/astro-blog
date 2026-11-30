---
title: "How to Build On-Device Agents with ML Kit Agentic API"
description: "Step-by-step guide to creating private on-device AI agents in Android apps using ML Kit GenAI Agentic API and Gemini Nano 4."
pubDate: 2026-11-30T12:05:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "ai-tools", "tutorials"]
noindex: false
---

Users want apps that act on natural language requests without sending every prompt to the cloud. ML Kit’s Agentic API lets you build that experience on-device with Gemini Nano 4. The AgentRunner class handles the multi-turn loop, tool calls, conversation history, and guardrails so you focus on your app’s logic.

This guide walks through setup, a basic agent, sessions, and tool integration. It follows the official ML Kit GenAI documentation for the alpha library.

![Android phone showing code on screen next to a laptop](https://images.unsplash.com/photo-1650234083227-74c0700b295a?auto=format&fit=crop&w=800&q=80)

## Prerequisites

Your project needs Android 14 (API 34) or higher. The device must be enrolled in the AICore Developer Preview program so Gemini Nano 4 is available. Check the supported-devices list on the ML Kit GenAI page for exact model versions.

Set minSdk to 26 or higher. Use Kotlin 2.3 or newer. These requirements come from the get-started guide for agentic workflows.

If you plan to expose app capabilities as tools, also prepare AppFunctions. Our earlier guide covers [adding AppFunctions to an Android app](/blog/add-appfunctions-to-android-app/).

## Add the dependencies

Open your module’s `build.gradle.kts` and add the alpha library:

```kotlin
dependencies {
    // Gemini Nano agentic workflows
    implementation("com.google.mlkit:genai-agent:1.0.0-alpha1")

    // Optional: only needed when defining tools with AppFunctions
    implementation("androidx.appfunctions:appfunctions:1.0.0-alpha13")
    ksp("androidx.appfunctions:appfunctions-compiler:1.0.0-alpha13")
}
```

Sync the project. The library is currently in alpha, so expect API changes as it moves toward stable.

## Create your first agent

An agent consists of a definition (name and instructions) and a runner that talks to AICore.

```kotlin
import com.google.mlkit.genai.agent.Agent
import com.google.mlkit.genai.agent.AgentRunner

val agent = Agent.builder()
    .setName("Assistant")
    .setInstructions("You are a helpful on-device assistant. Keep answers short and accurate.")
    .build()

val runner = AgentRunner(agent)
```

The instructions become the system prompt. Keep them focused so the model stays on task.

## Run conversations and sessions

For multi-turn chat, create or retrieve an `AgentSession`. Wrap user text in a `Content` object and collect the stream of tokens.

```kotlin
import com.google.mlkit.genai.prompt.Content
import kotlinx.coroutines.launch

val session = runner.getOrCreateSession("chat_session")

val prompt = Content.builder()
    .text("Hello! Can you help me organize my day?")
    .build()

lifecycleScope.launch {
    session.runAsync(prompt)
        .textTokens()
        .collect { token ->
            // Append token to your UI
            Log.d("Agent", token)
        }
}
```

Sessions keep history across turns. For one-shot queries that do not need history, call `runner.runSingleTurnAsync(prompt)` instead.

Close the runner when the ViewModel or Activity is destroyed:

```kotlin
runner.close()
```

This releases sessions and cancels background work.

![Smartphone displaying an Android home screen interface](https://images.unsplash.com/photo-1760900051041-90417b9c110e?auto=format&fit=crop&w=800&q=80)

## Add tools with AppFunctions

Tools let the agent query local data or trigger app actions. Enable automatic discovery of AppFunctions in the same package:

```kotlin
val agent = Agent.builder()
    .setName("OrderAssistant")
    .setInstructions("Assist users with order tracking. Use available tools to look up data.")
    .enableAppFunctions(true)
    .setMaxTurns(10)
    .build()

val runner = AgentRunner(agent)
```

The runner intercepts function calls, executes the matching Kotlin function, and feeds the result back into the loop. Define clear KDoc on your AppFunctions so the model knows when to call them.

You can also define tools manually if you prefer not to use AppFunctions. See the official “Define tools” page for the typed function declaration pattern.

## Tips for production use

- Test on a physical device enrolled in the AICore preview. Emulators may not have the latest Nano 4 model.
- Start with a low `maxTurns` value so runaway loops cannot drain battery.
- Surface tool-call events in the UI so users see what the agent is doing.
- Keep instructions and tool descriptions short. Longer context increases on-device latency.
- Handle the case when Gemini Nano is not yet downloaded. Check feature status before starting a session.
- Pair on-device agents with cloud models only when you need larger context or multimodal input. Firebase AI Logic can handle the hybrid path.

The Android Dev Summit 2026 session “Unlock agentic capabilities in your app with ML Kit GenAI” walks through a Jetpacker sample that chains multi-step actions and manages isolated session contexts. Watch it for a full end-to-end example:

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/tAy7IifZXG0"
    title="Unlock agentic capabilities in your app with ML Kit GenAI"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

The ML Kit Agentic API removes the boilerplate of building multi-turn, tool-using agents on-device. You define the agent once, let AgentRunner manage the loop, and keep user data on the device. Start with a simple session, add AppFunctions for real actions, and expand from there.

Official sources:
- [Get started with agentic workflows](https://developers.google.com/ml-kit/genai/agent/android/get-started)
- [Build agentic workflows with Gemini Nano](https://developers.google.com/ml-kit/genai/agent/android)
- [Define tools](https://developers.google.com/ml-kit/genai/agent/android/define-tools)
- [Android Dev Summit 2026 intelligent apps overview](https://developer.android.com/blog/posts/android-intelligence-system-in-app-agents-ads)
