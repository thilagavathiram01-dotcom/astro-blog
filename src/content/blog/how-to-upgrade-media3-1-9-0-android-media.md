---
title: "How to Upgrade to Media3 1.9.0 for Android Media Apps"
description: "Step-by-step guide to Media3 1.9.0 new modules for inspecting media, building Compose UI, Cast transitions, and AV1 playback on Android."
pubDate: 2026-12-20T14:00:00
heroImage: "https://images.unsplash.com/photo-1760900051041-90417b9c110e?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "developer"]
noindex: false
---

Media3 1.9.0 brings practical upgrades that make Android media apps more reliable and easier to build. Released in December 2025, it adds four new or rewritten modules plus improvements to PreloadManager, ExoPlayer, Transformer, and MediaSession. If your app plays, edits, or inspects video and audio, these changes reduce boilerplate and improve consistency across devices.

This guide walks through the key updates and shows how to start using them in a project.

## What's New in Media3 1.9.0

The release focuses on inspection without playback, faster Compose UIs, smoother Cast handoff, and better AV1 support. PreloadManager now handles caching and memory limits automatically. ExoPlayer gains convenience methods and safer defaults. Transformer simplifies speed changes and track selection. Experimental CompositionPlayer lets you preview edits in real time.

You can read the full release notes on the Android Developers Blog. The changes target common pain points without breaking existing APIs.

![Android phone showing a custom home screen interface](https://images.unsplash.com/photo-1760900051041-90417b9c110e?auto=format&fit=crop&w=800&q=80)

## Add the Dependencies

Start by updating your version catalog or build files to Media3 1.9.0. All modules must use the same version.

```kotlin
implementation("androidx.media3:media3-exoplayer:1.9.0")
implementation("androidx.media3:media3-ui:1.9.0")
implementation("androidx.media3:media3-session:1.9.0")
// Add only the modules you need
implementation("androidx.media3:media3-inspector:1.9.0")
implementation("androidx.media3:media3-ui-compose-material3:1.9.0")
implementation("androidx.media3:media3-cast:1.9.0")
```

Sync the project. Existing ExoPlayer code continues to work. New features become available once the dependencies resolve.

## Extract Metadata and Frames Without Playback

The media3-inspector module collects tools that inspect media outside of a player. Use MetadataRetriever for duration, format, and static metadata. Use FrameExtractor for thumbnails. MediaExtractorCompat replaces the platform MediaExtractor for sample-level details.

```kotlin
suspend fun extractThumbnail(context: Context, mediaItem: MediaItem) {
    FrameExtractor.Builder(context, mediaItem).build().use { extractor ->
        val thumbnail = extractor.getThumbnail().await()
        // Use the bitmap
    }
}
```

This pattern avoids starting playback just to read a duration or grab a frame. Official guides on developer.android.com cover the full AutoCloseable flow.

## Build a Material3 Compose Player UI

Previous releases offered connector code. Media3 1.9.0 adds media3-ui-compose-material3 with styled buttons and a ContentFrame. You can assemble a working player surface in a few lines and still customize styles.

```kotlin
@Composable
fun SimplePlayerUI(player: Player, modifier: Modifier = Modifier) {
    Column(modifier) {
        ContentFrame(player)
        Row(Modifier.align(Alignment.CenterHorizontally)) {
            SeekBackButton(player)
            PlayPauseButton(player)
            SeekForwardButton(player)
        }
    }
}
```

The components handle state updates for you. Extended documentation shows how to replace individual pieces if you need a fully custom look.

## Handle Cast and Local Playback Automatically

The rewritten CastPlayer switches between local ExoPlayer and remote Cast without manual state management. Wrap your ExoPlayer, attach it to a MediaSession, and add a MediaRouteButton.

```kotlin
val exoPlayer = ExoPlayer.Builder(context).build()
val castPlayer = CastPlayer.Builder(context).setLocalPlayer(exoPlayer).build()
val session = MediaSession.Builder(context, castPlayer).build()
```

In Compose:

```kotlin
@Composable
fun UIWithMediaRouteButton() {
    MediaRouteButton()
}
```

Transitions happen automatically when the user selects a Cast device. Older constructors still work but are deprecated in favor of the Builder.

![Person holding a smartphone displaying a media app](https://images.unsplash.com/photo-1596346599094-4dfa5c61fd0d?auto=format&fit=crop&w=800&q=80)

## Improve Preloading and Memory Use

PreloadManager already let you prepare media ahead of playback. Version 1.9.0 adds disk caching for ranges farther from the current item and an automatic memory cap (default 144 MB). Set a Cache on the builder and use PreloadStatus.specifiedRangeCached for larger windows without filling RAM.

DefaultLoadControl now respects the limit and releases lower-priority items when needed. This reduces crashes on devices with constrained memory.

## Other Practical Upgrades

ExoPlayer adds mute() and unmute() that restore the previous volume. It reports StuckPlayerException when progress stops unexpectedly. Wake locks are now on by default so background playback does not stall. A selectTextByDefault option simplifies subtitle toggles.

MediaSession lets you set media button preferences with standard Player commands instead of custom handlers. Transformer uses InAppMp4Muxer by default for consistent containers and offers a cleaner SpeedProvider API for speed changes. EditedMediaItemSequence now requires explicit track types at construction time.

CompositionPlayer is experimental. It implements the Player interface so you can preview a Composition before exporting with Transformer. Feedback on the issue tracker helps shape the final API.

The AV1 extension was rewritten on top of dav1d. Build it from source if you need consistent AV1 decoding across devices.

## Tips for a Smooth Upgrade

- Update all Media3 modules to 1.9.0 together.
- Test Cast transitions on both local and remote paths.
- Measure memory use when enabling PreloadManager caching on lower-end devices.
- Check the release notes for any deprecations that affect your specific modules.
- For adaptive layouts in Compose media UIs, review related techniques in our [adaptive layouts guide](/blog/adaptive-layouts-mediaquery-jetpack-compose-guide/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/6Wh1CXzRF2k"
    title="Custom Video Player In Jetpack Compose On Android (Media3 Library)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Media3 1.9.0 reduces the code required for common media tasks and improves reliability. Start with the inspector module if you need thumbnails or metadata, add the Compose Material3 components for a quick UI, and enable the new CastPlayer if you support casting. Most existing code continues to work after a dependency bump.

Review the official release notes and developer guides for the modules you use, then test on a range of devices.

## Sources

- [Media3 1.9.0 – What’s new](https://android-developers.googleblog.com/2025/12/media3-190-whats-new.html) — Android Developers Blog, 19 December 2025
- [Media3 Jetpack release notes](https://developer.android.com/jetpack/androidx/releases/media3) — Android Developers
- [Media3 inspector guide](https://developer.android.com/media/media3/inspector) — Android Developers
- [Media3 Compose UI guide](https://developer.android.com/media/media3/ui/compose) — Android Developers
