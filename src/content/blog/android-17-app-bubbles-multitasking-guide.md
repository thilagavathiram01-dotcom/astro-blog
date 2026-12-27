---
title: "How to Multitask with App Bubbles on Android 17"
description: "Practical guide to using App Bubbles on Android 17 for better multitasking on phones, foldables, and tablets. Step-by-step creation, Bubble Bar, tips, and fixes."
pubDate: 2026-12-27T19:00:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "how-to", "productivity"]
noindex: false
---

Android 17 turns everyday multitasking from a chore into a quick habit. App Bubbles let you float almost any app over your current screen as a compact, interactive window. Long-press an icon, tap Bubble, and the app stays available at the edge while you keep working in your main task.

This is different from the older chat-only bubbles. Android 17 makes the feature available for any app that supports multi-window mode. You can run up to five bubbles at once. On phones they stack at the edge. On foldables and tablets they sit in a dedicated Bubble Bar on the taskbar.

If you already use wireless debugging, the same long-press muscle memory helps. For setup details on ADB over Wi-Fi, see our [ADB Wi-Fi 2 wireless debugging guide](/blog/adb-wifi-2-wireless-debugging/).

## What App Bubbles actually do

An App Bubble is a system-managed floating window. It is not a widget and not split-screen. The app runs in its normal state, just smaller and always on top of whatever else is open. Tap the bubble to expand it into an interactive window. Tap outside or tap the bubble again to collapse it back to an icon.

Google documented this as a formal windowing mode in Android 17. It works on phones, foldables, and tablets. On large screens the Bubble Bar becomes part of the taskbar so you can organize, switch, and dock bubbles without hunting along the edge of the display.

The practical limit is five bubbles. Adding a sixth replaces the oldest one. This keeps the screen usable on a phone while still giving you enough room for a chat app, a notes app, a calculator, a music player, and one more utility.

## Create your first bubble

1. Make sure the device is on Android 17. Check Settings → System → About phone or the software update screen.
2. Go to the home screen or swipe up to open the app drawer.
3. Long-press the app icon you want to float. Messages, Keep, Calendar, Maps, or a music app are good starting points.
4. In the menu that appears, tap Bubble. On some screens you will see a small icon of a window shrinking toward a dot instead of the word.
5. The app opens immediately in a floating window. A circular icon appears near the edge of the screen.

Repeat the same steps for a second and third app. The system automatically groups them into a single stack. You do not need to drag them together yourself.

If the Bubble option is missing, the app may not declare multi-window support, or the manufacturer skin has not exposed the action yet. Pixel devices running the stable June 2026 release and later builds show it reliably.

