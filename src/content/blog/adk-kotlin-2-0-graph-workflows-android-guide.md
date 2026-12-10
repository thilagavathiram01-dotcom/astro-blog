---
title: "ADK for Kotlin 2.0 Graph Workflows Guide for Android & JVM"
description: "Build deterministic multi-agent graphs with the new ADK for Kotlin 2.0 DSL. ClassifierNode, fan-out, retries, and human-in-the-loop examples for Android and server-side JVM."
pubDate: 2026-12-10T12:00:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "android", "tutorials", "gemini", "developer"]
noindex: false
---

Google released **ADK for Kotlin 2.0** on December 9, 2026. The headline feature is a graph-based workflow engine with an idiomatic Kotlin DSL. You can now mix LlmAgents, typed Kotlin functions, tools, and nested workflows in one graph that runs on coroutines.

This is the next step after [ADK for Kotlin 1.0](/blog/adk-kotlin-1-0-android-agents/). Version 1.0 brought hierarchical agents and Android on-device support. Version 2.0 adds deterministic control for production services that cannot rely on an LLM to decide every next step.

## Why graph workflows instead of pure hierarchical agents

Hierarchical multi-agent systems work when an LLM should freely choose the next specialist. Production code often needs harder guarantees: fixed business rules, concurrent fan-out and fan-in, bounded retries, and human approval points that a model cannot skip.

ADK for Kotlin 2.0 solves this with the same graph model already available in ADK Python. Everything is a Node. An LlmAgent is a Node. A Workflow is a Node. You can nest them. Data flows directly from one node’s output to the next node’s input. You do not have to park intermediate values in session state.

Execution is non-blocking on Kotlin Coroutines. Nodes can call `emit(...)` to stream progress updates while still returning a typed final result. Per-node timeouts and exponential-backoff retries are declared with NodeConfig. Any function node can pause with `requestInput(...)` for human review and resume cleanly from the checkpoint.

