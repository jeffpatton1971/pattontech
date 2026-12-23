---
layout: single
title: "AI Week In Review: Owning the Agent Means Owning the System"
date: 2026-12-18 10:00:00 -0600
categories: blog
tags:
  - "AI Week In Review"
  - "Artificial Intelligence"
  - "AI-Assisted Development"
  - "Agentic AI"
series: ai-wir
author: Jeff
comments: true
published: false
---

This week, I'm noticing a growing trend that I think is worth looking at.

The AI stack is becoming easier for us to own.

Smaller open models are doing work that used to require much larger infrastructure. Local runtimes are moving beyond chat and code completion into agents that can interact with websites. Agent definitions are starting to live in source control and move through deployment pipelines. Evaluation is becoming less about whether a model produced a convincing answer and more about whether an agent completed the right task in the right way.

I like where this is going, but owning more of the stack also means owning more of the responsibility.

If I can run the model locally, connect it to tools, and deploy the agent from a repository, then I also need to decide what it can access, how a change gets reviewed, what evidence proves it worked, and how I can roll it back when it doesn't.

The model is only one part of that system.

## Smaller models change the operating model

Mistral released [Mistral 5 Nano and Mistral 5 Flash](https://mistral.ai/news/mistral-5/) this week. Both are open-weight mixture-of-experts models, with Nano using 6.7 billion active parameters out of 95 billion total and Flash using 24.1 billion active parameters out of 422 billion total.

Mistral positions Nano for high-volume, latency- and cost-sensitive reasoning and agentic work. The company says it can run on a single NVIDIA Hopper GPU. Flash is aimed at agentic and coding workloads where more capability is needed without moving all the way to the largest models.

The performance comparisons are Mistral's claims, and both models are still in public preview. I wouldn't treat a launch benchmark as a reason to replace a model that is already working.

What interests me is the direction.

For a while, the default assumption was that more capable AI required a larger hosted model and more dependence on someone else's infrastructure. Efficient open models create another option. A team can choose to operate a model closer to its data, put it inside its own network boundary, or specialize it for a narrow workload where a general-purpose frontier model may be unnecessary.

That doesn't make the hosted-versus-local decision simple. Local inference still has hardware, patching, capacity, monitoring, and lifecycle costs. An open-weight model also doesn't become safe or reliable just because I can download it.

It does mean the choice is becoming an architecture decision instead of a foregone conclusion.

I can select a model based on the task, the sensitivity of the data, the latency I need, and the operational responsibility I'm prepared to take on. Model size matters, but so do deployment boundaries and who controls them.

## Local agents are moving from answering to doing

Ollama's [December 17 release](https://github.com/ollama/ollama/releases/tag/v0.40.24) added local support for Ai2's MolmoWeb2 family of browser agents. These models read screenshots and complete tasks on websites through a Chrome extension. The release includes models from 2 billion to 27 billion parameters.

That is a meaningful step beyond running a chatbot on a workstation.

Once a local model can operate a browser, it can potentially see whatever the browser session can see and act anywhere that session is authorized to act. Keeping inference on the workstation may reduce one class of data exposure, but it doesn't reduce the importance of access control. In some ways it makes the boundary more important because the agent is now sitting closer to the user's authenticated tools.

This is where I think capability-based access becomes useful.

An agent should receive access to the action it needs, not broad access to the credential behind it. If the task is to read a deployment result, the agent needs a bounded way to retrieve that result. It doesn't need the underlying token copied into its prompt, configuration, or memory.

That is similar to how I use Azure Key Vault. An application service or an Azure DevOps workflow can be given access to a secret without putting that secret into the application. GitHub Actions can use the same general pattern once the workflow has an identity and permission to request what it needs.

The details are different, but the overall idea is the same. In the context of agents, we can extend this beyond the application or workflow. Agents gain access to the capability they need without knowing the secret.

The execution environment should resolve the credential at the point of use, enforce the policy around it, and return only the result the agent is allowed to see. The permission should be narrow, temporary where possible, and visible in an audit trail.

Local execution changes where the work happens. It doesn't remove the need to engineer the access around that work.

## Agent definitions belong in the delivery process

Microsoft published a practical guide this week for [CI/CD with prompt agents in Foundry](https://devblogs.microsoft.com/foundry/cicd-for-microsoft-foundry-prompt-agents/). The workflow keeps the agent definition in Git, deploys it with GitHub Actions, creates an immutable version, tests that candidate, and promotes it when it is ready.

I think this is the right mental model.

An agent definition includes the model, instructions, and tools. Changes to any of those can change the agent's behavior. A prompt edit may look less risky than an application-code change, but it can still alter which tool gets called, how a request is interpreted, or what the agent considers a successful result.

That change should be reviewable.

Keeping the definition in source control gives us history, peer review, and a connection between the change and the reason for it. Creating a new version gives us something specific to test. Promoting a tested version instead of automatically routing traffic to the newest one gives us a release boundary. Preserving previous versions gives us a rollback path.

Microsoft is also clear about the limits of the example pipeline. A successful deployment check does not prove that the agent used the expected version or produced the right answer. Another workflow can deploy while a test is running. The team still needs to capture the candidate version, pin production, run meaningful regression tests, and decide who is allowed to promote it.

Those aren't AI-specific problems. They are delivery and change-management problems showing up in an AI system.

Collectively, I think we need to treat all types of automation, from simple scripts through complex processes, with the same rigor we would bring to a multi-tiered application. The amount of process should match the risk, but calling something an agent shouldn't exempt it from the practices we already know how to use.

## Evaluation needs to follow the work

OpenAI's recent explanation of [how it measures alignment](https://openai.com/index/how-we-measure-alignment/) describes three complementary approaches: testing known risks with static evaluations, observing behavior in production-like environments, and using agents to search for failures adversarially.

The important part for me is that no single evaluation is presented as enough.

Static tests are repeatable, but they only cover situations we thought to include. Production observations show what happens in a more realistic setting, but they can be harder to interpret and may expose problems after a system is already in use. Adversarial agents can find behavior people didn't anticipate, but they also need a defined environment, tools, scoring, and review.

That lines up with the way I think agent delivery needs to work.

A pipeline can test whether an agent responds. A regression suite can test representative tasks. Tracing can show which tools it called and what happened along the way. An independent evaluator can look for outcomes the original test missed. Human review can resolve cases where the evidence is ambiguous or the impact is high.

None of those should be confused with proof that the agent will always behave correctly.

The goal is to collect enough evidence to make a release decision, then continue collecting evidence after the release. When the model, prompt, tool, or policy changes, we should be able to connect the observed behavior back to a specific version.

An agent that reports success is not the same as an agent that completed the task correctly.

## This is the direction I see for llamarc42

These changes look a lot like the direction we're taking with [llamarc42](https://github.com/llamarc42).

The model shouldn't own the project intent. The agent shouldn't decide which constraints still matter. A conversation shouldn't be the only place where the requirements, architectural decisions, permissions, and acceptance criteria exist.

That information belongs to the project.

Llamarc42 is meant to keep that engineering intent outside the temporary agent session, where it can be reviewed, versioned, and used by different tools over time. An agent can receive the context relevant to the work without receiving every conversation the project has ever had. It can receive a bounded capability without receiving the underlying secret. It can produce evidence that can be checked against project-owned acceptance criteria.

This matters even more as models become easier to swap.

If Mistral, Ollama, Microsoft, and others keep making the model and runtime layers more portable, then I don't want the project's operating rules locked inside one of those layers. I want to be able to change the model or harness without rediscovering what the system is supposed to do and what it is not allowed to do.

Portability without stable intent only makes it easier to move the uncertainty around.

## More control means more responsibility

The common thread this week isn't that everyone should run a local model or move every agent into a deployment pipeline tomorrow.

It is that we have more choices about where models run, what they can do, and how agents move from an experiment into a working system.

That is good. It also moves more of the engineering responsibility back to us.

We need to know which version is running. We need to control which capabilities it can use. We need to keep secrets outside the agent's context. We need tests that look at the outcome, not only whether the process returned successfully. We need evidence we can review and a version we can roll back to.

The model can be smaller, faster, local, or hosted. The surrounding obligations don't go away.

Owning the agent means owning the system around it.
