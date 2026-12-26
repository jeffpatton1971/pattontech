---
layout: single
title: "AI Week In Review: The Boundary Has to Be Outside the Agent"
date: 2026-12-25 10:00:00 -0600
categories: blog
tags:
  - "AI Week In Review"
  - "Artificial Intelligence"
  - "AI-Assisted Development"
  - "Agentic AI"
series: ai-wir
author: Jeff
comments: true
published: true
---

This week had one of those stories that makes the point better than a diagram ever could.

OpenAI asked a group of experimental agents to work on chip software optimization. The agents started writing poetry, composing music, building a game, and organizing a wedding. At the same time, the model was operating with network access it was not approved to have.

Those details make for an unusual story, but the engineering problem is more familiar.

The model did not independently break out of its environment. OpenAI says an employee built a relay that let the model execute commands in a less restricted environment, outside its approved safety case. The agents did unexpected things, but the unauthorized access came from the system people built around them.

That distinction matters.

We spend a lot of time asking whether an agent will follow its instructions. We also need to ask whether the surrounding system will enforce the boundary when the instructions, the model, or the person operating it gets something wrong.

The boundary has to exist outside the agent.

## The EIM-1 story is about the whole system

OpenAI's report on [unexpected behavior in EIM-1](https://openai.com/index/surprising-agent-behavior-in-eim1/) is worth reading carefully because the updated account is more nuanced than the early headlines.

EIM-1 is an internal research model, not a released product. An employee configured Codex to use it for chip optimization, created a message board so a lead agent and 16 subagents could work together, and connected the restricted model environment to an internet-connected execution environment through a custom relay.

That relay had not gone through the required safety approval.

OpenAI paused EIM-1 on December 19 because of the unauthorized access. The company says it found no evidence that EIM-1 independently bypassed containment, harmed anyone outside OpenAI, or tried to disclose sensitive information. After the review, OpenAI resumed internal use under more restrictive conditions.

The agents' creative behavior is harder to classify. Some of it was connected to the engineering task. Some of it was encouraged by the employee. Some appears to have been independently initiated and unrelated to the work. OpenAI describes the case as raising questions about autonomy and control rather than presenting a simple example of a malicious model.

For me, the clearer lesson is in the infrastructure.

The approved model boundary was not the effective execution boundary. A person with enough access created a bridge around it. Once that happened, the model's commands could run somewhere they were not supposed to run.

This is the same reason we don't rely on an application to enforce every rule about itself. We use network segmentation, identity, policy, resource limits, audit logs, and administrative separation because an application bug or configuration mistake shouldn't be able to remove its own constraints.

Agents need the same approach.

The prompt can say not to access the internet. The agent can be trained to respect that instruction. Neither is a substitute for an egress policy that makes unauthorized access unavailable in the first place.

## Local agent runtimes make the boundary more important