![Developer coding on a laptop with code visible on screen](https://images.unsplash.com/photo-1461749280684-dccba630e2f6?auto=format&fit=crop&w=800&q=80)

## Meet the Kotlin workflow DSL

You declare graphs with either a fluent style or a concise infix style. The official repository ships 26 workflow samples under `examples/src/main/kotlin/com/google/adk/kt/examples/workflow`.

A common starting pattern is support-ticket triage with `ClassifierNode`. Instead of parsing free-form LLM text, you ask a structured question (multi-way Choice or binary with a probability threshold) and route on the answer.

Here is a simplified version of the official ClassifierNodeWorkflow pattern:

```kotlin
val classifier = LlmClassifier(model)
val triage = ClassifierNode(
  name = "triage",
  classifier = classifier,
  question = Choice(
    instructions = "Which team should handle this support ticket?",
    criteria = mapOf(
      "billing" to "Invoices, refunds, or subscription charges",
      "technical" to "Bugs, errors, outages, or API problems",
      "general" to "Product questions and anything else"
    )
  ),
  answerKey = "triage_answer"
)

val isUrgent = ClassifierNode(
  name = "is_urgent",
  classifier = classifier,
  question = Binary("Is this an outage or does it block production use?"),
  threshold = 0.7,
  answerKey = "urgency_answer"
)

val workflow = workflow("classifier_node") {
  chain(Start, processInput, triage).route {
    on("billing") then billingAgent
    on("technical") then isUrgent
    on("general") then faqAgent
  }
  isUrgent.route {
    on(true) then pageOncall
    on(false) then engQueue
  }
}
```

You run it the same way you run a single agent:

```kotlin
val app = App(appName = "my-app", rootNode = workflow)
val runner = InMemoryRunner(app)
runner.runAsync(userId, sessionId, newMessage).collect { event ->
  // handle streaming events
}
```

## Fan-out, fan-in, loops, retries, and human checkpoints

The infix style keeps larger topologies readable. The OrderProcessingInfixWorkflow sample runs nested fraud and inventory checks in parallel with a credit check, joins them at a barrier, then routes across risk outcomes with `anyOf` and `otherwise`. It can also loop back for re-assessment.

Retries and human-in-the-loop are first-class:

- Attach a `NodeConfig` to any node for timeouts and exponential backoff.
- Inside a function node, call `requestInput(message = "...")` to suspend until a human approves, rejects, or supplies feedback. The graph rehydrates from its checkpoint when the answer arrives.

You can inspect the full set of samples, including ResearchWorkflow (parallel researchers with a bounded review loop) and ParallelWorkerWorkflow (dynamic concurrent map), on the [GitHub workflow examples directory](https://github.com/google/adk-kotlin/tree/main/examples/src/main/kotlin/com/google/adk/kt/examples/workflow).

![Code on a computer screen in a dark environment](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/fOIGMZusCs8"
    title="Google ADK 2.0 workflows tutorial: Building reliable multi-agent systems"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Server-side JVM, Spring Boot, and Java interop

ADK for Kotlin 2.0 fits existing server stacks. The new Spring Boot WebFlux Order Support example (Kotlin and plain Java) shows the pattern: a triage agent extracts structured order data, deterministic Kotlin nodes look up the order and enforce a 30-day refund window, and KSP-generated `@Tool` functions call into a Spring OrderService bean. WebFlux exposes both a JSON endpoint and a non-blocking SSE stream of node progress via Flow.

Every workflow sample has a 1:1 Java counterpart using FunctionNodes, PublisherRunner, and CompletableFutureSessionService. ADK for Java 2.0 is planned to follow this release.

## Where it fits on Android

For straightforward on-device agents, Google recommends the higher-level ML Kit GenAI agentic APIs (which wrap ADK Kotlin internally) powered by Gemini Nano and Android MCP.

When you need complex multi-agent orchestration, hybrid on-device + cloud routing (LiteRT-LM or ML Kit Gemini Nano combined with cloud Gemini via Firebase AI Logic), or custom memory and context compaction, drop down to full ADK for Kotlin. The updated [Android Compose sample](https://github.com/google/adk-kotlin/tree/main/examples/android) shows on-device and cloud backends side by side. You also get AppFunctionsToolset, Room sessions, and AppSearch memory.

Other 2.0 additions that landed across the 1.x series include AgentMode (SINGLE_TURN, TASK, CHAT), bidirectional Live API with Runner.runLive, first-party modules for Anthropic Claude, OpenAI, and Spring AI, Environments and MCP toolsets (JVM and Android), OpenTelemetry tracing, and BigQuery Agent Analytics.

## Getting started

Add the dependency:

```kotlin
implementation("com.google.adk:google-adk-kotlin-core:2.0.0")
```

Then open the [Graph Workflows documentation](https://adk.dev/graphs/#kotlin) and the [Kotlin getting started guide](https://adk.dev/get-started/kotlin/). Clone the repository and run one of the workflow samples. Spin up the Development UI to visualize the graph and export OpenTelemetry spans.

## Practical tips

- Start with a ClassifierNode for routing. Structured questions reduce brittle text parsing.
- Keep business policy in deterministic Kotlin nodes. Let LLMs handle language and extraction only.
- Use requestInput early for any action that needs human approval.
- On Android, prefer the ML Kit GenAI agentic APIs for simple cases and full ADK only when you need the graph engine or hybrid routing.
- Test on the JVM first, then move the same Workflow class to Android.

## Conclusion

ADK for Kotlin 2.0 gives Kotlin and Android developers the same production-grade graph orchestration that ADK Python already offered, expressed in idiomatic coroutines and a concise DSL. You can now build services and apps that mix agent reasoning with strict, testable control flow without leaving the JVM or the device.

If you are still on 1.x, the migration notes in the release are limited to previously deprecated APIs. Most existing agents continue to work; new workflows are additive.

## Sources

- [Announcing ADK for Kotlin 2.0 — Google Developers Blog](https://developers.googleblog.com/announcing-adk-for-kotlin-20-graph-based-workflows-and-production-ready-agents-for-the-jvm/)
- [ADK for Kotlin GitHub repository](https://github.com/google/adk-kotlin)
- [Graph Workflows documentation](https://adk.dev/graphs/#kotlin)
- [Kotlin workflow examples](https://github.com/google/adk-kotlin/tree/main/examples/src/main/kotlin/com/google/adk/kt/examples/workflow)
- [ADK 2.0 overview](https://adk.dev/2.0/)
- [Google ADK 2.0 workflows tutorial (YouTube)](https://www.youtube.com/watch?v=fOIGMZusCs8)
