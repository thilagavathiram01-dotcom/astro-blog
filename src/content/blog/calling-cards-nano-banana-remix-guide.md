---
title: "Remix Your Google Phone Calling Card with Nano Banana"
description: "Practical guide to the beta Calling Cards Nano Banana Remix in Google Phone. Learn setup, prompts, and how to personalize your call screen."
pubDate: 2026-12-13T22:00:00
heroImage: "https://images.unsplash.com/photo-1748801584058-29faa47242ee?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "google", "gemini", "android", "pixel"]
noindex: false
---

Google is testing a new way to personalize the full-screen image that appears on calls. The feature, spotted in a recent Phone by Google beta, adds a Remix photo button powered by Nano Banana. It lets you restyle your own Calling Card with text prompts or suggested styles.

This is still in development. Android Authority’s teardown of version 249.0.1032220020-publicbeta-pixel2026 shows a polished UI, but Google has not announced a release date. The steps below reflect the preview flow so you know what to expect once it arrives.

## What Calling Cards Nano Banana Remix Does

Calling Cards already let you set a full-screen photo that shows when someone calls you or when you call them. The new Remix option applies only to your personal card. You cannot change cards you created for contacts.

A short heads-up appears the first time the tool is available. Then a Remix photo button shows on your card. You type a description or pick a suggestion. After a brief processing screen the new image appears. You can accept it, revert to the original, or keep editing with Nano Banana.

The flow matches the Remix tool that landed in Google Messages with the November Pixel Drop. Internally the Calling Cards version is codenamed Kappa.

![Person holding a smartphone showing a call interface](https://images.unsplash.com/photo-1721988348117-01a350266d26?auto=format&fit=crop&w=800&q=80)

## Prepare Your Existing Calling Card

You need a personal Calling Card before Remix appears. Open the Phone app, tap the three-line menu, then Settings, then Calling card. Under Your calling card tap Create. Choose a Google account, pick a photo from Camera, Gallery, or Google Photos, crop it, and adjust the name font and color. Decide whether contacts or everyone can see it.

If you do not see the option, join the Phone by Google beta program in the Play Store and update the app. The feature has rolled out gradually since version 188.

For more on creating and editing images with the same model, see our guide on [how to use Nano Banana 3 in the Gemini app](/blog/how-to-use-nano-banana-3-gemini-app/).

## How the Remix Flow Works in Testing

Once the button is live on your card:

1. Open your personal Calling Card in the Phone app.
2. Tap Remix photo.
3. Enter a custom prompt that describes the change you want, or select one of the built-in suggestions.
4. Wait for the working screen to finish.
5. Preview the result. Accept the changes, revert to your current card, or continue refining with Nano Banana.

You can also generate a new background. The code includes a RemixCallingCardBackdrop resource for that purpose.

Suggested prompts found in earlier beta builds include:

- Create a professional headshot
- Make a custom mini figure
- Make into pop-art
- Place in a monstera garden
- Transform into a 90s sitcom star
- Transform into a superhero

These give quick starting points if you do not want to write your own prompt.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/MPqgPZyZjtg"
    title="How to Create a Calling Card on Android | New Google Phone Feature"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Compact Mode Preview

The same beta build also contains a compact Calling Card option. Instead of a full photo it shows the contact’s initials on a colored background. Current code offers four preset colors and no custom shades. The UI looks simpler and less finished than Remix, so it may arrive later or change before launch.

![Woman smiling while talking on a mobile phone](https://images.unsplash.com/photo-1758876201450-cf77ab8b95bc?auto=format&fit=crop&w=800&q=80)

## Tips for Better Results

Start with a clear, well-lit photo of your face. Nano Banana handles object isolation well, so a simple background makes restyling easier.

Test a suggested prompt first so you see the style of output the model produces. Then write a more specific custom prompt that keeps the parts of the original photo you like.

Because the feature only affects your own card, people you call will see the remixed version if you have sharing enabled. Check the “Show your calling card to” setting after you accept a new image.

Results can vary. The beta includes a warning that outcomes may be unexpected. Keep the original photo in your gallery so you can restore it quickly.

## What to Watch Next

Google has not confirmed when or if Remix will ship, or whether it will leave the Pixel beta. The UI already looks close to ready, and it reuses the same Nano Banana path already live in Messages. Watch the Phone by Google beta channel for updates.

If you use Calling Cards today, set up your personal card now. That way the Remix button is ready the moment it appears.

## Sources

- Android Authority first look (version 249 beta): https://www.androidauthority.com/calling-card-nano-banana-remix-3745325/
- Earlier APK teardown with suggested prompts: https://www.androidauthority.com/google-phone-calling-cards-remix-apk-teardown-3742917/
- Digital Trends coverage: https://www.digitaltrends.com/phones/google-is-giving-incoming-calls-a-more-personal-touch-with-ai-generated-calling-cards-and-a-dash-of-nano-banana/
