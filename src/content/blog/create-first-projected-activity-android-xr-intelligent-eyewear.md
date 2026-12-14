---
title: "How to Create Your First Projected Activity for Android XR Glasses"
description: "Step-by-step guide to building your first projected activity for Android XR intelligent eyewear with Jetpack Projected library and code samples."
pubDate: 2026-12-14T17:00:00
heroImage: "https://images.unsplash.com/photo-1759884247447-beea12f8a207?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "how-to", "developer"]
noindex: false
---

Android XR intelligent eyewear from partners like Gentle Monster and Warby Parker lets you extend existing phone apps to glasses. You do this by adding a projected activity that runs on the phone and drives the glasses experience.

This keeps core logic in one place. The activity uses the Jetpack Projected library so audio, input, and hardware access work across the connected devices.

![Developer coding on a laptop with glasses](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Set Up Dependencies

Start by adding the required Jetpack XR libraries to your app's `build.gradle` file (Kotlin DSL shown):

```kotlin
dependencies {
    implementation("androidx.xr.runtime:runtime:1.1.0-alpha03")
    implementation("androidx.xr.projected:projected:1.0.0-alpha14")
    implementation("androidx.xr.arcore:arcore:1.0.0")
}
```

These versions match the current Jetpack XR SDK guidance for intelligent eyewear. Check the official compatibility table if you use a different setup.

## Declare the Activity in the Manifest

Add an activity entry that marks it as projected. This tells the system it drives the glasses and enables camera access on the glasses.

```xml
<application>
  <activity
      android:name="com.example.xr.projected.ProjectedMainActivity"
      android:exported="true"
      android:requiredDisplayCategory="android.hardware.display.category.XR_PROJECTED"
      android:label="Example activity for intelligent eyewear">
      <intent-filter>
          <action android:name="android.intent.action.MAIN" />
          <category android:name="android.intent.category.XR_PROJECTED_LAUNCHER"/>
      </intent-filter>
  </activity>
</application>
```

The `XR_PROJECTED` display category identifies it as a projected activity. The `XR_PROJECTED_LAUNCHER` category lets Gemini open it by voice using the label (for example, “Open the AI catalog sample”).

## Create the Projected Activity

Create a `ComponentActivity` that plays a greeting with `TextToSpeech`. The activity context is already projected, so speech goes to the glasses.

```kotlin
@OptIn(ExperimentalProjectedApi::class)
@RequiresApi(Build.VERSION_CODES.UPSIDE_DOWN_CAKE)
class ProjectedMainActivity : ComponentActivity() {
    private var tts: TextToSpeech? = null
    private var projectedActivity: ProjectedActivityCompat? = null

    private val inputReceiverIntent: PendingIntent by lazy {
        val intent = Intent(this, ProjectedMainActivity::class.java)
            .addFlags(Intent.FLAG_ACTIVITY_SINGLE_TOP)
        PendingIntent.getActivity(
            this, 0, intent,
            PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE
        )
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        tts = TextToSpeech(this) { status ->
            if (status == TextToSpeech.SUCCESS) {
                tts?.speak(
                    getString(R.string.welcome_message),
                    TextToSpeech.QUEUE_FLUSH, null, "welcome"
                )
            }
        }
        lifecycleScope.launch {
            val compat = ProjectedActivityCompat.create(this@ProjectedMainActivity)
            if (lifecycle.currentState == Lifecycle.State.DESTROYED) {
                compat.close()
                return@launch
            }
            compat.setActivityAsInputReceiver(inputReceiverIntent)
            projectedActivity = compat
        }
    }

    override fun onDestroy() {
        tts?.shutdown()
        tts = null
        projectedActivity?.clearActivityAsInputReceiver()
        projectedActivity?.close()
        projectedActivity = null
        super.onDestroy()
    }
}
```

Key details: opt in to experimental APIs, register for touchpad input with a `PendingIntent` using `FLAG_ACTIVITY_SINGLE_TOP`, and clean up in `onDestroy`.

## Handle Audio Focus

Request audio focus from the host (phone) context so the greeting is heard even if other audio is playing.

```kotlin
@OptIn(ExperimentalProjectedApi::class)
val hostAudioManager: AudioManager =
    ProjectedContext.createHostDeviceContext(context)
        .getSystemService(AudioManager::class.java)

val audioAttributes = AudioAttributes.Builder()
    .setUsage(AudioAttributes.USAGE_MEDIA)
    .setContentType(AudioAttributes.CONTENT_TYPE_SPEECH)
    .build()

private val focusRequest = AudioFocusRequest.Builder(AudioManager.AUDIOFOCUS_GAIN)
    .setAudioAttributes(audioAttributes)
    .setAcceptsDelayedFocusGain(true)
    .setOnAudioFocusChangeListener { /* handle change */ }
    .build()

fun requestAudioFocus(): Boolean {
    val granted = hostAudioManager.requestAudioFocus(focusRequest) ==
        AudioManager.AUDIOFOCUS_REQUEST_GRANTED
    return granted
}
```

Call this when the activity reaches `RESUMED`. Use the host context via `ProjectedContext.createHostDeviceContext`.

## Check Connection and Launch

Observe whether glasses are connected:

```kotlin
lifecycleScope.launch {
    repeatOnLifecycle(Lifecycle.State.STARTED) {
        ProjectedContext.isProjectedDeviceConnected(this@PhoneMainActivity, coroutineContext)
            .collect { isConnected ->
                // Enable launch button on phone UI
            }
    }
}
```

Launch the activity with projected options:

```kotlin
val options = ProjectedContext.createProjectedActivityOptions(context)
val intent = Intent(context, ProjectedMainActivity::class.java)
context.startActivity(intent, options.toBundle())
```

Test on the Android XR Emulator or a physical pair of intelligent eyewear.

![Close-up of hands holding glasses with a blurred city background](https://images.unsplash.com/photo-1518558406542-3dc7f0e69a40?auto=format&fit=crop&w=800&q=80)

## Tips for Production

Request runtime permissions carefully; projected activities can access glasses hardware through the projected context. Share business logic between the phone activity and the projected one.

Add earcons or subtle cues instead of long spoken prompts. Handle touchpad gestures via the input receiver you registered.

For full audio tours, camera streaming, and on-device AI, look at the XR Museum Audio Tour sample on GitHub.

You can also watch the Android Developers session on building the first AI glasses app with Glimmer and Projected:

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/-Li4Sdvvm1o"
    title="Build your first AI glasses app with Glimmer & Projected"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

Once the basic activity works, explore related patterns such as [building audio experiences for intelligent eyewear](/blog/build-audio-experiences-android-xr-intelligent-eyewear/).

## Conclusion

Creating a projected activity is the foundation for any Android XR intelligent eyewear experience. Add the dependencies, declare the activity with the correct display category and launcher intent, implement a simple activity that uses the projected context, handle audio focus on the host, and launch it with `createProjectedActivityOptions`.

From there you can add speech recognition, Gemini Live, camera access, and glanceable UI with Glimmer. Start with the official sample and iterate on the emulator before testing on hardware.

## Sources

- [Create your first activity for intelligent eyewear – Android Developers](https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/first-activity)
- [Start building audio experiences for intelligent eyewear today – Android Developers Blog](https://developer.android.com/blog/posts/start-building-audio-experiences-for-intelligent-eyewear-today)
- [Jetpack Projected library](https://developer.android.com/jetpack/androidx/releases/xr-projected)
- Android Developers YouTube: Build your first AI glasses app with Glimmer & Projected
