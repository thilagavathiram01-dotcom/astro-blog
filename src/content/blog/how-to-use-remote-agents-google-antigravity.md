---
title: "How to Use Remote Agents in Google Antigravity"
description: "Step-by-step guide to launching Google Antigravity Remote Agents from the app, CLI, or browser so coding tasks keep running in the cloud."
pubDate: 2026-12-01T14:00:00
heroImage: "https://images.unsplash.com/photo-1764452008254-eed469a4fad3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "developer", "google", "ai"]
noindex: false
---

Google Antigravity Remote Agents let you start a coding task and walk away. The agent runs inside a Google-managed cloud environment. It keeps working even after you close the laptop lid, switch to your phone, or lose the network connection.

This is useful for long-running jobs such as fixing a failing test suite, preparing a pull request, or generating documentation across a repository. You attach GitHub repos, Drive files, or uploads as resources. The agent never touches your local disk unless you choose Remote Control instead.

![Person coding on a laptop at night with city lights in the background](https://images.unsplash.com/photo-1764452008254-eed469a4fad3?auto=format&fit=crop&w=800&q=80)

## What Remote Agents do

Remote Agents execute your session and tools in an isolated Linux cloud container. The host machine does not need to stay powered on. Progress continues in the background. You can check status or unblock a permission request from any browser, including a phone.

Google limits the feature to personal Google Accounts on Google AI Pro or Google AI Ultra plans. It is not available on the free plan, Google AI Plus, or business accounts (Workspace or Google Cloud). Rollout is gradual, so the option may appear a few days after you subscribe.

The agent works only with resources you attach to a remote project. Those include GitHub repositories (cloned automatically after OAuth), Google Drive files and folders (read on demand), and uploaded files. Uploads are limited to 8 MiB per file, 50 files or 100 MiB per project, and 2 GiB across the account. Uploaded files land in `/home/antigravity/upload` and persist across conversations in that project.

## Remote Agents versus Remote Control

Antigravity offers two remote options. Remote Agents run in Google’s cloud and ignore your local filesystem. Remote Control connects a browser to the Antigravity App or CLI already running on your own machine. Remote Control needs the host to stay online and can reach local folders, dev servers, and uncommitted changes. Use Remote Agents when you want background execution that survives sleep or travel. Use Remote Control when the task depends on local tools or hardware.

You can switch between them on antigravity.google.com with the instance switcher (left sidebar on desktop, top bar on mobile). The switcher lists Remote Conversations and any connected local hosts.

## Start a Remote Agent in the desktop app

1. Open the Antigravity App and sign in with a qualifying personal Google Account.
2. In the left sidebar, click the + next to Projects (or open the project selector in the message box) and choose New Remote Project.
3. Optionally click Add Resource. Attach a GitHub repository, Google Drive files, or uploads from your computer, then click Next. Skip this step if you will add resources later.
4. Enter a name under Set Project Name and click Create.
5. Select the new remote project and type a prompt in the message box.

You can also start from a GitHub repository directly. In the message box project selector, choose Remote > GitHub Repositories. Connect GitHub if prompted, then pick a repo. Antigravity creates or selects a matching remote project automatically.

Once the conversation starts, the agent works in the cloud. Close the app. The task continues. Reopen later from the same project to see progress, approve permissions, or send follow-up instructions.

![Developer workspace with multiple monitors and code on screen](https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=800&q=80)

## Start from the browser or phone

No desktop install is required. Open a browser and go to antigravity.google.com. Sign in with the same eligible personal account. Type a prompt to start a standalone remote conversation, or click Create Project next to Projects in the left sidebar to attach resources first.

On a phone browser the layout adapts. Use the instance switcher in the top bar to move between Remote Conversations and any Remote Control sessions. This lets you launch an idea from your phone while away from the desk, then review the result later on a larger screen.

## Start from the CLI

Update first. Remote Agents need Antigravity CLI 1.4.12 or later. Run:

```
agy update
```

Sign in with a qualifying personal account. The CLI displays the account and plan at startup and in `/help`.

Start a session with the remote flag:

```
agy --remote-agent
```

The first run on a machine creates a remote project named CLI Project followed by your machine name. Later sessions reuse it. The status line shows “remote” and the project name. Every prompt in that session runs remotely. The agent continues even if your terminal disconnects or the machine sleeps. Resume later from the CLI, the App, or the web.

Add `--project="name"` to target an existing remote project or `--new-project` to create one named after the current folder. Use `/projects` inside the session to switch.

Note that the remote agent cannot read or write files in the directory where you launched the CLI. Attach code and files to the remote project instead.

## Attach repositories and files

In the App or on the web, use Add Resource when creating or editing a project. GitHub repos are cloned into the cloud workspace. Drive files are fetched when the agent needs them. Uploads go to `/home/antigravity/upload`.

In the CLI, manage resources with `/projects`. The agent sees only what you attach. For a simple test, upload a small JSON config and ask the agent to print the hostname, list the upload directory, and check for specific keys in the file. The output confirms it is running on a remote Linux host, not your laptop.

## Tips for reliable results

Write prompts that name the goal, the files or packages involved, and how to verify success. Mention specific test commands when possible. The agent has no access to your local uncommitted changes, so commit or upload anything it needs.

Watch for permission prompts. You can approve them from the phone browser while the cloud session continues. Review diffs and pull requests before merging, the same way you would with a local agent.

Remote Agents pair well with other Antigravity features. For multi-step feature work you can still select Orchestrator inside a remote conversation so a frontier model plans and Hydrogen executes. See the earlier guide on [how to use Orchestrator in Google Antigravity with Gemini 4 Hydrogen](/blog/how-to-use-orchestrator-google-antigravity-gemini-4-hydrogen/) for the planner-executor flow.

Quota is shared with the rest of your plan. Long background tasks consume tokens while you are away, so start with smaller jobs until you see typical usage.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/_YIAcXZg9Yk"
    title="Remote Agents in Google Antigravity"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Remote Agents turn Google Antigravity into a background coding service. Create a remote project in the App, browser, or CLI, attach the repositories and files the agent needs, then send the prompt. The cloud session keeps running after you close the laptop or switch devices. Check progress or approve steps from any browser.

Start with a single-repo fix or a documentation pass so you can compare the result against a local run. Official steps are in the [Remote Agents documentation](https://antigravity.google/docs/remote-agents) and the short walkthrough video from the Antigravity channel.

## Sources

- [Remote Agents](https://antigravity.google/docs/remote-agents) — Google Antigravity Docs
- [Working Remotely with Google Antigravity](https://codelabs.developers.google.com/working-remotely-with-google-antigravity) — Google Codelabs
- [Remote Agents in Google Antigravity](https://www.youtube.com/watch?v=_YIAcXZg9Yk) — Google Antigravity YouTube channel
- [How agents are reshaping software engineering](https://blog.google/innovation-and-ai/technology/developers-tools/google-antigravity-varun-mohan/) — Google Blog, 30 November 2026
