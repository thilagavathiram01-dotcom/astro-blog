---
title: "Evaluate AI Agents with Harbor Sandboxes on Gemini Platform"
description: "Learn how to evaluate AI agents that change environments using Harbor sandboxes on Gemini platform in Public Preview. Step-by-step guide."
pubDate: 2026-12-17T10:00:00
heroImage: "https://images.unsplash.com/photo-1764452008254-eed469a4fad3?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["ai-tools", "tutorials", "gemini", "developer"]
noindex: false
---

AI agents no longer just chat. They edit files, run scripts, update databases, and ship code. An agent can report success while leaving the wrong total in an expense report or missing a policy rule. Checking only the final reply or the trajectory is not enough once the agent changes the environment around it.

Google addressed this on December 16, 2026, by adding managed Harbor support to the evaluation service in Gemini platform. The feature is in Public Preview. It runs open-source Harbor tasks in isolated sandboxes inside your own Google Cloud project and scores both the final state and the steps the agent took.

## Why Outcome Checks Matter

Question-answering agents can often be graded from the conversation alone. Agents that modify files, services, or code need more. Every command in the log can succeed while the saved report is still wrong. The agent might use the wrong exchange rate or ignore a receipt threshold.

Harbor packages one task as a plain Git folder. It includes an instruction.md prompt, a Dockerfile for the starting environment, a task.toml for limits, and a tests/test.sh script that runs after the agent stops. The script verifies the final state. The run is recorded in the Agent Trajectory Interchange Format (ATIF).

![Developer reviewing code on dual monitors](https://images.unsplash.com/photo-1517694712202-14dd9538aa97?auto=format&fit=crop&w=800&q=80)

## How Gemini Platform Runs Harbor

The evaluation service was already generally available for models and agents. The new Public Preview runs the same open-source Harbor for you. You supply the task folders. You pick a harness and a model. The service builds a clean starting container for every trial, runs the agent in isolation, and scores both the test.sh outcome and the trajectory.

Each task runs in a gVisor sandbox on a short-lived Compute Engine VM in your project. You choose the service account. Task files, logs, and trajectories go to your Cloud Storage bucket. Private images come from your Artifact Registry. You can place the VMs on your own VPC subnet with no external IP address.

Datasets support immutable revisions. A score always points to the exact tasks that ran. A leaderboard ranks runs on each revision. Predefined trajectory metrics such as Coding Quality are available, and you can add custom metrics.

In Public Preview today the harness is antigravity-cli. Models include Gemini models and Claude models through Model Garden. Each run uses a default 16-vCPU VM, with up to 10 tasks in parallel. Bring-your-own-agent support is rolling out next.

## Step-by-Step: Run an Ablation Study

Teams often package company rules into skills (short SKILL.md guides). An ablation study shows whether a skill still adds value as models improve. The official example uses an expense-policy dataset of six Harbor tasks. Each task gives the agent CSV files and exchange rates and asks what the company reimburses under its travel policy. The rules (a $25 receipt threshold, meal and hotel caps, no alcohol) exist only in the skill file.

**Step 1: Package the tasks.** Write the task folders or use a public benchmark. For the tokyo-trip task the prompt names the policy but does not include the rules. After the agent stops, tests/test.sh compares the generated report.json with the expected answer. The check passes only if the total is within half a cent and the rejected lines match. The tests folder is not visible to the agent while it works. Upload the folder as a dataset in the Google Cloud console or import it via the API.

**Step 2: Run the baseline.** Execute Revision 1 (without the skill) on the antigravity-cli harness. Test two models at high thinking, three runs each. Without the skill the agent must guess, ask for the rules, or stall.

**Step 3: Add the skill.** Create Revision 2 by adding the SKILL.md file and updating the Dockerfile and task.toml. Save it as a new immutable revision. Revision 1 stays intact.

**Step 4: Run again.** Execute the same models and number of runs against Revision 2. Nothing else changes.

**Step 5: Read the results.** The leaderboard ranks runs by test.sh pass rate. In the published example both gemini-3.8-flash and gemini-4-argon scored 0/6 on every baseline run and 6/6 on every run with the skill. The trajectory shows whether the agent opened the skill before writing the report. Failed without opening the skill means the description needs work. Failed after reading it means the instructions inside the skill need work. Passed without the skill means the task no longer tests that skill.

![Server racks in a data center](https://images.unsplash.com/photo-1558494949-ef010cbdcc31?auto=format&fit=crop&w=800&q=80)

You can drive every step through the REST API for CI pipelines or coding agents. A companion notebook is available on Colab.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/Rh6KWngr8T4"
    title="Harbor x LangChain: A Unified Stack for Evaluating Agents"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Tips for Reliable Evaluations

- Check the check first. On local Harbor an agent that does nothing should score zero. A reference solution should score full marks.
- Run multiple trials. Agents are non-deterministic. Three runs per configuration is a practical minimum.
- Use revisions. Never overwrite a dataset. Scores stay tied to the exact task version.
- Add a custom metric that verifies the agent actually opened the skill file.
- Keep private data inside your project. The gVisor isolation and VPC controls keep credentials and task files under your IAM.

## Limitations in Public Preview

Only the antigravity-cli harness is supported today. Bring-your-own-agent support is coming. Customer-managed encryption keys and VPC Service Controls are not yet available for these runs. Compute defaults to 16 vCPUs per run with a maximum of 10 parallel tasks.

## Conclusion

Harbor on Gemini platform gives developers a practical way to grade agents that change their environment. You get a reproducible starting state, an isolated sandbox, an outcome script, and a trajectory record, all running inside your own Google Cloud project. The expense-policy ablation shows the pattern: run the same tasks with and without a skill, then read both the pass rate and the trajectory.

Start with a small public dataset or the sample in the console. Package one real task from your workflow, upload it, and compare two models. The same tasks can later become reinforcement-learning rollouts or shared benchmarks.

For related agent work on Google Cloud, see the guide on [secure microVMs for agent compute](/blog/agent-compute-engine-secure-microvms-guide/).

**Sources**
- Google Developers Blog: Evaluating sandbox agents with Harbor on Gemini platform (Dec 16, 2026)
- Google Cloud documentation: Evaluate agents in Harbor sandboxes
- Harbor framework documentation
