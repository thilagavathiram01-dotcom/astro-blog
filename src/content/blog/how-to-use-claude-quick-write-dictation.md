---
title: "How to Use Claude Quick Write for Desktop Dictation"
description: "Step-by-step guide to enabling Claude Quick Write beta and dictating cleaned-up text into any app on Mac, Windows, or Linux."
pubDate: 2026-12-18T10:00:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "productivity", "ai"]
noindex: false
---

Claude Quick Write lets you hold a keyboard shortcut, speak naturally, and watch cleaned-up text appear exactly where your cursor sits in almost any desktop app. Anthropic rolled the beta out on 17 December 2026 for Free, Pro, Max, and Ultra plans on macOS, Windows, and Linux (X11).<grok type="render_inline_citation" citation_id="81" />

This changes how you draft emails, messages, or notes. You no longer copy from a separate Claude chat window. The text lands in place, and Claude can tidy mid-sentence corrections or draft replies on request.

![Person working on a laptop with code visible](https://images.unsplash.com/photo-1486312338219-ce68d2c6f44d?auto=format&fit=crop&w=800&q=80)

## What You Need Before Starting

Quick Write runs inside the Claude Desktop app. You need version 19.28495.0 or later. Supported systems are macOS 14 or later, Windows, and Linux with X11. Team and Enterprise plans do not have access yet. On managed computers, an administrator may need to enable it.<grok type="render_inline_citation" citation_id="80" />

Update Claude Desktop from the official site or your app store before you begin. Sign in with a personal account that has Quick Write available.

## Enable Quick Write

Open Claude Desktop. Go to Settings, then Desktop app. Under Quick Write, turn on Dictate anywhere. Read the notice about what is sent and click Got it.

On macOS, grant Accessibility and Microphone access when the system prompts you. These permissions let Claude type into other apps and hear you. Once enabled, the feature listens only while you hold the shortcut key. It does not store audio or take screenshots.<grok type="render_inline_citation" citation_id="81" />

If you do not see the option, check for an app update or wait for the gradual rollout.

## Dictate Text Directly

Click into the text field where you want words to appear. This can be an email draft in Gmail, a Slack message, a Google Doc, or any other place you can type.

Hold the default key and speak the way you normally talk:

- macOS: Hold Right Command.
- Windows and Linux: Hold Right Ctrl.

Release the key when you finish. Claude types the text at your cursor. By default, Clean up dictation is on. If you say “Let’s meet at 3, actually make it 4,” the result becomes “Let’s meet at 4.” Turn the cleanup off in the same settings if you want a closer transcript of your exact words.<grok type="render_inline_citation" citation_id="80" />

A single dictation stops after two minutes. Press Esc to cancel. If Claude is cleaning up your speech, Esc inserts the uncleaned version.

If no text field is active, the result copies to your clipboard.

## Ask Claude to Draft or Edit

Two more shortcuts let Claude write or revise for you.

Hold Right Command + Right Option (macOS) or Right Ctrl + Right Shift (Windows and Linux), then say what you need. Example: “Reply that Thursday works, but can we do 2 pm?” Claude drafts the reply and types it for you to review.

Or hold Right Option (macOS) or Right Alt (Windows and Linux), then type a short request. Select existing text first if you want Claude to shorten a paragraph, make the tone friendlier, or answer a question about the selection. The replacement arrives as plain text, so formatting is lost.<grok type="render_inline_citation" citation_id="80" />

You can change the shortcut keys in settings. You can also add custom words or names under Words to recognize so Claude spells them correctly.

![Developer focused on laptop screen](https://images.unsplash.com/photo-1498050108023-c5249f4df085?auto=format&fit=crop&w=800&q=80)

## Practical Tips for Daily Use

Start with short messages. Dictate a quick email reply or a Slack note and check the result before sending. Claude does not press send for you.

Use cleanup for natural speech. Correct yourself out loud mid-sentence and let Claude produce the polished version. Switch cleanup off when you need precise technical terms or names.

Select text to edit. Highlight a long paragraph and ask Claude to cut it in half or simplify the language. Review the output carefully because links and bold formatting disappear.

Manage privacy. Audio is not stored. Requests and cleaned-up text are saved as text and are not used for training unless flagged for safety review. You can choose apps where Claude should never type.<grok type="render_inline_citation" citation_id="81" />

Quick Write does not work in terminals, password fields, or password managers. In some code editors and Google Docs, you may need to paste longer text yourself.

If you already use voice tools, compare the cleanup quality. Many users find Claude’s handling of corrections more useful than built-in OS dictation.

For related productivity workflows, see our guide on the [new Gemini agent for daily productivity](/blog/how-to-use-gemini-agent-for-daily-productivity/).

## Watch a Related Overview

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/s5QNBNHzFEw"
    title="Anthropic Just Dropped 6 MASSIVE Features (Master them in 20 minutes)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Troubleshooting Common Issues

The option is missing. Update Claude Desktop and restart the app. The beta rolls out gradually, so it may appear after a day or two.

No text appears. Confirm Dictate anywhere is on and that you granted microphone and accessibility permissions. Click into a text field before holding the key.

Text goes to the wrong place. Make sure the cursor is active in the target app. If Claude needs to read unselected text on screen, it asks for permission first.

Cleanup changes meaning. Turn Clean up dictation off and try again. Add important terms to Words to recognize.

On a work computer, contact your administrator if the feature stays disabled under a Claude device policy.

## Conclusion

Claude Quick Write turns the desktop app into a system-wide writing assistant. Enable Dictate anywhere, hold the right shortcut, and speak. The cleaned-up text appears in place, and extra shortcuts let Claude draft or edit for you.

Try it on a blank note or an unsent email first. Adjust the cleanup setting and shortcuts to match how you work. As the beta expands, more users will be able to drop separate dictation tools and keep everything inside their existing apps.

Sources:

- Anthropic changelog: Dictate with quick write
- Claude Help Center: Use quick write in Claude Desktop
- Anthropic article: Talk instead of type with Claude in more apps and languages