![Person working with phone and laptop representing everyday multitasking](https://images.unsplash.com/photo-1551650975-87deedd944c3?auto=format&fit=crop&w=800&q=80)

## Expand, switch, collapse, and close

- **Expand:** Tap the floating bubble icon. The app opens in a window overlay while your previous activity stays underneath.
- **Switch between bubbles:** Tap a different icon in the stack. The most recently used apps tend to reorder themselves toward the front.
- **Collapse:** Tap the bubble icon again, or tap anywhere outside the floating window. The app shrinks back to the edge icon and keeps its state.
- **Move:** Drag the stack along the left or right edge. It snaps to the side so the center of the screen stays clear.
- **Close one bubble:** Long-press the icon and drag it down to the close target (usually an X at the bottom of the screen). Drop it there.
- **Close the whole stack:** Long-press the stack and drag it to the close zone.

On foldables and tablets the same actions work, but the Bubble Bar gives you an extra surface. You can also drag an app icon from the taskbar straight to the left or right side of the screen to create a bubble without going back to the home screen.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Utmu5Sk3G54"
    title="Android 17 Deep Dive: Bubbles, Gaming Upgrades, & Privacy Features"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Bubble Bar on foldables and tablets

On larger screens the Bubble Bar lives on the taskbar. It acts like a persistent dock for your floating apps.

Typical workflow:

1. Slowly swipe up from the bottom to open the taskbar (Pixel Fold and Pixel Tablet behavior).
2. Long-press an app in the taskbar, then drag it to the left or right edge and release. It becomes a bubble.
3. Or create the bubble the normal way from the home screen or app drawer; it appears in the Bubble Bar automatically.
4. Tap icons in the bar to switch. Touch and hold the bar itself to move it if it is in the way of your thumb or a keyboard case.

This layout shines when you have a document or video in the main window and need quick access to chat, notes, or a calculator. You can also run a bubble over a split-screen view on some foldables, giving you three active surfaces without leaving the current context.

Recent December 2026 updates added window handles on floating bubbles so you can drag them into split-screen or full-screen more easily. A “Move to fullscreen” shortcut appears in the manage controls on some builds.

![Hands using a smartphone next to a laptop for productivity](https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c?auto=format&fit=crop&w=800&q=80)

## Practical multitasking setups

Keep the main task full-screen and bubble the interruptions.

- **Messages + primary work.** Leave your document, browser, or map full-screen. Bubble your chat app so replies stay one tap away.
- **Video + notes.** Play a tutorial or lecture full-screen. Bubble Keep or a notes app to jot timestamps without pausing.
- **Navigation + chat.** Maps stays full-screen. Bubble Messages so the group can share a pin while you drive or walk.
- **Reference while configuring.** Bubble Settings or a password manager while you set up another app. Close it when finished so you stay under the five-bubble cap.
- **Media controls.** Bubble the music or podcast app if its notification controls feel incomplete. Expand only when you need to change tracks.

Avoid bubbling games that lock orientation, camera apps mid-capture, or banking apps you prefer behind the lock screen. Use the native App Lock action on the same long-press menu for those instead.

## Tips that keep the feature useful

Bubble utility apps, not your main full-screen task. The feature works best when one app owns the display and the others are quick interruptions.

If an app’s layout collapses inside the bubble, open it full-screen. Developers were told to support multi-window; poorly adapted apps still look cramped.

After you finish a task, close the unused bubbles. The five-app limit is easy to hit if you leave old ones open.

Closing a bubble does not sign you out or uninstall the app. Your login and data stay exactly as they were.

On non-Pixel devices the exact menu wording can differ. Search Settings for “bubbles” or “floating” if the long-press sheet looks empty. Manufacturer skins roll out Android 17 features on their own schedule.

## Troubleshooting common issues

**Bubble option missing.** Confirm Android 17 is installed. Some apps do not support multi-window. Enable Developer options and turn on “Force activities to be resizable,” then restart. Work profiles or enterprise policies can also block free-form windows.

**Bubbles disappear after reboot.** They are session-based. Recreate the ones you need. They do not persist across restarts the way pinned apps do.

**Stack feels cluttered.** Close one or two. Drag the stack to the opposite edge. On tablets, move the Bubble Bar out of the way.

**App looks broken inside the bubble.** Switch that app to full-screen. The bubble is meant for glanceable or quick-interaction tasks.

**Third-party launchers.** Official bubbles currently work best from the stock Pixel Launcher. Third-party launchers may not expose the Bubble action until Google opens the API further.

## Conclusion

App Bubbles on Android 17 give you a lightweight way to keep two or three tools available without leaving your primary app. On a phone the edge stack is enough for chat, notes, and media. On a foldable or tablet the Bubble Bar turns the same idea into a persistent dock.

Start with three apps you open repeatedly during the day. Long-press, tap Bubble, and leave the rest in the drawer. The feature stays useful when the floating windows remain shortcuts instead of a second home screen.

## Sources

- [Android 17 is here](https://android-developers.googleblog.com/2026/06/Android-17.html) — Android Developers Blog
- [The Second Beta of Android 17](https://android-developers.googleblog.com/2026/02/the-second-beta-of-android-17.html) — Android Developers Blog
- [Effortless Multitasking With App Bubbles](https://www.android.com/articles/streamline-your-workspace-with-app-bubbles/) — Android
- [How to use app bubbles on your Pixel phone with Android 17](https://www.androidauthority.com/android-17-pixel-app-bubbles-multitasking-how-use-3677868/) — Android Authority
