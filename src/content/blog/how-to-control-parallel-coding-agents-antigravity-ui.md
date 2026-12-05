---
title: "How to Control Parallel Coding Agents in Antigravity UI"
description: "Launch agents in Git worktrees or cloud from the composer, prioritize runs in the sidebar, watch live browser activity, and open docked side threads in Google Antigravity."
pubDate: 2026-12-05T14:00:00
heroImage: "https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "google", "developer"]
noindex: false
---

Google Antigravity just shipped a redesigned interface built for running multiple coding agents at once. You no longer switch between tabs to check status. The new UI puts launch options, prioritization, live browser views, and side threads on one surface so you stay in control while agents work in parallel.

This guide walks through the December 2026 update announced by Google for Developers. It covers launching agents in fresh Git worktrees or as cloud agents directly from the composer, sorting runs in the sidebar, watching browser activity in real time, taking over the cursor, and opening a docked side thread with any model.

If you already use Swarm or Remote Agents, this UI makes those capabilities easier to manage day to day. Pair it with our earlier guide on [Orchestrator, Swarm, and Remote Agents](/blog/how-to-use-orchestrator-swarm-and-remote-agents-in-google-antigravity/).

![Multiple monitors showing code in a developer workspace](https://images.unsplash.com/photo-1629904853893-c2c8981a1dc5?auto=format&fit=crop&w=800&q=80)

## Launch agents from the composer in worktrees or the cloud

The composer now lets you choose the environment before you send a task. At the top of the message box you can switch Git branches, start a new worktree, or pick a cloud agent.

A fresh Git worktree keeps the agent’s edits isolated from your main working tree. The agent never touches your core files until you review and merge. Cloud agents run the same repository in a remote environment that mirrors your setup. They stay available even if you close the laptop, which is useful for longer refactors.

To start:

1. Open a project in the Antigravity app.
2. Click the environment selector at the top of the composer.
3. Choose “New worktree” or “Cloud agent.”
4. Write your task and send it.

Cloud agents remain limited to Google AI Pro and Ultra plans. Local worktrees work on every plan.

## Prioritize runs in the sidebar

When several agents run at the same time, the left sidebar sorts conversations by what needs your attention first. Items waiting for your input sit at the top. Active runs appear next. Inactive conversations drop lower.

You can see at a glance whether an agent is thinking, running a terminal command, or waiting for you. Pin your main project folders so they stay at the top. Customize the sidebar sections to hide anything you do not use.

This removes the need to click into every chat just to check status. The interface surfaces the next decision instead of forcing you to hunt for it.

## Watch live browser activity and take over the cursor

Agents that open browsers now show their activity right beside the chat. You see the cursor move, type, and click in real time. A stop button sits at the bottom of the browser view so you can pause the agent and take control yourself at any moment.

This is useful when the agent tests a form, checks a local server, or navigates a third-party site. You no longer guess what it is doing in the background. If the path looks wrong, you step in, finish the interaction, and hand control back.

The same surface also supports voice. During a live call the area above the composer shows only the agent’s latest message so the screen stays clear. You can mute the agent and read responses instead of listening. The full transcript appears in the chat when the call ends.

## Open a docked side thread with any model

Long-running agents often generate side questions. The new docked side thread lets you open a second conversation without interrupting the main run. You pick any available model for the side thread. It stays pinned in its own panel and keeps full context of the original task.

Use it to ask a clarifying question, try an alternative approach, or research a library while the primary agent continues editing files. The main conversation log stays clean. You can expand or collapse the side thread whenever you need it.

Navigation inside long chats also improved. A side navigation bar lets you hover over previous prompts to preview them, jump between turns with keyboard shortcuts, or move through group chapters quickly.

![Developer working across multiple screens with code open](https://images.unsplash.com/photo-1719400471588-575b23e27bd7?auto=format&fit=crop&w=800&q=80)

## Tips for productive parallel work

Keep the main agent on a focused, well-scoped task and use the side thread for exploration. That prevents the primary context from filling with side quests.

Start worktrees for any change that touches more than a few files. Isolation reduces merge conflicts later.

Watch the browser view early in a web-related task so you can correct course before the agent spends many steps on the wrong page.

Pin the projects you touch most often. The sidebar prioritization only helps if the conversations you care about stay easy to reach.

If you run Swarm or Orchestrator, the new UI still applies. The sidebar and side threads sit on top of those multi-agent modes and give you finer control over individual runs.

## Conclusion

The December 2026 Antigravity UI redesign turns parallel agents from a background feature into something you manage in one place. Launch isolated work or cloud runs from the composer, let the sidebar surface what needs attention, watch browsers live, and open side threads without stopping the main agent.

Update the app to the latest version to see the changes. The walkthrough video from Google shows the layout in action. Once the controls feel natural, you can keep more agents productive at the same time without losing track of any of them.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/jYWQtG8BBSY"
    title="Google Antigravity, Redesigned"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Sources

- Google for Developers announcement on X, 4 December 2026
- Official walkthrough: Google Antigravity, Redesigned (YouTube)
- Google Antigravity product documentation and changelog
