---
title: "Fix Multilingual Text Overlaps in Compose 1.13"
description: "Use LineHeightStyle.Mode.PerLine in Jetpack Compose 1.13 to stop clipping and overlaps in mixed-size and multilingual text."
pubDate: 2026-11-30T12:00:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["android", "tutorials", "how-to", "developer"]
noindex: false
---

Your payment receipt looks perfect in English. Switch the language to Thai or Burmese, or increase the font size on one line, and the text collides. Lines overlap or clip because Compose measured line height from the first line only.

Jetpack Compose 1.13 fixes this with `LineHeightStyle.Mode.PerLine`. The mode calculates height independently for every line so tall glyphs expand without affecting the rest of the paragraph.

This guide shows when the problem appears, how the new mode works, and how to apply it in a Material 3 receipt screen. You will also see a before-and-after comparison and testing tips for localized apps.

If you have not updated yet, start with the [guide to updating Jetpack Compose 1.13](/blog/how-to-update-jetpack-compose-1-13-new-features/).

![Developer working on a laptop with code on the screen](https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=800&q=80)

## Why Line Height Breaks Multilingual Text

Line height sets the vertical space for each line. The default `LineHeightStyle.Mode.Fixed` (and `Minimum` and `Tight`) measures font metrics on the first line only. It applies that single height to every line in the paragraph.

When a later line contains a larger font size or a tall script such as Burmese, Khmer, or Thai, the glyph height exceeds the calculated line height. The line clips or overlaps the lines above and below it.

This surfaces in real apps:

- Payment receipts that mix small status text with a large amount.
- Localized strings where one language has taller glyphs.
- Dynamic font scaling for accessibility.
- Annotated strings that apply different sizes inside one paragraph.

The official Android Developers Blog notes that uniform line spacing causes these collisions. Compose 1.13 adds `Mode.PerLine` specifically to solve it.

## How Mode.PerLine Works

`LineHeightStyle.Mode.PerLine` measures every line independently. If a line’s natural font height exceeds the requested line height, that line expands to its natural height. Shorter lines keep the compact height you requested.

The API reference shows the difference clearly:

- Fixed / Minimum: Line 1 sets the height; a tall Line 2 clips or overlaps.
- PerLine: Each line gets the space it needs. Tall scripts expand; other lines stay compact.

You configure it inside `TextStyle` through the `lineHeightStyle` parameter:

```kotlin
Text(
    text = text,
    style = TextStyle(
        fontSize = 16.sp,
        lineHeight = 24.sp,
        lineHeightStyle = LineHeightStyle(
            alignment = LineHeightStyle.Alignment.Proportional,
            trim = LineHeightStyle.Trim.None,
            mode = LineHeightStyle.Mode.PerLine,
        ),
    ),
)
```

`alignment` controls where the glyphs sit inside the line height. `trim` removes extra space at the first and last lines (requires `includeFontPadding = false`). `mode` is the new switch.

## Step-by-Step: Apply PerLine to a Receipt

1. Confirm you are on Compose BOM `2026.11.01` or later. This requires Kotlin 2.2+ and `compileSdk 37.1`.

2. Build an annotated string that mixes sizes, exactly as a receipt does:

```kotlin
val receiptText = buildAnnotatedString {
    append("Payment Successful\n")
    withStyle(SpanStyle(fontSize = 32.sp, fontWeight = FontWeight.Bold)) {
        append("₹25,000\n")
    }
    append("Transaction Completed\n")
    append("பணம் வெற்றிகரமாக அனுப்பப்பட்டது") // Tamil example
}
```

3. Apply the style to a Material 3 `Text` composable:

```kotlin
Text(
    text = receiptText,
    style = MaterialTheme.typography.bodyLarge.copy(
        lineHeight = 24.sp,
        lineHeightStyle = LineHeightStyle(
            alignment = LineHeightStyle.Alignment.Proportional,
            trim = LineHeightStyle.Trim.None,
            mode = LineHeightStyle.Mode.PerLine,
        ),
    ),
)
```

4. Compare against the old default. Remove the `mode` line (or set it to `Mode.Fixed`) and run the same preview. The large amount or tall-script line will clip or collide. With `PerLine` the layout stays readable.

5. Test with system font scale at 1.3× and 1.5×. PerLine still expands only the lines that need it.

![Smartphone screen showing programming code](https://images.unsplash.com/photo-1650234083227-74c0700b295a?auto=format&fit=crop&w=800&q=80)

## Before and After in Practice

With `Mode.Fixed` a receipt that contains “Payment Successful”, a 32 sp amount, and a Tamil confirmation line often shows the amount overlapping the status text above it or clipping the bottom of the Tamil glyphs.

With `Mode.PerLine` the amount line grows to fit its larger size. The Tamil line expands to its natural height. The surrounding lines stay at the requested 24 sp. The overall paragraph remains compact where the text is small.

This matches the comparison diagram in the Compose 1.13 release notes: Fixed clips the tall line; PerLine expands it.

## Tips for Production Use

- Set `mode = LineHeightStyle.Mode.PerLine` on any `TextStyle` that can contain mixed sizes or localized content. You can place it in your theme’s typography tokens so every body style inherits it.
- Keep `trim = LineHeightStyle.Trim.None` unless you specifically want to remove top or bottom padding on single-line text.
- Pair it with `PlatformTextStyle(includeFontPadding = false)` when you rely on trim.
- For pure single-size English text the older modes still work, but switching to PerLine is safe and future-proof.
- Preview in Android Studio with different locales and font scales. Use the layout inspector to confirm line heights.

Watch the Android Dev Summit 2026 session on reliable text editing for the broader text stack changes that shipped alongside this API:

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/1DvjkRYGs2g"
    title="Building reliable text editing experiences in Compose"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

`LineHeightStyle.Mode.PerLine` is a small API addition that removes a common source of clipped or overlapping text in real Android apps. It is especially useful for receipts, invoices, chat messages, and any screen that mixes font sizes or supports languages with tall glyphs.

Update to Compose 1.13, set the mode on your text styles, and verify with the languages and font scales your users actually use. The result is readable text without manual padding hacks.

## Sources

- [What’s new in the Jetpack Compose November ’26 release](https://developer.android.com/blog/posts/jetpack-compose-november-2026-release) – Android Developers Blog
- [LineHeightStyle.Mode API reference](https://developer.android.com/reference/kotlin/androidx/compose/ui/text/style/LineHeightStyle.Mode) – Android Developers
