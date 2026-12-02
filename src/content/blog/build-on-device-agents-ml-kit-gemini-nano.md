---
title: "How to Build On-Device Agents with ML Kit Agent API"
description: "Step-by-step guide to building private multi-turn on-device AI agents on Android using the ML Kit Agent API and Gemini Nano 4."
pubDate: 2026-12-02T14:00:00
heroImage: "https://images.unsplash.com/photo-1757310998309-87a97e562ee5?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "ai-tools", "tutorials", "gemini"]
noindex: false
---

Users now expect AI to complete multi-step tasks instead of only answering questions. The ML Kit Agent API lets you build that experience entirely on the device with Gemini Nano 4.

The AgentRunner class handles the planning loop, tool calls, conversation history, and guardrails. Your app keeps prompts private, avoids network latency, and still reaches local data or typed functions. This guide shows the setup, a first agent, and how to add tools with AppFunctions.

## Prerequisites

You need a device running Android 14 (API 34) or higher that is enrolled in the AICore Developer Preview program. Not every phone ships Gemini Nano 4 yet. Check the official device support list for Gemini Nano versions before testing.

Set minSdk to 26 or higher and use Kotlin 2.3 or later. The library itself is available as `com.google.mlkit:genai-agent:1.0.0-alpha1`.

![Hand holding a smartphone that displays lines of code](https://images.unsplash.com/photo-1757165792338-b4e8a88ae1c7?auto=format&fit=crop&w=800&q=80)

## Add the Dependencies

In your module-level `build.gradle.kts` add the agent library. If you plan to define tools, also include the AppFunctions artifacts and the KSP compiler:

```kotlin
dependencies {
    implementation("com.google.mlkit:genai-agent:1.0.0-alpha1")

    // Optional: only when defining tools with AppFunctions
    implementation("androidx.appfunctions:appfunctions:1.0.0-rc01")
    ksp("androidx.appfunctions:appfunctions-compiler:1.0.0-rc01")
}
```

Apply the KSP plugin in the same module if you use AppFunctions. The agent library does not require a compiler of its own.

## Configure and Run Your First Agent

An agent consists of a definition (instructions and optional tools) and a runner that talks to AICore. Start with a simple configuration:

```kotlin
import com.google.mlkit.genai.agent.Agent
import com.google.mlkit.genai.agent.AgentRunner

val agent = Agent.builder()
    .setName("Assistant")
    .setInstructions("You are a helpful on-device assistant.")
    .build()

val runner = AgentRunner(agent)
```

Obtain a session for multi-turn conversations. The session keeps history in memory automatically:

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
        }
}
```

For one-off queries that do not need history, call `runner.runSingleTurnAsync(prompt)` instead. Close the runner when the ViewModel or Activity is destroyed so sessions and coroutines are released.

## Add Tools with AppFunctions

Tools give the agent the ability to query local data or trigger actions. The recommended path is declarative AppFunctions. Annotate methods with `@AppFunctionDeclaration` and describe parameters in KDoc:

```kotlin
@AppFunctionDeclaration(isDescribedByKDoc = true)
suspend fun fetchOrderDetails(orderId: String): OrderDetails = withContext(Dispatchers.IO) {
    // Query local database or backend
    OrderDetails(orderId = orderId, status = "Out for delivery", eta = "2:30 PM")
}
```

Enable discovery when you build the agent:

```kotlin
val agent = Agent.builder()
    .setName("OrderAssistant")
    .setInstructions("Use tools to look up order status.")
    .enableAppFunctions(true)
    .build()
```

You can restrict discovery to specific function IDs with `addAppFunctionIds`. For internal-only tools, set the access level to `ACCESS_LEVEL_SELF` so external agents cannot call them.

If you have not yet exposed functions, start with our earlier guide on [how to add AppFunctions to an Android app](/blog/add-appfunctions-to-android-app/).

![Smartphone screen showing AI app icons including Gemini](https://images.unsplash.com/photo-1757310998309-87a97e562ee5?auto=format&fit=crop&w=800&q=80)

## Handle Streaming Events and Guardrails

`session.runAsync` returns a Flow of AgentEvent values. Collect text tokens for the response and listen for tool-call updates so you can show progress in the UI.

The Agent.Builder defaults to a maximum of 10 turns. This prevents runaway loops. For deterministic tool selection on-device, pass `temperature = 0.0f` when you construct the AgentRunner. Higher temperatures increase the chance of schema issues on mobile models.

Catch GenAiException cases such as MAX_TURNS_EXCEEDED, NOT_AVAILABLE, or BUSY. These map to clear recovery paths: show a message, fall back to a simpler prompt, or retry later.

## Tips for Production Use

- Keep system instructions short and specific. The model caches them on-device.
- Prefer typed data classes annotated with `@AppFunctionSerializable` for tool results.
- Test on a real device enrolled in the AICore preview. Emulators do not run Gemini Nano.
- Monitor battery and memory. On-device loops still consume resources; the turn limit helps.
- Combine with Firebase AI Logic when you need a hybrid path that falls back to cloud models for harder tasks.
- Use the official Android skill `android skills add mlkit-agent-api` inside Android Studio for generated scaffolding.

## Conclusion

The ML Kit Agent API turns Gemini Nano 4 into a practical on-device agent runtime. You define instructions, optionally expose typed tools through AppFunctions, and let AgentRunner manage the multi-turn loop. Prompts stay on the device, latency drops, and you control exactly which actions the agent can take.

Start with a single helpful tool, verify the flow on a supported device, then expand. As Gemini Nano 4 reaches more phones, the same code path becomes available to a larger share of your users without extra server cost.

## Sources

- Build agentic workflows with Gemini Nano: https://developer.android.com/ai/gemini-nano/mlkit-agent-api
- Get started with agentic workflows: https://developers.google.com/ml-kit/genai/agent/android/get-started
- Define tools: https://developers.google.com/ml-kit/genai/agent/android/define-tools
- Overview of the ML Kit GenAI APIs: https://developers.google.com/ml-kit/genai
- Android intelligence system: https://developer.android.com/ai/intelligence-system

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/tAy7IifZXG0"
    title="Unlock agentic capabilities in your app with ML Kit GenAI"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
