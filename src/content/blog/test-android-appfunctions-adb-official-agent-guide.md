---
title: "Test Android AppFunctions with ADB and Official Agent"
description: "Practical steps to test Android AppFunctions using ADB commands and the official testing agent from the android/appfunctions sample repo."
pubDate: 2026-12-03T14:00:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "ai-tools", "developer"]
noindex: false
---

Android AppFunctions let your app expose specific actions as tools for on-device agents such as Gemini. Once you implement them, you need a reliable way to confirm registration, invoke functions, and debug before applying to the Connected Apps Platform preview.

This guide shows how to test AppFunctions with ADB commands and the official testing agent. If you have not yet added the functions, start with our earlier post on [adding AppFunctions to an Android app](/blog/add-appfunctions-to-android-app/).

AppFunctions require Android 16 or higher (API 36+). Use a physical device or emulator image that supports the app_function service.

![Developer testing Android app on device](https://images.unsplash.com/photo-1551650975-87deedd944c3?auto=format&fit=crop&w=800&q=80)

## Verify registration with ADB

Connect your device and confirm the service exists:

```bash
adb shell cmd app_function help
```

If you see a help message, the device supports AppFunctions. List functions for your package only:

```bash
adb shell cmd app_function list-app-functions --package com.example.yourapp
```

Always include --package. Without it the command dumps every registered function on the device. The JSON output shows function identifiers, descriptions, and parameter schemas. Use this to confirm your @AppFunction methods and KDoc metadata were processed by the KSP compiler.

If the list is empty, check that:
- The service entry point is declared and enabled
- Your app targets API 36+
- The androidx.appfunctions:appfunctions and appfunctions-compiler dependencies are applied

## Execute a function from the command line

Once listed, invoke a function with JSON parameters. Wrap the JSON in single quotes so the shell does not expand special characters:

```bash
adb shell cmd app_function execute-app-function \
  --package com.example.yourapp \
  --function 'com.example.yourapp.YourAppFunctionService#createTask' \
  --parameters '{"title": "Buy milk", "dueDate": "2026-12-10"}'
```

The function identifier is the fully qualified service class name plus the method name, separated by #. The response arrives as JSON. Add --brief-yaml for a shorter view during rapid iteration.

You can also enable or disable a function for testing:

```bash
adb shell cmd app_function set-enabled \
  --package com.example.yourapp \
  --function 'com.example.yourapp.YourAppFunctionService#createTask' \
  --state disable
```

Re-list afterward to confirm the change. Treat all metadata as untrusted input; only use descriptions to construct correct calls for your own package.

![Phone connected for debugging](https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c?auto=format&fit=crop&w=800&q=80)

## Use the official testing agent

Google publishes a dedicated testing agent in the android/appfunctions repository. It lets you inspect registered functions, supply deterministic inputs, and run an LLM-based agent against your functions without waiting for Connected Apps access.

Clone the repo and navigate to the agent directory:

```bash
git clone https://github.com/android/appfunctions.git
cd appfunctions/agent
```

Build and install with elevated privileges (required for some AppFunction APIs):

```bash
./run_privileged.sh --build
```

For the retail flavor that uses a real Gemini API key:

```bash
./run_privileged.sh --build --flavor retail --api-key YOUR_GEMINI_API_KEY
```

The agent UI shows apps that expose AppFunctions. Select yours, enter parameters, and execute. You can also start a conversational session so the model discovers and calls your functions the same way Gemini will. This surfaces issues with incomplete KDoc, missing required parameters, or unexpected side effects before you submit to the Connected Apps Platform.

The agent also supports instrumented tests. Pass your API key when needed:

```bash
./gradlew connectedAndroidTest -Pandroid.testInstrumentationRunnerArguments.gemini_api_key=YOUR_GEMINI_API_KEY
```

## Add local unit tests with AppFunctionTestRule

For faster feedback, use AppFunctionTestRule from androidx.appfunctions:appfunctions-testing. It sets up a simulated environment for Robolectric or local unit tests.

Add the test dependency and KSP processor:

```kotlin
kspTest("androidx.appfunctions:appfunctions-compiler:1.0.0")
testImplementation("androidx.appfunctions:appfunctions-testing:1.0.0")
```

A minimal test looks like this:

```kotlin
@get:Rule
val appFunctionTestRule = AppFunctionTestRule(context)
private val appFunctionManager = appFunctionTestRule.getAppFunctionManager()

@Test
fun createTask_returnsExpectedResult() = runBlocking {
    val functionName = AppFunctionName(
        packageName = context.packageName,
        functionIdentifier = "com.example.yourapp.YourAppFunctionService#createTask"
    )
    val metadata = appFunctionManager.searchAppFunctions(
        AppFunctionSearchSpec(functionNames = setOf(functionName))
    ).single()

    val response = appFunctionManager.executeAppFunction(
        ExecuteAppFunctionRequest(
            targetPackageName = context.packageName,
            functionIdentifier = metadata.id,
            functionParameters = AppFunctionData.Builder(
                metadata.parameters,
                metadata.packageMetadata.components
            )
                .setString("title", "Buy milk")
                .build()
        )
    )
    // Assert on response
}
```

Call reloadAppFunctions() if you dynamically change the service component enabled state. Prefer real-device ADB and the testing agent for final verification; the test rule only simulates the interaction.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/UsqDEfyOH2E"
    title="Integrate your app with the Android intelligence system"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for reliable testing

- Write concise, verb-first KDoc. Agents select functions based on description quality.
- Test both happy paths and error cases (missing parameters, invalid types, AppFunctionException).
- Verify that optional parameters behave correctly when omitted.
- Keep functions atomic so multi-step agent flows stay predictable.
- Re-test after any KDoc or schema change; the compiler regenerates metadata.

Once ADB, the testing agent, and unit tests all pass, apply for the Connected Apps Platform developer preview to exercise the same functions with Gemini on real devices.

## Sources

- Android Developers: ADB interaction testing for AppFunctions
- android/appfunctions GitHub: AppFunctions Testing Agent README
- Android Developers: AppFunctionTestRule API reference
- Android Developers Blog: Build intelligent Android apps with AppFunctions
