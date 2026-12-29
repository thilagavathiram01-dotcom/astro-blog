---
title: "How to Use OnStar AI Assistant with Gemini in the 2027 Cadillac LYRIQ"
description: "Step-by-step guide to activating and using the Gemini-powered OnStar AI Assistant in your 2027 Cadillac LYRIQ for voice controls and offline use."
pubDate: 2026-12-29T09:00:00
heroImage: "https://images.unsplash.com/photo-1731337528114-8fb9676bc52e?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to"]
noindex: false
---

General Motors and Google Cloud launched the OnStar AI Assistant powered by Gemini models on December 22, 2026. The 2027 Cadillac LYRIQ receives it first through phased over-the-air updates. No extra subscription is required because it is included with OnStar Basics, which comes standard on new GM vehicles.

This guide shows how to activate the assistant, issue voice commands for vehicle controls, and understand its hybrid on-device and cloud behavior when connectivity drops.

## What the OnStar AI Assistant Does

The assistant is built with Google Cloud’s Automotive agent in Gemini for customer experience (GCX). It uses Gemini frontier models for natural conversation and broad knowledge. GM engineers trained it on proprietary vehicle information and connected it to the LYRIQ’s systems.

Drivers can adjust climate, open the charge port, check tire pressure, request range data from the live battery, explain features such as One-Pedal Driving, and hand off to a live OnStar Advisor. The system routes local cabin commands on-device for speed and offline use while sending open-ended questions to the cloud.

GM states that an on-device model classifies common requests in under 300 milliseconds. When the vehicle loses connectivity, the assistant falls back to local processing so conversations can continue.

![Modern car dashboard and steering wheel at night](https://images.unsplash.com/photo-1732538839093-0361a09da800?auto=format&fit=crop&w=800&q=80)

## How to Set Up OnStar AI Assistant

Eligible 2027 Cadillac LYRIQ vehicles receive the update in phases. Once the software arrives:

1. A setup prompt and the OnStar AI Assistant app appear on the vehicle screen.
2. Review and set permissions for the microphone, location, contacts, phone, and messages. You can change these later.
3. Sign in to Google Maps if you want navigation and location features.
4. Choose OnStar AI Assistant as the default voice assistant in Settings if you prefer it over Gemini or another option. You can switch at any time.

After setup, three activation methods work:

- Say “Hey OnStar”.
- Press and release the Push-to-Talk button on the steering wheel.
- Tap the OnStar AI Assistant icon on the screen.

No fixed command list is required. Speak naturally.

## Practical Voice Commands and Examples

GM published these supported examples:

**Comfort and cabin controls**
- “Hey OnStar, my hands are cold.” (activates heated steering wheel)
- “Clear up the windshield for me.”
- “I’m getting a little too toasty in here.”
- Adjust temperature, fan speed, airflow, defrost, heated or ventilated seats.

**Vehicle status and EV functions**
- “How much range do I have left?”
- “Find me a charger nearby.”
- “How much energy am I using on my drive?”
- “Give me a quick check on my tire pressure.”
- “Open the charge port.”
- “Show me the camera view.”

**Feature explanations and other controls**
- “What does One-Pedal Driving actually do?”
- “Is lane change warning active?”
- “Lock the rear windows so the kids can’t open them.”
- “Turn on the dome lights.”
- “Open the garage door.”
- “Text Dad that we’re on our way.”

When a request needs a human, say “Let me talk to an OnStar Advisor.” The assistant does not replace 911 or the red emergency button.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/keoZhbKsIPk"
    title="GM Forward 2026: GM Introduces OnStar AI Assistant"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Hybrid Architecture and Offline Behavior

Google Cloud describes a shared hybrid runtime. Local cabin commands stay on-device. Open-ended reasoning streams to Gemini models in the cloud. The moment connectivity drops, the system falls back to local processing.

This design addresses a common problem with pure cloud assistants: they stop working in dead zones. Cabin controls such as temperature or lights remain available offline. Broader questions that require world knowledge or complex reasoning need a connection.

The assistant is trained on GM vehicle data, so answers about tire pressure, high-beam settings, or One-Pedal Driving draw from the specific car rather than general knowledge alone.

![Car interior showing illuminated dashboard gauges](https://images.unsplash.com/photo-1729079369884-28c72ed6af41?auto=format&fit=crop&w=800&q=80)

## Tips for Best Results

- Grant only the permissions you need. Microphone and location are required for most voice and navigation features; contacts and messages are optional.
- Use clear, natural language. The system handles vague requests such as “my hands are cold.”
- Check Settings if you want to switch between OnStar AI Assistant and Gemini as the default.
- Keep the vehicle software updated so you receive the latest agents and capabilities.
- For range and charging questions, the assistant uses live battery data from the LYRIQ.

GM plans to expand the assistant to the 2027 Chevrolet Silverado and GMC Sierra light-duty trucks in 2027, along with a new OnStar mobile app.

## Conclusion

The OnStar AI Assistant brings Gemini-powered conversation into the 2027 Cadillac LYRIQ with deep vehicle integration and offline fallback for cabin controls. Activation is straightforward once the over-the-air update arrives, and no extra subscription is required. Drivers can control climate, check range, explain features, and reach a live advisor by voice while keeping hands on the wheel.

For more on working with Gemini models, see our guide on [5 developer tips for working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/).

## Sources

- GM Newsroom: Explore OnStar AI Assistant in the 2027 LYRIQ (December 22, 2026)
- Google Cloud Blog: GM is building its new in-car OnStar assistant with Google Cloud and Gemini (December 22, 2026)
