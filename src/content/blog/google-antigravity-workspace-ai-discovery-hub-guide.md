---
title: "Set Up Google Antigravity in Workspace: AI Discovery Hub Guide"
description: "Practical steps for Workspace teams to enable Google Antigravity with existing accounts and use the new AI discovery hub for apps, features, and models."
pubDate: 2026-12-19T11:00:00
heroImage: "https://images.unsplash.com/photo-1764452008254-eed469a4fad3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "gemini", "google", "developer", "productivity"]
noindex: false
---

Google made Antigravity available to Workspace teams on December 16, 2026. Developers can now sign in with their existing work accounts. No separate Google Cloud project or IAM setup is required once an administrator enables a plan or credits.

The same update introduces the AI discovery hub. It shows approved AI apps, built-in Workspace features, and enabled models in one place. Eligible organizations on direct online-billed Business or Enterprise plans can use it immediately.

This guide covers eligibility, billing options, developer setup, admin controls, and how to use the hub.

## Who can use Antigravity with Workspace accounts

The feature is available to direct Google Workspace customers on Business Starter, Standard, and Plus, plus Enterprise Starter, Standard, and Plus. Accounts must use automatic online billing.

Invoiced, reseller-managed, and legacy Workspace accounts are not supported for Team plans or pay-as-you-go credits at this time. Organizations without paid quota still receive limited starter access unless an administrator turns Antigravity off.

Team plans support up to 200 seats. Larger teams can contact sales for pooled or enterprise options.

## Choose a Team plan or pay-as-you-go credits

Administrators purchase Antigravity through Gemini for business. Two Team options exist:

- Team Standard provides entitlements comparable to Google AI Pro for everyday use.
- Team Premium offers 5x the quota of Standard, comparable to Google AI Ultra, and suits heavier parallel agent workflows.

Both include Gemini access under one seat. Organizations can mix Standard and Premium seats once that capability rolls out fully. Pay-as-you-go prepaid credits cover overages and third-party model usage with no extra seat fee. Third-party models stay off by default and require an administrator to enable prepaid credits first. They are unavailable on Business Starter or Enterprise Starter.

Optional monthly auto-reload caps keep spending predictable. Data on Team plans or prepaid credits is not used to train AI models.

![Laptop and phone showing coding tools on a desk](https://images.unsplash.com/photo-1778146476147-5f8d4bd03c79?auto=format&fit=crop&w=800&q=80)

## Get started as a developer

Update to the Antigravity desktop app version 2.41.1 or later, or the CLI version 1.5.31 or later. Download links are at antigravity.google/download. Supported IDE extensions also work.

Sign in with your Workspace account. Accept the updated terms in the app. You can then work with coding agents across repositories, the terminal, the editor, the Agent Manager view, and parallel workflows.

If your organization has not enabled a Team plan or prepaid credits yet, use the in-app prompt. It emails your administrator a direct activation link. Once enabled, additional quota becomes available without further Cloud configuration.

For agent workflow patterns that pair well with these tools, see the guide on [5 developer tips for working with Gemini 4](/blog/5-developer-tips-for-working-with-gemini-4/).

## Configure controls as an administrator

Use the Google Admin console to turn Antigravity access on or off for the domain and assign Team plan seats. Core identity, directory, and security settings remain there.

Switch to Gemini’s admin console at gemini.admin.google.com for Antigravity-specific options:

- Select allowed models, including Gemini 4 Neon.
- Set sandboxing and permission presets.
- Control built-in browser and MCP server access organization-wide.
- Enable pay-as-you-go prepaid credits and set optional monthly auto-reload limits.
- Share desktop and CLI download links with developers.
- Review usage.

These settings apply across the organization. Seat licensing itself stays in the standard Google Admin console.

## Use the AI discovery hub

The AI discovery hub is in beta at workspace.google.com/discover/ai. Sign in with your work account to see what your organization has enabled.

From the hub you can:

- Launch approved AI apps such as Google Antigravity, the Gemini app, Gemini for business, and Gemini Notebook.
- Find built-in Workspace AI features, including Help me write in Docs, live speech translation in Meet, and Audio Overviews in Drive, with direct links to try them.
- View the featured Google AI model and expand the list to see other Google and third-party models your organization has turned on.

An admin view is also available for privileged administrators. The hub is not available to Workspace for Education accounts or personal Google Accounts.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/XmKRfQxsalw"
    title="Google Antigravity & AI Discovery Hub in Workspace: Zero Cloud Setup"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for smooth rollout

Start with a small group of developers on Team Standard seats. Confirm they can sign in and run a basic agent task before expanding. Set a modest auto-reload cap on prepaid credits while you measure actual usage.

Review the AI discovery hub with end users so they know where to find both Antigravity and existing Workspace AI features. Keep third-party models disabled until you have a clear policy for their use.

Monitor the Gemini admin console for early usage patterns. Adjust seat types or credit limits before the next billing cycle. Document the in-app upgrade request flow so developers know how to request access without opening tickets.

![Illuminated mechanical keyboard in a developer workspace](https://images.unsplash.com/photo-1754548930550-be9fa88874f4?auto=format&fit=crop&w=800&q=80)

## Conclusion

Workspace teams can now add Antigravity without creating a separate Google Cloud project. Update the desktop app or CLI, sign in with a work account, and start using coding agents once an administrator enables a Team plan or prepaid credits.

The AI discovery hub gives everyone in the organization one place to launch approved apps, discover built-in features, and check available models. Eligible direct online-billed Business and Enterprise customers can enable both capabilities today.

**Sources**

- Google Workspace Blog: Google Antigravity and new AI discovery hub come to Google Workspace (December 16, 2026)
- Google Workspace Updates: Simplify and manage Google Antigravity usage for Google Workspace accounts (December 15, 2026)
- Google Workspace Help: Explore Google AI tools in AI discovery hub and Set up Google Antigravity
- antigravity.google/download and gemini.admin.google.com
