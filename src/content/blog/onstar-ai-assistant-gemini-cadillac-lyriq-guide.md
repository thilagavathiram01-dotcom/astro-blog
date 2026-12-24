---
title: "How OnStar AI Assistant Uses Gemini in Cadillac LYRIQ"
description: "Guide to GM's Gemini-powered OnStar AI Assistant in the 2027 Cadillac LYRIQ: hybrid offline support, vehicle controls, setup, and tips."
pubDate: 2026-12-24T09:00:00
heroImage: "https://images.unsplash.com/photo-1503376780353-7e6692767b70?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to"]
noindex: false
---

General Motors and Google Cloud launched the OnStar AI Assistant for the 2027 Cadillac LYRIQ. It uses Gemini frontier models to handle natural conversation and world knowledge while GM's systems control the vehicle itself. The assistant arrives through an over-the-air update and is included with standard OnStar Basics at no extra cost.

This setup solves a practical problem for drivers. Most AI assistants fail when the signal drops. The OnStar version keeps cabin commands running on the vehicle and sends open-ended questions to the cloud only when connected. Google Cloud Chief Product Officer Karthik Narain noted that an in-car assistant must work in connectivity dead zones while the driver's eyes stay on the road.

![Modern car dashboard with digital interface](https://images.unsplash.com/photo-1511919884226-fd3cad34687c?auto=format&fit=crop&w=800&q=80)

## How the Hybrid Architecture Works

The assistant runs on a shared hybrid runtime between the car and the cloud. Local processing handles routine cabin actions such as adjusting temperature, fan speed, heated seats, or the steering wheel. Open-ended requests that need broad knowledge or complex reasoning go to Gemini models in Google Cloud. If the connection drops, the system falls back to local handling for supported commands.

GM's engineering team trained the assistant on proprietary vehicle data. That lets it answer questions specific to the LYRIQ, such as how one-pedal driving works, whether high beams are set to automatic, current tire pressure, remaining range, or charging status. It can open the charge port, display the camera view, or lock rear windows on voice command. When a human is the better option, it connects the driver to a live OnStar Advisor.

Prebuilt agents in Google Cloud's Automotive agent within Gemini for customer experience let GM add capabilities faster. The first rollout covers the 2027 Cadillac LYRIQ. The 2027 Chevrolet Silverado and GMC Sierra light-duty trucks follow in 2027, along with a new OnStar mobile app.

## Setting Up OnStar AI Assistant

Once the over-the-air update reaches your eligible LYRIQ, a setup prompt appears on the center display. You can start the assistant in three ways: say “Hey OnStar,” press and release the Push-to-Talk button on the steering wheel, or tap the on-screen icon.

Setup is opt-in. You control permissions for the microphone, location, contacts, phone, and messages. For navigation features, sign in to Google Maps. You can change these choices later in the vehicle settings. The system does not require an extra subscription beyond the standard OnStar Basics package that comes with new GM vehicles.

![Luxury car interior with touchscreen controls](https://images.unsplash.com/photo-1549317661-bd32c8ce0db2?auto=format&fit=crop&w=800&q=80)

## Practical Tips for Daily Use

Speak naturally. The assistant handles casual requests better than rigid commands. Saying “my hands are cold” can turn on the heated steering wheel. Ask about current energy use or nearby chargers for the electric LYRIQ. Request explanations of features without looking them up in the manual.

Keep permissions minimal if you prefer. Disable location or contacts if you only want climate and status controls. The hybrid design means basic functions continue in areas with weak or no cellular coverage.

Compare this with other Gemini experiences. Drivers who already use [agentic Gemini Live on Android and iOS](/blog/agentic-gemini-live-android-ios-guide/) will notice the same conversational style, but the in-car version adds direct vehicle integration and offline fallback. GM previously rolled Gemini to about four million vehicles with Google built-in earlier in 2026; this OnStar version goes further by acting on proprietary vehicle systems.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/DTt8cPXk8mM"
    title="The Future of Gemini inside Your Car (Deep Dive!)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## What Comes Next

GM plans to expand the assistant across its 2027 fleet. Additional prebuilt agents will bring new skills over time. Because the system sits on Google Cloud's automotive tooling, updates can reach vehicles without full hardware changes.

For developers building similar experiences, the hybrid pattern is worth studying. Route deterministic or latency-sensitive actions on-device. Send ambiguous or knowledge-heavy tasks to the cloud. Fall back gracefully when connectivity fails. GM's implementation shows one production path for that pattern inside a moving vehicle.

The OnStar AI Assistant is available now for eligible 2027 Cadillac LYRIQ owners through the over-the-air update. Check your vehicle's center display for the setup prompt if you have a qualifying model.

## Sources

- [GM is building its new in-car OnStar assistant with Google Cloud and Gemini](https://blog.google/innovation-and-ai/infrastructure-and-cloud/google-cloud/gm-onstar-gemini-cadillac-lyriq/) — Google Blog, December 22, 2026
- [Explore OnStar AI Assistant in the 2027 LYRIQ](https://news.gm.com/home.detail.html/Pages/news/us/en/2026/dec/1222-onstar-ai.html) — General Motors, December 2026
- [Say “Hey OnStar” for a more intelligent drive](https://news.gm.com/home.detail.html/Pages/news/us/en/2026/oct/1021-onstar-ai.html) — General Motors, October 2026
