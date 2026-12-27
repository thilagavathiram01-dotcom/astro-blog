---
title: "How to Use Create My Widget on Pixel Watch with Wear OS 7.1"
description: "Practical steps to create custom Gemini widgets on Pixel Watch 4 and 5 after the Wear OS 7.1 update, including eligibility and Phone Unlock."
pubDate: 2026-12-27T10:00:00
heroImage: "https://images.unsplash.com/photo-1777496410128-926b2d0083f9?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "how-to", "pixel", "gemini"]
noindex: false
---

Wear OS 7.1 arrived on Pixel Watch 3, 4, and 5 in early December 2026 with build CP4A.261005.006. The update adds Phone to Watch Unlock and, for the newest models, Create My Widget.

Create My Widget lets you describe a widget in plain English. Gemini builds it from Gmail, Google Calendar, and Search data. The feature is limited to Pixel Watch 4 and Pixel Watch 5.

If you already use Create My Widget on a Pixel phone, the watch version follows a similar idea but lives in the widget carousel next to the watch face. For developer-side adaptive widgets that work across phone, wear, and auto, see our earlier guide on [adaptive Glance widgets](/blog/adaptive-glance-widgets-phone-wear-auto/).



![Person checking a smartwatch on their wrist](https://images.unsplash.com/photo-1788459121879-2e07ad2ac730?auto=format&fit=crop&w=800&q=80)



## Who can use Create My Widget

Not every Pixel Watch receives the feature even after the update installs.

- Pixel Watch 4 and Pixel Watch 5: supported.
- Pixel Watch 3: receives Wear OS 7.1 and Phone Unlock, but not Create My Widget.
- Pixel Watch 2 and earlier: not eligible for this update.

Additional requirements from Google support and coverage:

- You must be 18 or older.
- Watch language set to English.
- Located in Australia, Canada, India, the United States, or the United Kingdom. UK users miss Gemini Connected Apps for personal data.
- Internet connection and a signed-in Google Account on the watch.
- For personal data from Gmail or Calendar: connect Workspace to Gemini on your paired Pixel phone and set Gemini as the default assistant on the watch.

If the option is missing after the update, check that watch apps are current and that language and account settings match the list above.

## How to create a custom widget

The process starts from the existing widget area on the watch.

1. Swipe from the watch face to any current widget.
2. Touch and hold the widget.
3. Swipe right until you reach the last position.
4. Tap Add new, then Create.
5. Type or speak a description of the widget you want. Examples include a countdown to a specific date, upcoming calendar events that match a keyword, or recent emails from a particular sender.
6. Review the preview and the sources it will use.
7. Tap Add to watch.

You can edit the prompt before saving. After the widget is added, it appears in the carousel with your other widgets.

Keep prompts short and specific. A request for “next three meetings with design in the title” works better than a broad “show my calendar.”



![Smartwatch next to a smartphone and notebook on a desk](https://images.unsplash.com/photo-1568614213784-6d10da1a0a32?auto=format&fit=crop&w=800&q=80)



## Phone Unlock that arrives with the same update

Wear OS 7.1 also lets a nearby Pixel phone unlock the watch when you unlock the phone. The watch must be on your wrist.

Supported combinations include Pixel Watch 3 or newer with certain Pro models that have Ultra Wideband: Pixel 8 Pro, Pixel 9 Pro series, Pixel 10 Pro series, and Pixel 11 Pro series. A-series and non-Pro phones do not support it.

Bluetooth and Ultra Wideband must be on, and both devices need a screen lock. When conditions are met, the feature can turn on automatically. You can also toggle it in the Pixel Watch app under Watch preferences > Security > Unlock with phone.

If the watch unlocks unexpectedly, a prompt on the phone lets you lock it again.

## Practical tips for better widgets

Test one widget at a time. After adding it, swipe through the carousel and confirm the data looks correct.

If personal data does not appear, return to the phone and confirm Workspace is linked to Gemini, then set Gemini as the watch assistant and retry the prompt.

Widgets that pull from Search can show public information without extra setup. Calendar and Gmail need the extra permissions.

Remove a widget the same way you remove others: hold it and choose the remove option when it appears.

Battery impact is light because the widgets are glanceable cards rather than full apps. Still, limit the number if you notice any drain on a long day.

## Troubleshooting common issues

Update missing: open Settings on the watch, go to System > System updates, and check manually. The rollout is staged, so some devices wait a few days.

Create option not visible: confirm you have a Pixel Watch 4 or 5, English language, supported country, and internet. Update all watch apps from the Play Store on the phone.

Preview shows wrong data: edit the prompt with more precise wording and regenerate.

Phone Unlock not working: verify both devices have UWB, are close (about 1.5 meters), and that the watch is worn. Non-Pro phones will not work.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/pkPah7KU8O4"
    title="I Tested New Pixel Drop Features: Create My Widget Is Insane!"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Create My Widget on Pixel Watch 4 and 5 turns a short description into a useful card you can glance at during the day. Pair it with the new Phone Unlock feature and the update removes two small daily frictions.

Check eligibility first, then try a simple prompt such as a countdown or a filtered calendar view. Adjust the wording until the preview matches what you need.

For developers building their own glanceable experiences that run on watches and other devices, the adaptive Glance and Remote Compose approach remains the path for production apps.

## Sources

- ZDNET: Pixel Watch update unlock custom widgets Wear OS 7.1, 2 December 2026
- Android Authority and 9to5Google coverage of the December Wear OS 7.1 rollout
- PhoneArena: Wear OS 7.1 arrives on Pixel Watch 5, 4 and 3, 1 December 2026
- Google Pixel Watch Help documentation on widgets and security settings
