---
layout: single
title: "AI Week In Review: Agents Are Starting to Look Like Infrastructure"
date: 2026-12-04 10:00:00 -0600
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

This week, the AI news kept moving away from one model behind one chat window.

Anthropic described migrating a major API from Python to Rust while agents handled much of the implementation work. Microsoft demonstrated an agent that makes structured decisions without a conversational model. A research project ran a 177-billion-parameter model on a phone. Alibaba released Qwen4 with immediate support across local inference tools. Anthropic released a Terraform provider for managing agents, environments, vaults, and service accounts as code.

Those are very different announcements, but they point in the same direction.

Agents are starting to look less like applications we talk to and more like infrastructure we manage. The model can change. The execution environment can change. The hardware can change. What needs to remain stable is the contract around the work: what the system is supposed to do, what it is allowed to access, and what evidence proves it behaved correctly.

## Correctness has to survive the implementation

Anthropic's write-up on [migrating its Messages API from Python to Rust](https://www.anthropic.com/research/migrating-api-to-rust) is one of the more interesting agent-engineering stories I've read in a while.

The performance result is impressive. Anthropic reports roughly 70 percent less CPU per request, more than 80 percent less memory, and about a 20 percent reduction in median time to first token for the traffic it measured.

The verification story is more useful.

Anthropic says the Rust implementation passed about 98 percent of its tests in April, but only around a quarter of production inputs matched the Python behavior. The tests said the implementation was nearly done. Real traffic said otherwise.

Some differences were small enough that both versions still returned a valid response, but the model could receive a slightly different prompt. That is the kind of compatibility problem that can hide behind a green test suite. The request succeeds, the model answers, and the behavior has still changed.

The team built several verification loops around the migration. Fast local checks let agents test hypotheses. Shadow production traffic exposed differences the normal tests missed. Engineers captured corrections as rules the agents could reuse. Anthropic describes people moving toward the edge of the process, defining correctness and handling important judgment calls while agents worked through implementation details.

That is the pattern I want to carry forward.

An agent can write a large amount of code, but it shouldn't be allowed to decide that the code is equivalent simply because its own tests pass. Correctness needs to be defined outside the implementation and checked with evidence the implementation doesn't control.

That applies whether the automation is converting an API to another language, updating a configuration file, or changing one method in a small service. The scale changes. The need for an independent contract doesn't.

## An agent doesn't have to be a chatbot

