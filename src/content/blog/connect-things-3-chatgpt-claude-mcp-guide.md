---
title: "Connect Things 3 to ChatGPT and Claude with MCP"
description: "Step-by-step guide to connect Things 3 to ChatGPT and Claude using the new official MCP servers for Mac and mobile task management."
pubDate: 2026-12-25T14:00:00
heroImage: "https://images.unsplash.com/photo-1753715613651-749ef230482c?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "productivity", "chatgpt"]
noindex: false
---

Things 3 now talks to ChatGPT and Claude. Cultured Code added official Model Context Protocol (MCP) support in Things 3.26 on December 22, 2026. The feature is in public beta and stays off until you turn it on. You can create to-dos, build projects, and reorganize lists from inside an AI chat instead of switching apps.

This guide shows the two official ways to connect: a local server that runs on your Mac and a cloud server that works from iPhone, iPad, and the web. Both come from Cultured Code. Avoid third-party MCP servers that touch the Things database directly. Those have caused data corruption in the past.

## What the two MCP servers can do

The local Mac server gives the AI full access. It can create to-dos with notes, checklists, tags, and dates. It can build projects with headings. It can update items, mark them complete, read every list, process your Inbox, change settings, and even open or arrange Things windows on your Mac. ChatGPT Desktop, Claude Desktop, Claude Code, Codex, and other local MCP clients work with it.

The cloud server is more limited by design. It lets ChatGPT, Claude, and Grok create new to-dos and projects from any device. It can also edit items created in the same conversation. Background agents such as ChatGPT’s Dot can add tasks too. It cannot read your existing lists. That privacy split is intentional.

![Person checking items on a handwritten to-do list at a desk](https://images.unsplash.com/photo-1753715613651-749ef230482c?auto=format&fit=crop&w=800&q=80)

## Set up the local MCP server on your Mac

Update Things for Mac to version 3.26 or later first. Then pick your AI app.

For ChatGPT Desktop:
1. Open ChatGPT and go to Settings.
2. Choose Integrations, then Plugins.
3. Click Add and select Add MCP server.
4. Name it Things. Set the command to `/Applications/Things3.app/Contents/MacOS/thingscli` and the argument to `mcp`.
5. Save. The same setup also enables the server for Codex CLI.

For Claude Desktop (Chat mode):
Download the official Things desktop extension (things.mcpb) from the Cultured Code support page. Double-click the file and install it. Organization accounts may need an admin to allow the extension first.

For Claude Code, run this in Terminal:
```
claude mcp add --scope user things -- /Applications/Things3.app/Contents/MacOS/thingscli mcp
```

Start a new chat and ask “What is in my Things Inbox?” to test. Approve tool calls when prompted.

## Set up the cloud MCP server for mobile and web

Update Things to 3.26 or later on every device before you connect. Once the cloud server is active, older versions can no longer sync.

For ChatGPT:
1. Sign in at chatgpt.com.
2. Go to Plugins, Add, then Add custom MCP server.
3. Name it Things Cloud. Enter `https://api.culturedcode.com/mcp-beta` as the connection.
4. Check the confirmation box, create the plugin, and sign in to your Things Cloud account.

For Claude:
1. Sign in at claude.ai.
2. Go to Plugins, Add, then Add custom connector.
3. Enter the same server URL, name it Things Cloud, and connect your Things account.

Grok follows a similar custom connector path. After setup, the connection works across your devices inside the AI app. You can review or revoke connections in your Things Cloud account settings.

![Hand writing notes in a notebook at a modern desk](https://images.unsplash.com/photo-1765867967050-30db3e7a3be8?auto=format&fit=crop&w=800&q=80)

## Practical ways to use the connection

Ask the AI to clear your Inbox by grouping related items into projects. Tell it to build a packing list for a trip and then add ski gear in the same chat. On Mac you can ask it to reschedule overdue tasks or mark completed items. On mobile you can capture a quick idea while talking and have it land as a proper to-do.

The local server can open Things windows and adjust settings. The cloud server keeps existing data private and only works with what you create during the conversation. Choose the local option when you want full control on your Mac. Use the cloud option when you mainly need to add tasks from your phone.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/13e-hnrTnu4"
    title="Things 3 Now Connects to ChatGPT and Claude (2 Servers, 1 Big Privacy Catch)"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips and privacy notes

Both connections are opt-in. Cultured Code warns that the local server gives the AI app and its provider access to any Things data retrieved during a chat. That data becomes part of the chat history stored on the provider’s servers. Review the AI provider’s privacy policy before you enable it.

Test with low-stakes lists first. Start a fresh chat after setup so the tools load. If you previously used unofficial MCP servers that modify the database, restore from a backup if you see crashes. Cultured Code recommends only the official servers.

You can also link this workflow with other AI agents. For example, Gemini Live already handles multi-step tasks on Android and iOS. Combining voice capture in Gemini with Things for structured lists gives a practical two-app setup. See our [Gemini Live agent guide](/blog/agentic-gemini-live-android-ios-guide/) for the Android and iOS steps.

## Conclusion

Things 3.26’s MCP support turns ChatGPT and Claude into task managers that write straight into your lists. The local Mac server offers full read and write power. The cloud server protects existing data while letting you add items from anywhere. Update to 3.26, follow the official steps, and start with a simple test request. The feature is still in beta, so check the Cultured Code support page for any changes.

**Sources**
- Cultured Code, “Using AI Apps with Things (Beta)”, https://culturedcode.com/things/help/mcp/
- Cultured Code blog, “Hi There MCP”, December 2026
- TechCrunch and 9to5Mac coverage of the Things 3.26 release, December 22, 2026
