---
title: "How to Use Gemini Intelligence Create My Widget on Android"
description: "Step-by-step guide to Gemini Intelligence features like Create My Widget and Rambler on Pixel and Galaxy phones for custom home screen tools."
pubDate: 2026-12-28T18:00:00
heroImage: "https://images.unsplash.com/photo-1760900051041-90417b9c110e?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "android", "how-to", "pixel", "tutorials"]
noindex: false
---

Android home screens used to force a choice between stock widgets and third-party apps. Gemini Intelligence changes that. Google’s 2026 suite of proactive AI features lets supported phones build custom widgets from a plain-language description, clean up spoken text, and automate multi-step tasks across apps.

The feature set first appeared at Google I/O 2026 and began rolling out on the latest Pixel and Galaxy devices that summer. By November 2026 it had reached more Pixel 10-series phones and select Motorola models. This guide shows what is available, who can use it, and how to create your first custom widget today.

If you are building your own app widgets instead of using the system feature, the Glance approach is covered in [How to Build Adaptive Glance Widgets for Phone, Wear, Auto](/blog/adaptive-glance-widgets-phone-wear-auto/).

## What Gemini Intelligence includes

Gemini Intelligence is Google’s name for a set of AI capabilities that run on the most recent flagship Android phones. The core pieces announced in May 2026 are:

- Multi-step app automation that can book a class, fill a shopping cart from a notes list, or handle ride and food orders after you confirm the final step.
- Intelligent autofill that pulls from your connected Google data when you opt in.
- Rambler in Gboard, which turns natural speech (including filler words and mid-sentence language switches) into concise text. Audio is used only for real-time transcription and is not stored.
- Create My Widget, which generates a resizable home-screen widget from a description you type.

These features keep data processing local where possible and require an explicit confirmation before any action that spends money or sends a message. Availability is limited to devices that support Gemini Intelligence, currently centered on Pixel 10 and 11 series (excluding the 10a), recent Galaxy S26 and Z Fold/Flip models, and expanding to other flagships.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/3TSdIYMX8pw"
    title="The Android Show: I/O Edition | Gemini Intelligence"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Who can use Create My Widget right now

Create My Widget began rolling out in the November 2026 Pixel Drop for English-speaking users 18 and older in Australia, Canada, India, the United Kingdom, and the United States. It appears on Pixel 10 and Pixel 11 series phones that have Gemini Intelligence. Pixel Watch support was planned for the following weeks.

If the option is missing:

1. Check Settings > About phone for the latest system update.
2. Update the Gemini app and the Google app from the Play Store.
3. On some devices you can join the Create My Widget beta via its Play Store listing to receive the feature earlier.

The feature is still expanding. Older phones and non-English locales do not have it yet.



![Smartphone showing a custom Android home screen with app icons and widgets](https://images.unsplash.com/photo-1758770478125-4850521fd941?auto=format&fit=crop&w=800&q=80)



## Step-by-step: create a custom widget

Once the feature is active on your phone:

1. Long-press an empty area of the home screen.
2. Tap Widgets, then tap Create (or “Describe your widget”).
3. Choose whether the widget may pull data from your Google apps (Gmail, Calendar, Search) or use only web and location data.
4. Type a clear description. Examples that work well: “Show my monthly shopping spend from Gmail receipts,” “Countdown to my vacation on 15 July with flight details,” or “Cycling weather dashboard that only shows wind speed and rain chance.”
5. Review the live preview. Tap Edit if you want to refine the prompt or layout.
6. Tap Add. Resize and place the widget like any other home-screen card.

You can also start from a template (holiday countdown, sports scores, recipe ideas) and then edit the text. Most simple requests finish in under a minute. Complex live data (transit times, third-party app feeds) often become a button that opens Gemini rather than a fully independent widget.

## Tips for better results

- Be specific about the data source and the visual style. “Monthly total from Gmail receipts in a dark card” outperforms “show my spending.”
- Keep the request focused. Widgets that try to display five unrelated pieces of information usually need a second pass or become less useful.
- Test resize behavior. The generated card should reflow; if a size looks empty, remove it or edit the prompt.
- Rambler pairs well with Create My Widget. Dictate a longer description with Rambler, then paste the cleaned text into the widget builder.
- Remember the confirmation step for any automation. Gemini Intelligence will not send messages or place orders without your final tap.

## Limitations to know

Create My Widget cannot directly read data from arbitrary third-party apps. It is strongest with Google services and public web information. It is also limited to a small number of custom widgets per account in the early rollout. Audio from Rambler is discarded after transcription. Features remain English-first in the initial markets.

If you need a fully branded, always-on widget that works offline or on older devices, build one with Jetpack Glance instead. The system feature is for personal, quick custom cards.



![Person holding a modern smartphone outdoors](https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?auto=format&fit=crop&w=800&q=80)



## Conclusion

Gemini Intelligence turns the home screen into something you can describe rather than only arrange. Create My Widget lets you generate a useful card in a single prompt, Rambler cleans up natural speech, and the automation layer handles multi-step chores after you confirm. On supported Pixel and Galaxy phones the tools are already live for eligible users.

Start with one clear job—a countdown, a spending total, or a weather slice—and place the resulting widget where you glance most often. As the rollout continues, the same approach will expand to more devices and form factors.

## Sources

- [A smarter, more proactive Android with Gemini Intelligence](https://blog.google/products-and-platforms/platforms/android/gemini-intelligence/) — Google Blog, 12 May 2026
- [Gemini Intelligence: New features, on more devices](https://blog.google/products-and-platforms/platforms/android/gemini-intelligence-november-features-devices/) — Google Blog, 10 November 2026
- [The Android Show: I/O Edition | Gemini Intelligence](https://www.youtube.com/watch?v=3TSdIYMX8pw) — Android Developers, 12 May 2026
- Android Developers Blog posts on RemoteCompose and Create My Widget (May–November 2026)
