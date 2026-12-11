---
layout: single
title: "AI Week In Review: The Context Should Outlive the Agent"
date: 2026-12-11 10:00:00 -0600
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

This week, I kept seeing the same problem from different directions.

We keep adding more around the model: larger system prompts, more tools, subagents, memory systems, asynchronous work, and observability. Some of that makes agents more capable. Some of it only makes them more expensive or harder to understand.

The difference seems to come down to whether the added context has a clear job.

Research on coding-agent harnesses found that extra machinery can substantially increase cost without improving success. Hugging Face released a benchmark for testing whether agent memory can retrieve the right answer from real coding sessions. Anthropic added asynchronous tools so Claude can continue working while another operation runs. Grafana released specialized models for observability and for judging whether agents completed the task they were given.

Those aren't separate concerns. They're all parts of the same engineering question.

How do we give an agent the context it needs without turning the context itself into an unbounded, expensive, and unreviewable system?

## More context is not automatically better context

The [HarnessTax paper](https://arxiv.org/abs/2612.05657) compared eight models across Claude Code, Codex, and Pi on four coding benchmarks. The researchers held the model and task constant so they could look at what the harness changed.

Their main finding is uncomfortable in a useful way.

For a fixed model, the harness often had a much larger effect on cost than on success. In one comparison, Claude Code cost 2.1 times as much as Pi on Terminal-Bench 4.0 without a statistically detectable difference in success. In another experiment, enabling subagents in Codex tripled the cost on Terminal-Bench 2.0 without improving the success rate.

This is a preprint, and benchmark results are not universal product rankings. The paper is still useful because it traces where the extra cost came from.

The harness sends instructions, tool definitions, and accumulated context with model calls. Some of those tools are never used, but their descriptions are still carried through the session. Tool results and model responses remain in context until compaction, so long-running work can keep paying for earlier information over and over again.

That doesn't mean the harness is unimportant. It means every part of the harness should earn its place.

A tool definition should help the model perform a task it couldn't perform otherwise. A subagent should contribute something more than another copy of the conversation. A memory entry should make relevant information easier to find. If a component raises cost, latency, or risk without improving an outcome the project cares about, it is probably complexity we don't need.

I would treat the harness the same way I treat application architecture. Every abstraction has a carrying cost. The fact that a model can consume more context doesn't make all context valuable.

## Memory needs a retrieval test

Agent memory is usually described in terms of how much it can keep. I think the better question is whether it can find the right thing later.

Hugging Face's new [recall-eval](https://huggingface.co/blog/recall-eval) benchmark is aimed at that distinction. It contains 676 questions across six datasets built from coding-agent sessions and programming conversations in English, Chinese, and Portuguese. Several of the datasets come from real Claude Code, Codex, Pi, Cursor, and OpenCode transcripts.

That matters because a coding session doesn't look like a normal chat history. It contains tool calls, command output, file changes, errors, and decisions spread across many messages. A memory system has to recover the useful engineering fact without simply returning a large piece of transcript and asking the model to work it out again.

I also like that the questions are designed not to give away the answer. A retrieval system shouldn't receive most of the relevant detail in the query and then get credit for matching the same words in the history.

This is where project-owned context becomes important.

Conversation history can tell an agent what happened. It may not tell the agent which parts should remain authoritative. A temporary workaround, an abandoned approach, and a final architectural decision can all appear in the same transcript. Remembering all three is not the same as knowing which one governs the project now.

I want memory to help find evidence. I want the project to identify the decisions, requirements, and constraints that should survive after the session ends.

The evaluation should check both. Can the memory system retrieve the relevant history? Can the agent distinguish that history from the current engineering intent?

## Asynchronous work makes state part of the contract

Anthropic's [asynchronous tools](https://claude.com/changelog/async-tools-keep-claude-working) let an application tell Claude that a tool is still running and deliver the final result later. Claude can continue with other work or use a wait tool when it has nothing else to do.

That is useful for deployments, builds, data processing, and other operations that don't finish inside one tool call. It also turns waiting into an explicit part of the agent protocol.

Once the work becomes asynchronous, the system needs to answer more questions.

Which operation is still running? What state did the agent assume when it started? Can the result arrive after the session has changed? What happens if the tool completes twice, times out, or returns after the task was cancelled? Does the resumed agent still have the same permissions?

These are distributed-systems questions, not prompt-writing questions.

I don't want a long-running agent to depend on conversational memory alone. The operation needs a durable identifier, a known state, bounded retries, an idempotency strategy, and an audit record that connects the result to the request that created it. The agent should be able to resume from evidence rather than reconstructing state from whatever remains in the context window.

Secret handling belongs in that design too. An agent may need the capability to start a deployment or query a protected service, but it doesn't need the underlying credential copied into its prompt or saved into its memory.

The execution environment should resolve the secret at the point of use, enforce the policy, and return only the result the agent is allowed to see. The agent gets access to the capability it needs without knowing the secret itself.

That is the same approach I would expect in a multi-tiered application, and it should apply to automation from a small script through a long-running multi-agent workflow.

## Observability has to include whether the work was right

Grafana's [O11y-1 Flash](https://grafana.com/blog/introducing-grafana-o11y-1-flash/) is an open-weight model fine-tuned for observability work such as finding data sources, writing queries, building dashboards, and investigating incidents.

Grafana also released Gavel-1, a family of decision models intended to read agent conversations and judge whether the agent did what the user asked.

I find the pairing more interesting than either model by itself.

Traditional observability can tell me that a request finished, how long it took, and whether the process returned an error. An agent can return successfully and still do the wrong thing. It can query the wrong service, misunderstand the evidence, create a plausible dashboard, and report completion without producing the result I actually asked for.

That means agent observability needs operational telemetry and outcome evaluation.

Grafana reports that O11y-1 Flash completed 52 of 64 tasks correctly in all three attempts on its observability benchmark, compared with 41 of 64 for the highest-ranking result from the base model. Those are Grafana's results on a limited benchmark, and the company explicitly says the model can still generate incorrect queries or unsupported conclusions.

The important recommendation is in the surrounding system: use scoped credentials, inspect the queries, verify the output, and keep permissions and approval outside the model's judgment.

The same caution applies to a model judging another agent. A fast, inexpensive evaluator can help find sessions that deserve human attention. It should not become the only source of truth about whether the work was correct. The evaluator needs its own tests, versioning, thresholds, and an escalation path for uncertainty.

Observability should help us understand what happened. It shouldn't quietly redefine what acceptable means.

## The context should belong to the project

This week's stories line up directly with the role I see for [llamarc42](https://github.com/llamarc42).

The model can change. The harness can change. Memory tools can change. A tool call can outlive the session that started it. An evaluator can be replaced with a more specialized model. The project's engineering intent needs to remain stable across all of those changes.

Llamarc42 is meant to preserve that intent outside the agent: the requirements, architectural decisions, constraints, and acceptance criteria that define what the work is supposed to accomplish.

That gives the harness a way to decide which context matters. It gives memory a distinction between historical evidence and current authority. It gives an asynchronous workflow a durable description of the task and its boundaries. It gives observability and evaluation something project-owned to compare the result against.

This doesn't mean loading the entire project history into every prompt. The HarnessTax results are a good reminder that carrying more context can create cost without creating value.

The goal is selective context with clear authority.

An agent should receive the decisions relevant to the task, the capabilities it is allowed to use, and the evidence required to complete the work. It should not need every conversation the project has ever had, and it should not get to decide which project rules no longer apply.

## Context is an engineering asset

The industry is spending a lot of time on model intelligence, but this week was a reminder that the surrounding context has its own quality, cost, and lifecycle.

Context can be duplicated, stale, contradictory, expensive, or impossible to retrieve. It can contain secrets that never belonged there. It can preserve a useful decision or give an abandoned idea the appearance of authority.

That makes context something we need to design, test, version, secure, and observe.

The agent running today will not be the agent running a year from now. The harness will change, and so will the model. The project should not have to rediscover its own intent every time that happens.

The context worth keeping should outlive the agent that first used it.
