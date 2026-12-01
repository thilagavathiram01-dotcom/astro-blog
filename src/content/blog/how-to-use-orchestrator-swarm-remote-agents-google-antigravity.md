---
title: "How to Use Orchestrator, Swarm, and Remote Agents in Google Antigravity"
description: "Step-by-step guide to Orchestrator model switching, /swarm parallel agents, and Remote Agents in Google Antigravity with Gemini 4 Neon, Hydrogen, and Carbon."
pubDate: 2026-12-01T19:30:00
heroImage: "https://images.unsplash.com/photo-1516321318423-f06f85e504b3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "how-to", "gemini", "developer", "google"]
noindex: false
---

Long coding tasks no longer need one model locked in from the first prompt. Google Antigravity now coordinates Gemini 4 Neon, Hydrogen, and Carbon through Orchestrator, runs parallel teams with /swarm, and keeps work going in the cloud with Remote Agents.

These features arrived in the weeks before November 30, 2026. They work in the Antigravity App, the CLI, and IDE extensions. You pick the right tool for the size of the job instead of forcing every step through a single conversation.

![Developers collaborating on code at a shared desk](https://images.unsplash.com/photo-1522071820081-009f0129c71c?auto=format&fit=crop&w=800&q=80)

## What Orchestrator, /swarm, and Remote Agents Do

Orchestrator keeps one conversation but switches models mid-task. A planner model (Gemini 4 Neon by default on Pro and Ultra, or Gemini 4 Carbon) explores the codebase, writes a plan, and reviews progress. A faster executor (Gemini 4 Hydrogen by default) handles searches, file edits, builds, and tests. Control returns to the planner when the executor hits friction or when you send a new message.

Google reports that on Terminal-Bench 4.0 this pairing reaches near-Carbon success rates while finishing tasks 19% faster and using 24% less quota. It is not a static router that guesses difficulty on turn one. Both models collaborate inside the same task.

/swarm turns your current conversation into a coordinator. It splits the work into named workers that run in isolated Git worktrees so edits never collide. Verifier agents run tests and challenge diffs. Everyone posts on a shared message board. You get a live roster and an interactive trajectory graph so you can inspect or steer any agent.

Remote Agents run sessions in a Google-managed cloud environment. Start a refactor or feature build, close your laptop, and check progress from a phone or browser at antigravity.google.com. The work continues even if your local machine is offline.

If you already use other models in Antigravity, the same surfaces now give you these coordination tools. See also our earlier guide on [accessing Claude Opus 5.5 in Google Antigravity](/blog/access-claude-opus-5-5-google-antigravity/).

## How to Enable and Use Orchestrator

Orchestrator is available on Google AI Pro (paid plans or eligible trials) and Google AI Ultra. In Gemini Enterprise it runs only Gemini 4 Carbon High paired with Gemini 4 Hydrogen High.

1. Open the Antigravity App or start the CLI in your project folder.
2. Click the model selector under the prompt box (or type `/model` in the CLI).
3. Choose Orchestrator. On Pro and Ultra you can hover it to pick the planner for this conversation, or set defaults under Settings > Models > Orchestrator Settings.
4. Type your task. The planner explores the repo, writes a concrete plan with re-planning conditions, then hands execution to Hydrogen.
5. Watch the hand-offs. If a test fails twice or an interface behaves differently than expected, control returns to the planner automatically.

For everyday feature work, bug fixes, and multi-file debugging, leave Orchestrator selected. Switch to standalone Gemini 4 Carbon or Neon only when every intermediate step needs maximum reasoning depth on a single model. Use standalone Hydrogen for package upgrades, boilerplate, or unit tests on well-defined functions.

![Laptop screen showing code and terminal output](https://images.unsplash.com/photo-1555066931-4365d14bab8c?auto=format&fit=crop&w=800&q=80)

## Launch Parallel Agents with /swarm

Use /swarm when a task splits cleanly across files, packages, or questions, or when you want a second agent to review before you see the result. It is available in the App and CLI for Google AI Pro and Ultra subscribers.

1. Update the Antigravity App to v2.31.0 or later (CLI 1.4.12 or later).
2. Open your project and pick a base model if you want workers to default to something other than the conversation model.
3. Type `/swarm` and press Tab or Enter to insert the command.
4. Describe the task. Example: `/swarm Add unit tests for the date utilities in src/utils/date.ts and the currency formatter in src/utils/currency.ts, then run npm test.`
5. The coordinator names the swarm, creates workers such as @parser or @api-tests (or numbered groups like @fix-1 through @fix-4), and posts briefs on the shared board.
6. Open the Swarm pane from the coordinator’s reply. Watch the Board tab for messages, the Members tab for tool activity, and the Graph tab for the trajectory.
7. Steer the team by messaging the coordinator about scope changes, or message a specific worker directly to answer a question or approve a tool call.

In the CLI, run `/swarm board` or press Alt+S for a full-screen live board. Idle agents sleep to save tokens. Commit work you care about first so you can roll back if needed.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/H9hixcRn-Bk"
    title="Google Antigravity Swarm Mode: Multi-Agent Works with Gemini 4 Carbon & Hydrogen"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Start and Monitor Remote Agents

Remote Agents keep sessions running in an isolated cloud VM. They are available to Google AI Pro and Ultra subscribers signed in with a personal Google Account.

**From the Antigravity App:**
1. In the left sidebar, click + next to Projects and select New Remote Project.
2. Optionally click Add Resource to attach a GitHub repository, Google Drive files, or uploaded files, then click Next (or Skip).
3. Select the remote project and send a prompt.

You can also start from a GitHub repository directly in the message box: open the project selector, choose Remote > GitHub Repositories, connect your account if needed, and pick a repo.

**From the web:**
1. Go to antigravity.google.com in any browser.
2. Sign in with an eligible personal Google Account.
3. Enter a prompt or click Create Project to attach resources.

**From the CLI:**
1. Update with `agy update`.
2. Run `agy --remote-agent`.
3. Enter your prompt. The status line shows “remote” and the project name.

You can check progress from a phone or another machine. When the agents finish, you return to passed tests and a pull request ready for review.

## Tips for Better Results

- Design your codebase so agents can verify their own work. Fast deterministic tests, clean lint signals, and clear repository context (reusable skills and living specs) let agents catch regressions before you open the diff.
- Start /swarm on smaller tasks first so you learn the board and graph. Assign Carbon or Neon to lead architecture and verification while Hydrogen workers handle routine edits.
- Orchestrator and /swarm complement each other. Use Orchestrator for single-session dynamic hand-offs; switch to /swarm when the work outgrows one session or needs true parallel isolation.
- Remote Agents are ideal for long refactors you do not want to babysit. Pair them with a strong local test suite so the cloud run still produces reliable results.
- Check your plan. Free and Google AI Plus do not include Orchestrator or /swarm. Hydrogen is available more broadly.

## Conclusion

Orchestrator, /swarm, and Remote Agents turn Antigravity into a place where you think at the task level instead of the line level. Pick Orchestrator for most day-to-day work so Neon or Carbon plans while Hydrogen executes. Use /swarm when you need a coordinated team working in parallel. Launch Remote Agents when you want the work to continue after you close the laptop.

Download the Antigravity App, update the CLI, and try one of the three on your next multi-file change. The official docs at antigravity.google/docs cover model selection, swarm details, and remote project setup if you need the exact click paths for your version.

## Sources

- Google Blog: How autonomous agents are reshaping software engineering (November 30, 2026) — https://blog.google/innovation-and-ai/technology/developers-tools/google-antigravity-varun-mohan/
- Antigravity Docs: Feature overview — https://antigravity.google/docs/features/
- Antigravity Docs: Choose a model (Orchestrator) — https://antigravity.google/docs/models/
- Antigravity Docs: Swarm (/swarm) — https://antigravity.google/docs/swarm/
- Antigravity Docs: Remote Agents — https://antigravity.google/docs/remote-agents/
