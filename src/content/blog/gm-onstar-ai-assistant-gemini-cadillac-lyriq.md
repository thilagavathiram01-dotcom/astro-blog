---
title: "How to Use GM OnStar AI Assistant on 2027 Cadillac LYRIQ"
description: "Step-by-step guide to the new Gemini-powered OnStar AI Assistant rolling out to the 2027 Cadillac LYRIQ. Control climate, check range, and talk offline."
pubDate: 2026-12-27T14:00:00
tags: ["ai-tools", "gemini", "tutorials", "how-to", "android"]
heroImage: "https://images.unsplash.com/photo-1760688966853-3878cbec6528?auto=format&fit=crop&w=1200&h=630&q=80"
noindex: false
---

Drivers of the 2027 Cadillac LYRIQ can now talk to their vehicle with a new OnStar AI Assistant. Google Cloud and General Motors announced the feature on 22 December 2026. It uses Gemini frontier models and is included with OnStar Basics at no extra cost.

The assistant is rolling out in phases through an over-the-air update. It handles vehicle controls with natural speech, answers questions grounded in the specific car, and keeps working in connectivity dead zones. This guide covers how it works, how to set it up, and what you can do with it today.

If you use Gemini on your phone, the same models now sit behind a vehicle-specific assistant. For the mobile version that works on several tasks at once, see our guide to [agentic Gemini Live](/blog/agentic-gemini-live-android-ios-guide/).

## What the OnStar AI Assistant does

OnStar AI Assistant is trained on proprietary GM vehicle information. It can do things a general-purpose chatbot cannot, such as open the garage door or confirm whether high beams are set to automatic. Gemini models supply broad world knowledge and natural conversation.

Google Cloud’s Automotive agent in Gemini for customer experience (GCX) provides the conversational layer. GM’s vehicle engineering teams integrated it with cabin systems. The result is hybrid processing: local cabin commands run on-device, open-ended questions go to Gemini in the cloud, and the system falls back to local processing when the signal drops.

Karthik Narain, Chief Product Officer at Google Cloud, noted that an in-car assistant must work in connectivity dead zones while the driver’s eyes stay on the road.

![Modern car dashboard and steering wheel interior](https://images.unsplash.com/photo-1744360819297-c28543cfa8f2?auto=format&fit=crop&w=800&q=80)

## How to set it up on the 2027 Cadillac LYRIQ

The update arrives over the air. Once it is on your vehicle, a setup prompt and the OnStar AI Assistant app appear on the center screen. Setup is opt-in.

1. Accept the prompt when it appears or open the OnStar AI Assistant app.
2. Choose the permissions you want to grant: microphone, location, contacts, phone, and messages. You can change these later.
3. Sign in to Google Maps if you want navigation and location features.
4. Activate the assistant in one of three ways: say “Hey OnStar,” press and release the Push-to-Talk button on the steering wheel, or tap the on-screen icon.

There is no list of commands to memorize. Speak normally. You can switch back to your previous default assistant at any time.

## Practical voice commands

GM published several examples that work today:

**Comfort and controls**
- “Hey OnStar, my hands are cold.” (turns on the heated steering wheel)
- “Clear up the windshield for me.”
- “Okay, I’m getting a little too toasty in here.”
- “I’m ready to plug in. Open the charge port.”
- “Show me the camera view.”

**Vehicle status and explanations**
- “What does One-Pedal Driving actually do?”
- “Is lane change warning active?”
- “Give me a quick check on my tire pressure.”
- “How much range do I have left?”
- “Find me a charger nearby.”

**Everyday tasks**
- “Lock the rear windows so the kids can’t open them.”
- “Turn on the dome lights.”
- “Hey OnStar, text Dad that we’re on our way, but we’re stopping for groceries first.”
- “Open the garage door.”

When a question needs a human, you can ask for a live OnStar Advisor. The assistant and the advisor sit in the same service.

## Hybrid architecture and offline behavior

Local cabin commands stay on the vehicle. Open-ended reasoning streams to Gemini frontier models in the cloud. The moment connectivity drops, processing falls back to the car. Conversations can continue through dead zones.

This is different from the earlier Gemini rollout that reached roughly four million GM vehicles in 2026. That version replaced Google Assistant for general conversation but did not control vehicle settings the same way. OnStar AI Assistant is deeper because it is trained on GM vehicle data and integrated with specific systems such as the charge-port door, camera screen, heated seats, and live battery status.

## What comes next

The 2027 Cadillac LYRIQ is first. Next year the assistant arrives on the 2027 Chevrolet Silverado and GMC Sierra light-duty trucks. A new OnStar mobile app will launch at the same time so you can use the same assistant away from the vehicle.

GM says the architecture can grow. New agents, each powered by the model best suited to the task, can be added over time. Future ideas include recognizing road conditions that affect a trip and connecting the driver with the right service.

![Close-up of modern vehicle dashboard controls](https://images.unsplash.com/photo-1751941709682-22ecc301ccdc?auto=format&fit=crop&w=800&q=80)

## Tips for better results

- Speak in a normal tone. The system is designed for natural language, not rigid commands.
- Grant only the permissions you need. Microphone, location, and message access can be adjusted later in settings.
- For navigation, confirm you are signed in to Google Maps.
- If the signal is weak, stick to vehicle controls and status checks. Those stay local.
- Ask for a live Advisor when you prefer a person for clarification or complex help.

Privacy controls are explicit. You opt in, you choose permissions, and you can revoke them. Audio for the wake word is processed locally until you start an interaction.

## Watch the introduction

GM introduced the concept at its Forward event earlier in 2026. This short video from the event explains the direction.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/keoZhbKsIPk"
    title="GM Forward 2026: GM Introduces OnStar AI Assistant"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

The OnStar AI Assistant brings Gemini into the cabin of the 2027 Cadillac LYRIQ with vehicle-specific knowledge and offline fallback. Setup is a short opt-in process after the over-the-air update arrives. Once active, you can control climate, check range, open the charge port, and ask ordinary questions without memorizing commands.

The feature is included with OnStar Basics. More GM vehicles follow in 2027. If your LYRIQ has received the update, open the setup prompt and try “Hey OnStar, my hands are cold” on the next cold morning.

## Sources

- [GM builds in-car OnStar assistant with Gemini](https://blog.google/innovation-and-ai/infrastructure-and-cloud/google-cloud/gm-onstar-gemini-cadillac-lyriq/) — Google Cloud, 22 December 2026
- [Explore OnStar AI Assistant in the 2027 LYRIQ](https://news.gm.com/home.detail.html/Pages/news/us/en/2026/dec/1222-onstar-ai.html) — General Motors, 22 December 2026
- [GM Forward 2026: GM Introduces OnStar AI Assistant](https://www.youtube.com/watch?v=keoZhbKsIPk) — General Motors, YouTube
