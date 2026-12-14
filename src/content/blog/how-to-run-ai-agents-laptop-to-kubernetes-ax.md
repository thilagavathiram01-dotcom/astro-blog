---
title: "How to Run AI Agents from Laptop to Kubernetes with AX"
description: "Declare AI agent tasks once with Google AX and promote the same manifests from a local cluster to GKE for scalable sandboxed runs."
pubDate: 2026-12-14T16:00:00
heroImage: "https://images.unsplash.com/photo-1667372459470-5f61c93c6d3f?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["developer", "ai-tools", "tutorials", "how-to", "google", "ai"]
noindex: false
---

AI agents that work on a laptop often need a full rebuild before they can run safely on a shared Kubernetes cluster. Google’s open-source Agent Executor (AX) removes that friction. You declare the work, the starting files, and the network rules once. The same YAML then runs on a local kind cluster and on Google Kubernetes Engine (GKE).

This guide walks through the December 2026 developer preview of AX v0.4. It uses the official word-count fixer example with the Antigravity coding agent. You will see how a Workspace, a Gateway, and a Task keep secrets outside the sandbox and how `ax promote` moves the job to GKE in seconds.

![Developer workspace with multiple monitors showing code](https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=800&q=80)

## Why hand-built agent runtimes break

Running agents for a team requires four pieces around each agent: a sandbox for the code it writes, a prepared environment, control over what it can reach, and lifecycle management. Teams often build these by hand—one version for the laptop and another for the cluster. The setups diverge, credentials leak into sandboxes, and promotion becomes a manual rewrite.

AX sits on top of Agent Substrate. It turns those four pieces into declarative primitives you apply with a kubectl-style CLI. A Workspace packages the starting files into a reusable snapshot. A Gateway lists the only hosts a sandbox may contact and injects credentials on the way out. A Task combines the image, Workspace, Gateway, and goal into one sandboxed run. Because the manifests stay independent of the cluster, you test locally and promote unchanged.

The official walkthrough assumes basic GKE knowledge. If you need a refresher, start with the GKE overview on Google Cloud docs.

## Prepare your environment

Export a Gemini API key as `GEMINI_API_KEY`. Install the AX CLI:

```bash
curl -fsSL https://github.com/google/ax/releases/latest/download/install.sh | sh
export PATH="$HOME/.ax/bin:$PATH"
```

Pin the version you test (v0.4.0 in the December walkthrough) so manifests stay compatible while the v1alpha1 APIs evolve. For the local path, AX’s developer mode starts a kind cluster for you—no separate Kubernetes install required.

You can also hand the setup prompt to a coding agent. The Antigravity CLI (agy) is pre-installed in the example image and can drive the local start, Workspace creation, Secret, Gateway, and Tasks.

## Declare the Workspace, Gateway, and Task

A Workspace declares the starting environment. AX runs its setup once, keeps a snapshot, and gives each Task its own copy. In the word-count example the Workspace holds a small Python project whose `word_count` function splits only on single spaces, so tabs or double spaces break the test.

A Gateway lists the hosts the sandbox may reach. Requests to any other host fail. It also lets Agent Substrate’s egress proxy inject the real API key onto approved calls. The key itself lives in a Kubernetes Secret labeled `ax.io/credential=true`. The sandbox only ever sees the string `placeholder`.

A Task is the portable unit of execution. It puts the image, Workspace, Gateway, and goal together. AX tracks sandbox state rather than command exit status, so the Task stays `Running` after its command exits. The example commands run the tests after the agent finishes and write the result to `/workspace/.ax/result`. The tests, not the agent’s reply, decide success.

Enable `debug: true` only for local development. It allows `ax ssh` so you can inspect files. In production, have the Task report results through an API and leave debug off.

## Run the example locally

Start AX on the local cluster:

```bash
ax local start
```

Create the Workspace, the credential Secret from your environment, the Gateway, Task 1 (`fix-test`) that runs the coding agent, and Task 2 (`probe`) that shows what the sandbox can see. Both Tasks share the Workspace and Gateway but run in separate sandboxes with their own file copies.

When Task 1 finishes, inspect the report:

```bash
ax ssh fix-test -- cat /workspace/.ax/report.txt
```

You should see one file changed and tests OK. Task 2 confirms isolation: its own Workspace copy still has the failing test, the hash matches, the Gemini API call returns HTTP 200 (Gateway injected the key), and an unlisted host fails to resolve.

Delete the local cluster when finished:

```bash
ax local delete
```

## Promote the same manifests to GKE

AX runs on any Kubernetes cluster that has Agent Substrate installed. The official example used GKE 1.37.3 with two c3-standard-4 nodes for sandboxes. Three extra steps are required on the cluster:

1. Install Agent Substrate following the Agent Substrate on GKE guide, then run `ax install --context "$CLUSTER_CONTEXT"` as a cluster admin.
2. Store the API key in a Secret on the cluster as well—`ax promote` does not copy Secrets.
3. Size the workers for the Workspace and Task. The example WorkerPool gives each worker 2 CPU and 6 GiB, which covered the 2 CPU / 4 GiB Task.

Promote Task 1:

```bash
ax promote fix-test --context "$CLUSTER_CONTEXT"
```

In the December 2026 walkthrough the promoted Task finished on GKE 13 seconds after the command, with the same fix and OK result. The cluster (including Agent Substrate’s two service nodes) cost under $1 an hour at us-central1 list prices, so delete it after testing.

![Kubernetes cluster visualization with blue containers](https://images.unsplash.com/photo-1667372459470-5f61c93c6d3f?auto=format&fit=crop&w=800&q=80)

## Tips for production use

- Model each goal as its own Task. One goal per Task keeps results and sandboxes separate. If you need follow-up turns in the same Task, file the use case on the AX GitHub issue tracker.
- Check for a saved result on resume. Resuming a Task restarts its command on the saved `/workspace`, so have the command look for its own result first.
- Give each agent its own key. The sandbox holds only a placeholder, but requests still spend the key’s quota. A dedicated key lets you track usage and revoke access.
- Use AX where its components help. It fits agents that need a sandbox, prepared files, or credentials kept outside the sandbox. A short script with no secrets can run without it.
- Pin the release you test and watch the roadmap for budgets, sessions, memory, and shared Workspace snapshots.

For related agent work on Android, see our guide on [ADK Kotlin 2.0 graph workflows](/blog/adk-kotlin-2-0-graph-workflows-android-guide/).

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/u8e19aDgm_c"
    title="Agent Substrate in a nutshell"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

AX lets you declare an agent’s work and environment once and run the identical manifests on a laptop cluster and on GKE. The Gateway keeps the real API key outside the sandbox while still allowing approved calls. The official v0.4 preview showed a coding-agent fix completing on GKE in 13 seconds with the same result as the local run.

Start with the quickstart on the google/ax repository, pin v0.4.0, and promote a small Task. File feedback on GitHub before the first stable release so the platform matches the workloads you actually run.

## Sources

- [Declare AI agent workloads once and run them from your laptop to Kubernetes with AX](https://developers.googleblog.com/run-ai-agents-on-kubernetes-with-ax/) — Google Developers Blog, 10 December 2026
- [Agent Executor (AX) repository](https://github.com/google/ax) — Google, open source
- [Agent Substrate on GKE installation guide](https://docs.cloud.google.com/kubernetes-engine/ai-ml/install-overview-substrate) — Google Cloud
- [Choose the right topology for AI agents](https://cloud.google.com/blog/topics/ai-infrastructure/choose-the-right-topology-for-ai-agents) — Google Cloud Blog, 11 December 2026