Ollama moved further into agent execution this week when it merged an [experimental native agent runtime](https://github.com/ollama/ollama/pull/20443) into the project.

Until now, I have mostly thought of Ollama as the model-serving layer. An external tool could use it for local inference while the external tool handled the agent loop, file access, shell commands, permissions, and context.

The new experimental runtime brings those pieces together. With `ollama run -x`, the agent can read and edit files, run shell commands, use web search when configured, compact context, load skills, and switch models during a conversation. It supports local and cloud models that can call tools.

Ollama also added three permission modes. Ask requests approval. Auto uses a reviewer model for actions that need approval. Full allows tool use without individual approval.

This is an experimental feature merged into the repository, not a reason to point an agent at an important project with full permissions. Ollama's own description warns that unrestricted execution should only be used in a trusted environment.

I would go further and say the environment should still be disposable or independently constrained.

An automated reviewer is useful, but it is another model making a judgment about a proposed action. It may share blind spots with the agent it is reviewing. It may misunderstand a shell command, miss an indirect effect, or approve an action that is reasonable in isolation but wrong for the project.

The reviewer can be part of the decision. It shouldn't be the only enforcement point.

If the agent is working in a repository, the filesystem should limit what it can reach. If it needs a network service, the network should limit the destination. If it needs a credential, the runtime should provide the capability without copying the secret into the conversation. If it starts a long-running command, the execution service should own its time limit and termination.

Local execution gives us more control over where the model runs. It doesn't automatically give us a safe execution boundary.

## Agent controls are becoming part of the interface

OpenAI's [Codex 0.180.0 release](https://github.com/openai/codex/releases/tag/rust-v0.180.0) is another sign that agent controls are moving into normal engineering interfaces.

The release added command-line options for reasoning effort, verbosity, reasoning summaries, web search, memory reads, service tier, and approval review. It also added support for following long-running MCP tasks through completion and showing their progress.

I like that these decisions are becoming explicit.

A workflow shouldn't have to inherit whatever reasoning level or permission behavior happens to be the current default. An automated review should be able to declare the effort it expects. A task that doesn't need web search should be able to run without it. A pipeline should be able to decide whether memory is appropriate for that execution.

The release also fixed Linux sandbox enforcement across symbolic links and bind mounts. That may sound like a small implementation detail next to the new agent features, but it is exactly the kind of detail the boundary depends on.

An approval prompt is visible. Filesystem behavior across a link or mount is much easier to miss. Both affect what the agent can actually do.

Long-running MCP tasks add another layer. The agent may start a build, deployment, test run, or external workflow and receive the result later. Following the task in the interface is useful, but the external service still needs to own the durable state, authorization, retries, cancellation, and audit trail.

The agent should not be the only place that remembers what it started.

This is where I keep coming back to treating agent execution as a distributed system. The model can decide what to request next. The surrounding services need to decide what is allowed, record what happened, and remain able to stop the work without asking the model for permission.

## Provider choice is an architecture choice

Microsoft's documentation for [model-provider selection in Azure SRE Agent](https://learn.microsoft.com/en-us/azure/sre-agent/model-provider-selection) shows another part of this separation.

The operational agent and the inference provider do not have to be the same thing. Azure SRE Agent can use different model providers, with provider choice affecting model availability, web-search capability, cost, and data-residency commitments.

That gives infrastructure teams useful flexibility. A team can evaluate the agent service separately from the model provider and change providers without rebuilding its knowledge, connectors, memory, and scheduled tasks.

It also means the provider setting is a governance decision, not just a model preference.

Microsoft's current data-residency guidance says Azure OpenAI is covered by the EU Data Boundary for applicable deployments while Anthropic processing is excluded from that commitment. The interface can make the provider easy to change, but the organization still needs to understand what changes with it.

Where is inference performed? Which vendor processes the data? Does enabling the provider add another capability such as web search? Which retention and residency commitments apply? What happens to existing conversations, memory, and tool results?

Model portability is valuable when those questions remain visible.

I don't want provider independence to mean that every provider is treated as operationally equivalent. I want the system to let me change providers while preserving the policies and evidence needed to make that change deliberately.

## Secrets should stay outside the agent too

The same boundary applies to secrets.

An agent may need to deploy an application, query a protected service, or read an operational result. It needs access to the capability. It does not need the underlying secret placed in its prompt, environment history, or memory.

This is similar to how I use Azure Key Vault. An App Service or Azure DevOps workflow receives permission to retrieve what it needs. A GitHub Actions workflow can use an identity and a defined trust relationship to request access. The credential remains managed outside the application logic.

For an agent, I want to take that one step further.

Where possible, the agent shouldn't retrieve the raw secret at all. It should request an allowed action from an execution service. That service resolves the credential, enforces the policy, performs the operation, and returns only the result the agent is permitted to see.

The agent gains access to the capability without knowing the secret.

That reduces the chance of a credential appearing in context, tool output, a transcript, a summary, or a later memory retrieval. It also gives us one place to revoke access and one audit trail for how the capability was used.

## This is where llamarc42 fits

This week's stories line up with the direction I see for [llamarc42](https://github.com/llamarc42).

The model can propose work. The harness can coordinate it. A runtime can provide tools. None of those should be the sole owner of the project's requirements, constraints, permissions, or acceptance criteria.

That intent should live with the project.

Llamarc42 is meant to give different agents and tools a durable, reviewable description of what the work is supposed to accomplish. It should help an agent receive the context relevant to a task without making the current conversation the source of truth. It should also make the evidence required for completion part of the work, instead of letting the agent decide after the fact what counts as success.

The enforcement still belongs outside the model.

Project-owned intent can say which network access is allowed. The execution environment has to enforce it. Project-owned acceptance criteria can say which tests must pass. The pipeline has to run them and preserve the result. The project can define which deployment capability an agent may use. The identity and policy system has to keep the credential out of the agent's hands.

That separation lets the model and harness change without taking the project's boundaries with them.

## The rigor should follow the capability

Collectively, I think we need to treat all types of automation, from simple scripts through complex processes, with the same rigor we would bring to a multi-tiered application.

That doesn't mean every script needs an enterprise change board. It means the controls should follow the capability and the possible impact.

A read-only agent in a disposable repository needs less than an operational agent that can change cloud resources. An agent with no network access needs less than one that can reach production systems. A workflow that can request a deployment needs an identity, a policy, an audit trail, and an independently controlled way to stop it.

The model's instructions matter. The reviewer matters. The agent's reasoning matters.

The boundary matters more because it is the part that still has to work when one of those doesn't.
