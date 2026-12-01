---
title: "Implement AppFunctions 1.0 Stable in Your Android App"
description: "Step-by-step guide to add Jetpack AppFunctions 1.0.0 stable so AI agents like Gemini can call features in your Android app on-device."
pubDate: 2026-12-01T14:00:00
heroImage: "https://images.unsplash.com/photo-1607252650355-f7fd0460ccdb?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "how-to", "ai-tools", "developer", "gemini"]
noindex: false
---

Jetpack AppFunctions 1.0.0 reached stable on 18 November 2026. The library lets your Android app expose typed functions that authorized agents, including Gemini, can discover and run on the device. No UI navigation is required.

This guide shows how to add the stable release, declare functions with the current annotations, register the service, and verify everything with ADB. It also notes the main changes from earlier alpha and beta versions.

If you followed an earlier guide that used alpha10 or the old `@AppFunction` annotation, the migration steps at the end will bring your code up to date. See our previous post on [adding AppFunctions to an Android app](/blog/add-appfunctions-to-android-app/) for background concepts.

## Why Use the Stable 1.0 Release

AppFunctions turn selected app features into on-device tools that match the Model Context Protocol pattern. The Android OS indexes the functions. Agents that hold the `EXECUTE_APP_FUNCTIONS` permission can list them, read their KDoc descriptions, and invoke them.

The stable release removes several experimental options and locks the public API surface. Projects that target Android 16 (API 36) or higher can ship it in production builds.

![Android phone showing home screen icons](https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c?auto=format&fit=crop&w=800&q=80)

## Project Requirements and Dependencies

Set `compileSdk` to 37 or higher and use Android Gradle Plugin 9.1.0 or newer. AppFunctions require Android 16 or higher for full support. The Jetpack library returns null from `AppFunctionManager.getInstance()` on older devices, so you do not need extra checks.

Add the stable artifacts and the KSP compiler to your module-level `build.gradle.kts`:

```kotlin
dependencies {
    implementation("androidx.appfunctions:appfunctions:1.0.0")
    ksp("androidx.appfunctions:appfunctions-compiler:1.0.0")
}
```

Apply the KSP plugin if it is not already present. Sync the project before you generate code.

## Implement a Function with Current Annotations

Create an abstract class that extends `AppFunctionService` and annotate it with `@AppFunctionServiceEntryPoint`. Inject your repository or other dependencies with Hilt or your preferred DI framework.

```kotlin
@RequiresApi(36)
@AndroidEntryPoint
@AppFunctionServiceEntryPoint(
    serviceName = "TaskAppFunctionService",
    appFunctionXmlFileName = "task_app_function_service"
)
abstract class BaseTaskAppFunctionService : AppFunctionService() {
    @Inject internal lateinit var taskRepository: TaskRepository

    /**
     * Creates a task with a title, content, or both.
     * @param createTaskParams The title and content of the task. At least one is required.
     * @return The created task, including its ID.
     */
    @AppFunctionDeclaration(isDescribedByKDoc = true)
    suspend fun createTask(
        createTaskParams: CreateTaskParams
    ): Task = withContext(Dispatchers.IO) {
        if (createTaskParams.title == null && createTaskParams.content == null) {
            throw AppFunctionInvalidArgumentException("A task needs a title, content, or both.")
        }
        val id = taskRepository.createTask(
            createTaskParams.title,
            createTaskParams.content
        )
        taskRepository.getTask(id)?.toTask()
            ?: throw AppFunctionElementNotFoundException("Task not found for ID = $id")
    }

    private fun TaskEntity.toTask() = Task(id = id, title = title, content = description)
}
```

Mark parameter and return types with `@AppFunctionSerializable(isDescribedByKDoc = true)`. Starting with 1.0.0-beta01, `isDescribedByKDoc` has no default value, so you must set it explicitly. Functions run on the main thread by default. Use `suspend` and switch to `Dispatchers.IO` for any database or network work.

