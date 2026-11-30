---
title: "How to Build On-Device Agents with ML Kit Agentic API"
description: "Step-by-step guide to creating private on-device AI agents in Android apps using ML Kit GenAI Agentic API, Gemini Nano, and AppFunctions."
pubDate: 2026-11-30T12:00:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "ai-tools", "tutorials", "gemini"]
noindex: false
---

Android developers can now ship private, low-latency AI agents that run entirely on-device with Gemini Nano. The ML Kit GenAI Agentic API (`com.google.mlkit:genai-agent`) turns natural language into multi-step actions inside your app without sending prompts to the cloud.

This guide shows how to add an on-device agent, run multi-turn conversations, and connect tools with AppFunctions. All reasoning stays on the device.

![Android developer workspace with laptop and phone](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## Prerequisites

You need:

- Android 14 (API 34) or higher enrolled in the AICore Developer Preview program
- A supported device with Gemini Nano (check the official device list)
- minSdk 26+
- Kotlin 2.3 or higher

Enroll in the AICore preview so the system service can load Gemini Nano models.

## Add the dependencies

In your module `build.gradle.kts`:

```kotlin
dependencies {
    implementation("com.google.mlkit:genai-agent:1.0.0-alpha1")

    // Optional: for AppFunctions tools
    implementation("androidx.appfunctions:appfunctions:1.0.0-alpha13")
    ksp("androidx.appfunctions:appfunctions-compiler:1.0.0-alpha13")
}
```

Sync the project. The agent library talks to AICore under the hood.

## Create the agent and runner

Define the agent with instructions, then create an `AgentRunner`:

```kotlin
import com.google.mlkit.genai.agent.Agent
import com.google.mlkit.genai.agent.AgentRunner

val agent = Agent.builder()
    .setName("Assistant")
    .setInstructions("You are a helpful on-device assistant. Keep answers short and actionable.")
    .build()

val runner = AgentRunner(agent)
```

The runner manages sessions and communicates with Gemini Nano through AICore. Close it when the ViewModel or Activity is destroyed:

```kotlin
runner.close()
```

## Run a multi-turn conversation

Use an `AgentSession` to keep history. Stream tokens with coroutines:

```kotlin
import com.google.mlkit.genai.agent.textTokens
import com.google.mlkit.genai.prompt.Content
import kotlinx.coroutines.launch

val session = runner.getOrCreateSession("chat_session")

val prompt = Content.builder()
    .text("Help me plan a short morning routine.")
    .build()

lifecycleScope.launch {
    session.runAsync(prompt)
        .textTokens()
        .collect { token ->
            // Append token to your chat UI
        }
}
```

For one-off queries that do not need history, call `runner.runSingleTurnAsync(prompt)` instead.

![Smartphone showing code next to a laptop](https://images.unsplash.com/photo-1517430816045-df4b7de11d1d?auto=format&fit=crop&w=800&q=80)

## Add tools with AppFunctions

AppFunctions let the agent call typed methods in your app. Annotate a public method:

```kotlin
import androidx.appfunctions.AppFunctionDeclaration

@AppFunctionDeclaration(isDescribedByKDoc = true)
fun addCalendarEvent(title: String, time: String): String {
    // Save the event locally
    return "Event '$title' added for $time"
}
```

Enable discovery when building the agent:

```kotlin
val agent = Agent.builder()
    .setName("CalendarAssistant")
    .setInstructions("You help with calendar tasks.")
    .enableAppFunctions(true)
    .addAppFunctionIds("addCalendarEvent")
    .build()
```

The agent can now call the function during its reasoning loop. Tools stay on-device unless you explicitly make network calls inside them.

If you already use AppFunctions, see the existing guide on [adding AppFunctions to an Android app](/blog/add-appfunctions-to-android-app/).

## Production tips

- Check feature availability before starting a session. Function calling requires Gemini Nano 4 on supported devices.
- Keep instructions clear and short. The model works best with focused, deterministic tasks.
- Store sessions in a ViewModel so they survive rotation.
- Always close the runner to release AICore resources.
- Test on real hardware enrolled in the AICore preview. Emulators do not run Gemini Nano.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/tAy7IifZXG0"
    title="Unlock agentic capabilities in your app with ML Kit GenAI"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

The ML Kit Agentic API gives you private, multi-step agents powered by Gemini Nano. Start with a simple session, then add AppFunctions for real app actions. The entire loop stays on-device, so user prompts never leave the phone.

Enroll in the AICore preview, add the dependency, and ship your first agent today.

**Sources**

- [Get started with agentic workflows](https://developers.google.com/ml-kit/genai/agent/android/get-started)
- [Build agentic workflows with Gemini Nano](https://developers.google.com/ml-kit/genai/agent/android)
- [Local tools and function calling reference](https://developer.android.com/agents/skills/device-ai/mlkit-agent-api/references/tools_and_functions)
- Android Developers YouTube: Unlock agentic capabilities in your app with ML Kit GenAI
