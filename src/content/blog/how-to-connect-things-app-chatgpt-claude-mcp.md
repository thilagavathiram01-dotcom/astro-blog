---
title: "Connect Things App to ChatGPT and Claude via MCP"
description: "Step-by-step guide to connect the Things to-do app to ChatGPT and Claude using MCP in the Things 3.26 public beta."
pubDate: 2026-12-25T14:00:00
heroImage: "https://images.unsplash.com/photo-1754039985001-ccafee437736?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "productivity", "ai"]
noindex: false
---

Things 3.26 adds official Model Context Protocol (MCP) support in public beta. You can now ask ChatGPT or Claude to create to-dos, build projects, and organize lists directly in the award-winning task manager.

Cultured Code released the feature on December 22, 2026. Both the local Mac server and the cloud server stay off until you turn them on. The local server gives full read and write access on your Mac. The cloud server works from mobile apps and stays write-only for existing data.

This guide shows how to enable each option, what you can ask the AI to do, and how to keep control of your data.

## What MCP Does for Things

MCP is an open standard that lets AI apps talk to other software. Instead of copying tasks by hand, you describe what you need and the AI creates or updates items in Things.

On the Mac, the local server can:

- Create to-dos with notes, checklists, tags, and dates.
- Build full projects with headings.
- Update, reschedule, or mark items complete.
- Read and process your Inbox or other lists.
- Open and arrange Things windows.

The cloud server supports ChatGPT, Claude, and Grok on iPhone, iPad, and the web. It can create new to-dos and projects and edit items made in the same conversation. It cannot read your existing lists. ChatGPT’s Dot can also add tasks in the background.

Update every device to Things 3.26 before you connect the cloud server. After that, older versions cannot sync.

![Person working at a multi-monitor desk](https://images.unsplash.com/photo-1744555270794-6d378b9e7cd3?auto=format&fit=crop&w=800&q=80)

## Set Up the Local Mac MCP Server

The local server runs inside the Things app on your Mac. It requires Things 3.26 or later.

For Claude Desktop:

1. Download the official Things desktop extension (things.mcpb) from the Cultured Code support page.
2. Double-click the file.
3. Click Install in Claude Desktop.

For Claude Code, run this command in Terminal:

```
claude mcp add --scope user things -- /Applications/Things3.app/Contents/MacOS/thingscli mcp
```

For ChatGPT Desktop:

1. Open Settings, then Plugins under Integrations.
2. Click Add, then Add MCP server.
3. Name it Things.
4. Set the command to `/Applications/Things3.app/Contents/MacOS/thingscli` and the argument to `mcp`.
5. Save.

Once connected, test it with a simple request such as “Create a to-do in Things called ‘Review quarterly numbers’ with a checklist of three items.” The AI should add the task. You can then ask it to move items from your Inbox into a new project or mark completed tasks done.

Enabling the local server gives the AI app and its provider full access to any Things data it retrieves. That data becomes part of the chat history stored on the provider’s servers. Review the privacy policy of ChatGPT or Claude before you turn it on.

## Set Up the Cloud MCP Server

The cloud server works across devices and does not require the Mac to be on. It is limited to creating and editing new items during a conversation.

First update Things to 3.26 on every device you use.

For ChatGPT:

1. Sign in on the ChatGPT website.
2. Go to Plugins, then Add, then Add custom MCP server.
3. Name it Things Cloud.
4. Enter the connection address `https://api.culturedcode.com/mcp-beta`.
5. Confirm you understand and create the plugin.
6. Connect your Things Cloud account.

For Claude, add a custom connector with the same address and sign in.

After setup, the connection is available in the mobile apps and on the web. You can say “Use 3D Builds” no, for Things: “Create a packing list project in Things for a weekend trip. Include ski gear and a checklist for the car.” The AI adds the project. You can then ask it to add more items in the same chat.

Because the cloud server cannot read existing data, it will not know what is already in your Inbox. Use the local Mac server when you need the AI to reorganize current lists.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/ZoZxQwp1PiM"
    title="The Ultimate MCP Crash Course"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Practical Tips for Daily Use

Start with clear requests. Include the project name, due date, and any checklist items you want. The AI follows the structure you give it.

Use the local server for weekly reviews. Ask Claude or ChatGPT to scan your Inbox, group related tasks into projects, and suggest dates. Then confirm the changes before they stick.

For mobile capture, rely on the cloud server. Dictate a quick idea while walking and have it land as a proper to-do. Follow up on the Mac if you need the AI to see the full list.

Keep the connections off when you do not need them. Both servers are disabled by default. You can disconnect at any time from the AI app’s plugin or connector settings.

If you already use Claude for coding or writing, the same chat can now push finished tasks into Things. For more on prompting Claude models, see our guide on [using Claude Opus 5.6 and Sonnet 5.6](/blog/how-to-use-claude-opus-5-6-sonnet-5-6-guide/).

![Woman working on a laptop in a modern office](https://images.unsplash.com/photo-1758876021859-bd2371d8f0a2?auto=format&fit=crop&w=800&q=80)

## Limits and Privacy

The feature is in public beta. Some edge cases may not work yet. Cultured Code invites feedback if you hit a limit.

The local server can manage settings and windows. The cloud server cannot. Repeating tasks and certain advanced project structures may need manual follow-up.

Privacy differs by server. Local access means your data can leave your Mac and enter the AI provider’s chat history. Cloud access never reads existing items. Choose the option that matches how private you want your lists to stay.

## Conclusion

Things 3.26 turns the task manager into a place where ChatGPT and Claude can act instead of only suggest. The local Mac server handles full organization. The cloud server handles quick capture on the go. Both require a manual opt-in and an update to version 3.26.

Update your apps, enable the server that fits your workflow, and test with a small project. You can always turn the connection off. The result is fewer copy-paste steps between your AI chats and your real to-do list.

## Sources

- Cultured Code blog: Hi There MCP (December 22, 2026)
- Cultured Code support: Using AI Apps with Things (Beta)
- TechCrunch reporting on the Things 3.26 public beta
