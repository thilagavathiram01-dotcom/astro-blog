---
title: "Build On-Device Agents with ML Kit GenAI Agent API"
description: "Step-by-step guide to creating autonomous on-device agents using the ML Kit GenAI Agent API, Gemini Nano, and AppFunctions on Android."
pubDate: 2026-12-23T16:00:00
heroImage: "https://images.unsplash.com/photo-1746608943132-065d1d4b3c5d?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "android", "tutorials", "gemini"]
noindex: false
---

Android developers can now build autonomous agents that run entirely on-device with Gemini Nano. The ML Kit GenAI Agent API handles multi-turn conversations, tool calling, and session management so your app stays private and responsive.

This guide shows how to add the library, define tools with AppFunctions, configure an Agent, and run sessions with AgentRunner. You need a device enrolled in the AICore Developer Preview or one that already ships Gemini Nano 4.

![Smartphone showing an AI assistant interface on a keyboard](https://images.unsplash.com/photo-1746608943132-065d1d4b3c5d?auto=format&fit=crop&w=800&q=80)

## Prerequisites

Your project must target Android 14 (API 34) or higher. Set minSdk to 26. Use Kotlin 2.1.20 or newer. Enroll the test device in the AICore Developer Preview program if Gemini Nano is not already present.

Add these dependencies to your module build.gradle.kts:

```kotlin
dependencies {
    implementation("com.google.mlkit:genai-agent:1.0.0-alpha2")
    // Optional for AppFunctions tools
    implementation("androidx.appfunctions:appfunctions:1.0.0-rc01")
    ksp("androidx.appfunctions:appfunctions-compiler:1.0.0-rc01")
}
```

Sync the project. The Agent API sits on top of the existing GenerativeModel direct-access path.

## Create the Agent and Runner

Define system instructions and enable tool discovery. Agent.builder defaults to a maximum of 10 turns to prevent runaway loops.

```kotlin
import com.google.mlkit.genai.agent.Agent
import com.google.mlkit.genai.agent.AgentRunner

val agent = Agent.builder()
    .setName("OrderAssistant")
    .setInstructions(
        "You are a helpful assistant for looking up store orders. " +
        "Use available tools to fetch order information."
    )
    .enableAppFunctions(true)
    .build()

val runner = AgentRunner(agent)
```

AgentRunner runs on Dispatchers.IO by default. Pass temperature = 0.0f if you need fully deterministic tool selection.

## Define Tools with AppFunctions

Tools are ordinary Kotlin functions annotated for the platform. The model discovers them automatically when you call enableAppFunctions(true).

```kotlin
@AppFunctionSerializable(isDescribedByKDoc = true)
data class OrderDetails(
    val orderId: String,
    val status: String,
    val eta: String
)

@AppFunctionServiceEntryPoint(
    serviceName = "OrderAppFunctionService",
    appFunctionXmlFileName = "order_app_functions"
)
abstract class OrderTools : AppFunctionService() {

    @AppFunctionDeclaration(isDescribedByKDoc = true)
    suspend fun fetchOrderDetails(orderId: String): OrderDetails =
        withContext(Dispatchers.IO) {
            OrderDetails(orderId, "Out for delivery", "2:30 PM")
        }
}
```

Register the generated service in the AndroidManifest.xml. Restrict sensitive functions with ACCESS_LEVEL_SELF so only your in-app agent can call them.

![Abstract visualization of artificial intelligence concepts](https://images.unsplash.com/photo-1717501219263-9aa2d6a768d0?auto=format&fit=crop&w=800&q=80)

## Run a Multi-Turn Session

Obtain a session from the runner. The session keeps conversation history in memory across turns.

```kotlin
val session = runner.getOrCreateSession("chat_session")

viewModelScope.launch {
    val content = Content.builder().text(userText).build()
    session.runAsync(content)
        .catch { e ->
            // Handle GenAiException codes such as MAX_TURNS_EXCEEDED
        }
        .collect { event ->
            when (event) {
                is AgentEvent.TextToken -> updateUi(event.text)
                is AgentEvent.ToolUpdate -> showToolStatus(event)
            }
        }
}
```

Close the session when the user leaves the screen. The runner also exposes runSingleTurnAsync for one-off tasks that do not need history.

## Tips for Production

Check device support before offering the agent. Call the status API and fall back to a cloud path or simpler Prompt API call when Gemini Nano is unavailable. Keep tool descriptions short and precise; the model uses the KDoc text to decide when to invoke them.

Monitor turn count. The default limit of 10 stops most loops, but complex workflows may need a higher ceiling or explicit user confirmation before side-effect tools run. Test on a real device because emulators do not host AICore.

For related on-device scoring, see our guide to the [ML Kit Decisions API](/blog/add-on-device-decisions-ml-kit-genai/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/tAy7IifZXG0"
    title="Unlock agentic capabilities in your app with ML Kit GenAI"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

The ML Kit GenAI Agent API removes the boilerplate of multi-turn orchestration and tool dispatch. Pair it with AppFunctions for private, low-latency agents that stay on the device. Start with a single tool, measure latency on your target hardware, then expand the tool set.

Official sources: Android Developers documentation for the Agent API and the Android Dev Summit talk on ML Kit GenAI agents.