## Register the Service in the Manifest

KSP generates the concrete service class and the XML schema. Declare the service and the app metadata property in `AndroidManifest.xml`:

```xml
<service
    android:name=".TaskAppFunctionService"
    android:permission="android.permission.BIND_APP_FUNCTION_SERVICE"
    android:exported="true"
    tools:targetApi="36">
    <property
        android:name="android.app.appfunctions.schema"
        android:value="app_functions_schema.xsd" />
    <property
        android:name="android.app.appfunctions.v2"
        android:value="task_app_function_service.xml" />
    <intent-filter>
        <action android:name="android.app.appfunctions.AppFunctionService" />
    </intent-filter>
</service>
<property
    android:name="android.app.appfunctions.app_metadata"
    android:resource="@xml/app_metadata" />
```

In `res/xml/app_metadata.xml`, use the `instructions` attribute (renamed from `description` in beta01) to describe when agents should prefer your tools.

![Developer workspace with laptop and phone](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Gate Functions at Runtime

Disable a function by default when it depends on login or a feature flag:

```kotlin
@AppFunctionDeclaration(isEnabled = false, isDescribedByKDoc = true)
suspend fun createTask(...): Task = ...
```

Enable it later with the generated ID constant:

```kotlin
suspend fun onFeatureEnabled(context: Context) {
    try {
        AppFunctionManager.getInstance(context)
            ?.setAppFunctionEnabled(
                BaseTaskAppFunctionServiceIds.CREATE_TASK_ID,
                AppFunctionManager.APP_FUNCTION_STATE_ENABLED
            )
    } catch (e: Exception) {
        // Indexing may not be finished on first launch
    }
}
```

## Verify the Integration

List registered functions on a connected device or emulator:

```bash
adb shell cmd app_function list-app-functions --package your.package.name
```

Execute one directly:

```bash
adb shell "cmd app_function execute-app-function \
  --package com.example.app \
  --function 'com.example.app.BaseTaskAppFunctionService#createTask' \
  --parameters '{\"createTaskParams\": {\"title\": \"Buy milk\"}}'"
```

Install the open-source testing agent from the android/appfunctions repository for interactive checks. To test with Gemini, apply for the Connected Apps Platform developer preview and follow the registration steps.

## Migration Notes from Earlier Versions

- Rename `@AppFunction` to `@AppFunctionDeclaration` (changed in alpha13).
- Ensure every function lives inside a class annotated with `@AppFunctionServiceEntryPoint` (required since alpha10).
- Set `isDescribedByKDoc = true` explicitly; it no longer has a default.
- Change the app metadata XML attribute from `description` to `instructions`.
- Remove any `appfunctions:aggregateAppFunctions` KSP argument (retired in rc01).
- Update dependency versions to 1.0.0.

The official AppFunctions Android skill contains migration rules. Install it with `android skills add appfunctions` and ask your coding agent to apply the updates.

## Security and Design Tips

Expose only actions that benefit from natural language. Return the minimum data needed. Avoid passwords, full financial details, or other highly sensitive information. Require explicit confirmation inside your app for destructive operations. Write clear KDoc so agents understand constraints and side effects.

## Conclusion

AppFunctions 1.0.0 gives you a stable way to let on-device agents call structured features in your Android app. Start with one high-value function, register the service, and verify it with ADB. As Gemini integration expands through the Connected Apps Platform, well-described functions become the reliable path for cross-app automation.

## Sources

- AppFunctions Jetpack release notes: https://developer.android.com/jetpack/androidx/releases/appfunctions
- Overview of AppFunctions: https://developer.android.com/ai/appfunctions
- Add the AppFunctions API to your app: https://developer.android.com/ai/appfunctions/add-appfunctions
- AppFunctions samples: https://github.com/android/appfunctions

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/p-PsFV6TpRU"
    title="How to make your Android app smarter with AppFunctions API"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