Microsoft published a [C# decision-agent example](https://devblogs.microsoft.com/dotnet/build-a-decisionpowered-dotnet-agent-with-microsoft-agent-framework-and-microsoft-foundry/) this week that makes another useful distinction.

The example routes a support ticket to a team using Microsoft-Decision-1.1. It preserves the decision evidence in a typed C# result and exposes the agent through the Foundry Responses protocol. There is no conversational model added to explain the result in friendly prose.

I like that because it removes something we often include by habit.

If the job is to choose among known actions, return structured evidence, and provide a confidence score, then a general conversational model may not be necessary. Adding one can increase cost and latency while also creating another place where the system can reinterpret a result.

The useful abstraction is the agent contract, not the chat interface.

An application can submit a bounded task and receive a typed response. The implementation behind that contract might be a decision model, a language model with tools, ordinary code, or a combination of all three. The caller shouldn't have to rebuild its workflow every time the internal approach changes.

This is also a good place to be precise about authority. A decision model can recommend which team should handle a ticket. The surrounding application still decides whether that recommendation is allowed to trigger a workflow automatically, needs a human, or should be rejected because the confidence is too low.

The model produces a decision. The application owns the action.

## The hardware boundary is moving too

[Millie 2](https://arxiv.org/abs/2611.41874) is a research project that reports running a 177-billion-parameter language model with a million-token context on a phone with 12 GB of RAM.

It doesn't fit the entire model and context into memory at once. It streams the pieces it expects to need from storage. The paper reports 14.1 tokens per second on an iPhone 18 Pro with a short context and 9.9 tokens per second in its million-token document test.

Those are the author's measurements from a preprint, not an independent guarantee that any 177-billion-parameter model will suddenly run well on a phone. The architecture still matters more than the headline parameter count.

That is the interesting part.

We tend to classify models by total size and decide where they can run from that number. Sparse activation, storage streaming, quantization, and specialized runtimes are making that shortcut less reliable. What matters is how much of the model is active for each token, how data moves through the system, and whether the workload can tolerate the resulting latency.

Alibaba's [Qwen4-35B-A3B](https://github.com/QwenLM/qwen4) release reinforces the same point from a more practical direction. The model has 35 billion total parameters but activates about 3.8 billion per token, and it arrived with immediate support across the open-source inference ecosystem.

I don't take either release as proof that cloud inference is going away. I take them as evidence that deployment placement is becoming another engineering choice.

Some tasks will belong on a hosted frontier model. Some will fit a smaller local model. Some may run on a workstation, browser, phone, or private cluster. If the contract and evaluations stay stable, I can compare those options without rewriting the entire application around each one.

## Agent configuration is becoming infrastructure as code

Anthropic's new [Terraform provider](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform) makes the infrastructure comparison explicit.

The beta provider can manage workspaces, service accounts, managed agents, environments, vaults, skills, and related resources. Changes move through the familiar Terraform plan and apply workflow, which means agent configuration can be reviewed, versioned, and promoted with the rest of the infrastructure.

That is a meaningful shift from configuring an agent through a web form and hoping someone recorded what changed.

If a tool is added, a network boundary changes, or an agent gains access to a new environment, I want that change visible in source control. I want to review the plan, understand the blast radius, and know which version was deployed. I also want drift to be a detectable condition rather than a surprise discovered during an incident.

The provider documentation makes a security point that is easy to overlook: the provider itself runs with access to Anthropic credentials, so the source address matters. Anthropic identifies `anthropics/anthropic` as the only official provider source and recommends committing the lockfile.

That is the supply-chain lesson from last week continuing into this one. Infrastructure as code gives us a reviewable path, but the provider and its dependencies still need to be trusted and pinned.

Secret handling needs the same care. An agent may need the capability to deploy a service, call an internal API, or publish an artifact. It doesn't need the underlying credential placed in its prompt or configuration. The environment should resolve the secret at the point of use, enforce the policy around it, and record what happened.

The agent gets the capability it needs without knowing the secret itself.

That principle applies from a simple script through a managed multi-agent system. If the automation can affect a real environment, it deserves the same identity, least-privilege, review, and audit practices I would bring to a multi-tiered application.

## The stable layer should belong to the project

This week also makes the role of [llamarc42](https://github.com/llamarc42) clearer to me.

The model is becoming replaceable. The agent implementation can be conversational or structured. The runtime can move from cloud infrastructure to local hardware. The configuration can be managed through Terraform. None of those layers should own the project's engineering intent.

Llamarc42 is meant to preserve that stable layer: the requirements, architectural decisions, constraints, and acceptance criteria that describe what the project expects regardless of the implementation underneath it.

That context can define the contract Anthropic's migration approach needs. It can describe what evidence a decision agent must return. It can establish which model placements are acceptable for a workload. It can identify which tools and capabilities an agent may receive and which actions require independent approval.

This doesn't make llamarc42 an execution platform or a replacement for Terraform. It gives those systems project-owned expectations to work from.

When an implementation changes, the project should be able to ask the same questions again. Does the new version preserve the behavior we rely on? Does it stay inside the same boundaries? Does it produce evidence that satisfies the same acceptance criteria?

If the answer changes because the model or runtime changed, that should be visible as an engineering decision, not hidden as a side effect of an upgrade.

## Infrastructure is useful because it can be managed

Calling agents infrastructure isn't just a way to make them sound important.

Infrastructure has versions. It has identities and permissions. Its configuration is reviewable. Changes can be planned before they are applied. Behavior is monitored after deployment. Dependencies are pinned. Secrets are resolved through controlled paths. Failures produce evidence that can improve the next release.

That is where the AI work seems to be heading.

The chat window will still be useful, but it won't define the system. Agents will sit behind APIs, respond to events, make bounded decisions, run on different hardware, and move between models as the cost and capability change.

The implementation will keep moving. The contract, the policy, and the evidence need to outlast it.
