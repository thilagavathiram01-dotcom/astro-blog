---
title: "How to Keep Gemini Chat History While Opting Out of AI Training"
description: "Step-by-step guide to keep Gemini chat history and turn off AI training on chat content with the new separate controls."
pubDate: 2026-11-30T14:00:00
heroImage: "https://images.unsplash.com/photo-1772182125359-e472ca9b27c2?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "tutorials", "how-to", "google", "security"]
noindex: false
---

Google split the old single Keep Activity control in the Gemini app into two independent settings in November 2026. You can now keep your chat history for reference while opting out of using future chat content to train generative AI models.

This change rolled out globally starting mid-November. The new controls appear under Gemini History. This guide covers the exact steps on the web and in the mobile apps, what each setting does, and important details from Google’s official documentation.

## What changed

Previously one switch controlled both whether chats were saved in your History and whether their content could train models. The update separates them.

History decides if and for how long chats appear in your Gemini History. A separate checkbox under “Help train generative AI models with” controls whether chat content (text and attachments) is used for generative AI training. For users over 18 on a personal Google Account, that chat-content checkbox is on by default. The audio and Gemini Live videos & screenshares option remains off by default.

You can still change the auto-delete period for History and delete individual chats or ranges manually. Turning History completely off still stores future chats with your account for around two months so Google can provide the service, process feedback, and protect users and the public. Those chats do not appear in your visible History.

![Person holding a smartphone showing privacy and settings options](https://images.unsplash.com/photo-1772182125359-e472ca9b27c2?auto=format&fit=crop&w=800&q=80)

## Steps on the web (gemini.google.com)

1. Open gemini.google.com and sign in with your personal Google Account.
2. At the bottom of the page, click Settings, then Gemini History. You can also go directly to myactivity.google.com/product/gemini.
3. Confirm History is set to On if you want chats saved and visible. If it shows Off, click it, review the information, and turn it On.
4. Find the section “Help train generative AI models with.” Uncheck the box next to “Chat content including text & uploads” (sometimes worded as attachments).
5. Click Turn off to confirm. Leave the Audio and Gemini Live option unchecked unless you specifically want that data used.

If the checkboxes appear greyed out, History is probably off. Turn History on first, then adjust the training options. The training settings can only be turned on when History is on.

## Steps in the Gemini mobile app

On Android, iPhone, or iPad:

1. Open the Gemini app.
2. Tap the menu at the top, then Settings at the bottom.
3. Under Data & privacy, tap History (or Gemini History).
4. Make sure the main History control is On if you want to keep chats.
5. Uncheck “Chat content including text & uploads” (or the equivalent label) and tap Turn off.

The exact menu path can vary slightly by platform and app version, but the destination is the same Gemini History page linked to your Google Account.

## What each setting actually does

When History is On, your chats (prompts, Gemini responses, attachments, tasks, tool calls, and related data) are stored in your Gemini History. By default, items older than 18 months are auto-deleted. You can change this to 3 months, 36 months, or turn auto-delete off entirely.

When the chat-content training box is checked, Google uses the content of your future chats to train generative AI models. This includes what you type or say (transcripts), files and images you share, screens you ask about, and Gemini’s replies. Unchecking it means future chats are not used for that training, unless you submit feedback.

Reviewed chats that human reviewers have already examined can be retained for up to three years separately from your account, even if you later delete them or turn the setting off. The change applies going forward.

If you turn History Off, most Connected Apps become unavailable. Only a limited set such as Device assistance, Gemini Notebook, Messages, Phone, and WhatsApp remain usable. Future chats are still kept for about two months for operational and safety reasons but do not show in History.

![Smartphone screen displaying data privacy settings](https://images.unsplash.com/photo-1762330465065-af76f23809db?auto=format&fit=crop&w=800&q=80)

## Additional tips

Check the settings after the rollout reaches your account. Google announced the change on 16 November 2026 and began the global rollout in the following weeks. If you still see the old Keep Activity switch, the new controls have not arrived yet for that account.

Temporary chats continue to work as before and are not used for training. For work or school accounts, Gemini History settings are controlled by your Google Workspace administrator.

Pair these privacy choices with other Gemini features you already use. Developers building with the API can review model options such as Gemini 4 Neon in our [Gemini 4 Neon API guide](/blog/gemini-4-neon-api-guide/).

Delete specific chats you no longer want by selecting them in the History view and choosing the delete option. You can also delete by time range (last hour, last day, custom range, or all time).

## Conclusion

The separate History and chat-content training controls give Gemini users clearer choices. Keep History on so you can return to past conversations, and uncheck the chat-content training box so future chats stay out of generative AI model training. Visit the Gemini History page, confirm both settings match your preference, and review auto-delete options if needed.

Official sources:
- [Google blog announcement: Gemini app updates – New chat history and training controls](https://blog.google/innovation-and-ai/products/gemini-app/updated-controls/)
- [Manage & delete your history in Gemini Apps](https://support.google.com/gemini/answer/13278892)
- [Gemini Apps Privacy Hub](https://support.google.com/gemini/answer/13594961)

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/MGAyw6imdAA"
    title="Google Gemini Now Lets You Keep Chat History Without AI Training!"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>
