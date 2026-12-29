---
title: "How to Use OnStar AI Assistant with Gemini in Cadillac LYRIQ"
description: "Step-by-step guide to setting up and using the Gemini-powered OnStar AI Assistant in the 2027 Cadillac LYRIQ for natural voice controls and offline help."
pubDate: 2026-12-29T19:00:00
heroImage: "https://images.unsplash.com/photo-1761846788715-f2a62a2069f2?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "gemini", "tutorials", "how-to"]
noindex: false
---

General Motors rolled out the OnStar AI Assistant to the 2027 Cadillac LYRIQ starting December 22, 2026. Built with Google Cloud’s Automotive agent in Gemini for customer experience, it uses Gemini frontier models for natural conversation while GM controls vehicle actions. The feature arrives via over-the-air update and is included with standard OnStar Basics at no extra cost.

This guide shows how to set it up, what it can do, and how to get the most from it while keeping your data under control.

## What the OnStar AI Assistant Does

The assistant handles cabin controls, vehicle status, navigation support, and general questions. You speak naturally. It routes simple commands on the vehicle and sends open-ended requests to Gemini in the cloud. When connectivity drops, it falls back to local processing so the conversation continues.

Supported actions include adjusting temperature and fan speed, turning on heated or ventilated seats and the heated steering wheel, operating defrost, opening the charge port door, showing the primary camera view, controlling dome lights, and opening a garage door if paired. For electric vehicle details it reports remaining range, charging status, energy use, and tire pressure. It can also explain features such as one-pedal driving using the owner’s manual and approved GM content.

It does not replace the red emergency button or 911. It can hand off to a live OnStar Advisor when a human is needed.

![Modern SUV dashboard with large digital display](https://images.unsplash.com/photo-1761846788715-f2a62a2069f2?auto=format&fit=crop&w=800&q=80)

## How to Set Up OnStar AI Assistant

Wait for the over-the-air update. Eligible 2027 Cadillac LYRIQ vehicles receive it in phases. When it arrives, an OnStar AI Assistant app icon and a setup prompt appear on the vehicle screen.

Tap Get started on the prompt. Review and acknowledge the AI-use disclosure. Choose permissions for microphone, location, contacts, phone, and messages. You can change these later. Sign in to Google Maps if you want voice navigation and place searches.

Three ways activate the assistant once setup finishes: say “Hey OnStar,” press and release the Push-to-Talk button on the steering wheel, or tap the on-screen icon. A microphone indicator shows when it is listening.

You can switch back to your previous default assistant at any time in the vehicle settings.

## Step-by-Step Voice Commands

Start with a clear wake phrase or button press, then state the request in ordinary language.

1. Climate and comfort: “It’s getting warm in here” or “Warm the steering wheel and turn on the seat heaters.” The system adjusts temperature, fan, defrost, seats, or wheel as available on your LYRIQ.

2. Vehicle status: “Do I have enough charge to get there?” or “What’s my tire pressure?” It reads live battery, range, charging, and sensor data.

3. Controls: “Open the charge port” or “Show the camera view.” These map to supported hardware functions.

4. Navigation and errands: “Find a dry cleaner on the way home that’s still open” or “Navigate to the nearest charger.” Google Maps sign-in is required for full location features.

5. Feature explanations: “How does one-pedal driving work?” or “What does that warning light mean?” Answers stay grounded in GM-approved material for your model.

Test a few commands after setup. Confirm results on the screen before relying on them while driving.

![Luxury car center console and controls](https://images.unsplash.com/photo-1741088720260-de1e66d5173d?auto=format&fit=crop&w=800&q=80)

## Hybrid Architecture and Offline Behavior

GM and Google designed the assistant with a hybrid runtime. Local models handle recognized cabin commands on the vehicle. Open-ended questions and world knowledge go to Gemini frontier models in the cloud. The moment connectivity drops, the system falls back to on-device processing so the conversation does not stop.

This matters in areas with weak cellular service. Drivers keep hands on the wheel and eyes on the road even when the car loses signal. Prebuilt agents inside Google Cloud’s Automotive agent also let GM add capabilities over time without rebuilding the whole system.

## Tips for Better Results

Speak at a normal volume after the wake phrase. Avoid long pauses. Group related requests when possible, such as climate plus a status check.

Review permissions periodically. Limit microphone or location access if you prefer fewer data shares. Google Maps sign-in improves navigation but is optional for pure vehicle controls.

Ask for a human advisor when the question involves safety, complex troubleshooting, or personal preference that the model cannot fully resolve. The assistant can transfer the session.

Check for software updates in the vehicle menu. Additional GM models, including 2027 Chevrolet Silverado and GMC Sierra light-duty trucks, are scheduled to receive the assistant in 2027 along with a new OnStar mobile app.

If you also use Gemini on your phone, the in-car experience stays separate. Vehicle actions stay under GM’s control layer. For phone-based Gemini agent features, see our guide to the [new proactive Gemini agent](/blog/how-to-use-new-gemini-agent-proactive-tasks/).

## Privacy and Control

Setup is opt-in. You choose which data categories the assistant can access and can revoke them later. GM states that features turn on only with customer choice. Camera, microphone, and location permissions remain under your control.

The assistant does not drive the vehicle or make safety-critical decisions on its own. Final confirmation of actions stays with the driver. Live OnStar Advisors remain available for situations that need a person.

## Conclusion

The OnStar AI Assistant brings Gemini-powered conversation into the 2027 Cadillac LYRIQ cabin while keeping vehicle controls local and transparent. Once the over-the-air update arrives, setup takes a few minutes and the assistant is ready for everyday commands, status checks, and questions about the car itself. It works offline when needed and costs nothing extra beyond standard OnStar Basics.

Start with a few comfort and status requests after the prompt appears. Adjust permissions to match your comfort level. More GM vehicles will gain the same capability through 2027.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/keoZhbKsIPk"
    title="GM Forward 2026: GM Introduces OnStar AI Assistant"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- [GM is building its new in-car OnStar assistant with Google Cloud and Gemini](https://blog.google/innovation-and-ai/infrastructure-and-cloud/google-cloud/gm-onstar-gemini-cadillac-lyriq/) — Google Blog, December 22, 2026
- [Explore OnStar AI Assistant in the 2027 LYRIQ](https://news.gm.com/home.detail.html/Pages/news/us/en/2026/dec/1222-onstar-ai.html) — GM Newsroom, December 22, 2026
- [Say “Hey OnStar” for a more intelligent drive](https://news.gm.com/home.detail.html/Pages/news/us/en/2026/oct/1021-onstar-ai.html) — GM Newsroom, October 21, 2026
