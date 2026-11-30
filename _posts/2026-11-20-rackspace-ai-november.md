---
title: "November 2026: AI Reliability Extends Beyond the Model"
date: 2026-11-20
description: "November's Rackspace AI Runbook highlights the need to manage third-party credentials, model and API compatibility, unattended agent execution, and the dependencies behind enterprise AI."
series: rax-ai-summary
tags:
  - "Rackspace AI Summary"
---

November's editions of the Rackspace AI Runbook brought a familiar engineering problem into sharper focus: a system can fail even when its core component is working exactly as intended.

In August, the concern was establishing trust in the environment around AI. September raised questions about verifying model behavior, and October brought the operational responsibility of governance into focus.

November adds another dimension. **The reliability of an AI system depends on the reliability of everything it depends on.**

## The security boundary extends beyond our infrastructure

[Issue 7](https://go.rackspace.com/rackspace-ai-runbook/volume-1/issue-7) covered credential exposures at developer platforms including Railway and Northflank. [Issue 8](https://go.rackspace.com/rackspace-ai-runbook) examined the Fireworks AI breach, which affected information associated with Notion, Cursor, and Uber despite Fireworks' stated default of not retaining customer data in its inference products.

That distinction is important. A model provider's inference retention policy doesn't necessarily describe what happens to information supplied through its other services.

Consider a development team that uses an AI provider for inference, evaluation, fine-tuning, and troubleshooting. Even if inference requests aren't retained, the organization might have separately shared test datasets, diagnostic traces, or credentials.

From an engineering perspective, I'd want to know where each of those assets lives, who can access it, and how we can revoke access without taking the entire application offline.

A useful starting point is to maintain a dependency inventory that includes credentials, their owners, permissions, expiration or rotation policies, and associated third parties. Where supported, short-lived identities and narrowly scoped access should be preferred over long-lived shared secrets.

## The model is only one of our software dependencies

The early November Runbook reported that OpenAI retired older model identifiers and introduced GPT-6.1 Terra. It also described Anthropic's API version `2026-10-21`, which rejects `temperature`, `top_p`, and `top_k`; newer major SDK releases adopt that version by default.

An application can continue targeting the same model and still stop working after a dependency upgrade.

This is particularly relevant to teams building AI applications on .NET or other established software platforms. A package update, change to an API version, or alteration of a request schema deserves the same scrutiny as a model migration.

I'd treat the complete AI integration as a versioned contract: the model identifier, SDK version, API version, supported request parameters, tool definitions, expected output schema, and behavioral acceptance tests.

The goal isn't to prevent change. It's to make change deliberate, testable, and reversible wherever possible.

## A failed job doesn't always generate an error

The November 20 edition described a Microsoft 365 outage that also affected Anthropic's connector, along with separate Anthropic incidents that left some scheduled tasks delayed or skipped. OpenAI also reported API disruption that month.

This might be the most consequential operational lesson in November's coverage.

When a developer runs an interactive request and it fails, someone is generally present to notice. When an agent is responsible for a scheduled workflow, there may be nobody watching at the moment the work should happen.

Monitoring errors alone won't tell us that a job never started.

For unattended workflows, I would establish an expected execution record before the scheduled run begins. The application should record whether the work started, whether it completed, and whether its output satisfied the acceptance criteria. An independent monitor should detect overdue work even if the execution platform never reports a failure.

Retries need to be designed carefully as well. If an agent submits a transaction or makes a change to infrastructure, repeating the entire workflow may create duplicate side effects. Idempotency keys, checkpoints, and reconciliation become essential parts of the architecture.

**A successful API response is not the same thing as a successfully completed business process.**

## Model economics are becoming workload economics

Rackspace also reported in Issue 8 that GPT-6.2 Astra and Claude Fable 5.2 had converged on headline rates of $8 per million input tokens and $40 per million output tokens. Their caching arrangements and access conditions differ.

Equal published token prices do not imply equal costs for a real application. The number of requests, repeated context, tool calls, failed attempts, validation, and human intervention all influence the cost of completing a task.

I'd measure the cost per accepted result alongside latency and reliability. For example, a lower-cost model could handle routine classification while a more capable model handles ambiguous cases, provided that escalation is controlled by explicit rules and the outputs are independently evaluated.

Open-weight models introduce another option, but not an escape from these responsibilities. Issue 7 discussed downloadable Mistral Large 4 weights alongside limited access to Google's Gemini 4 Carbon. Hosting a model ourselves means assuming responsibility for serving capacity, upgrades, security, and license compliance.

## Governance needs to be built into the control plane

November's second edition also covered new U.S. restrictions on certain remote advanced-computing arrangements, a California lawsuit against OpenAI concerning alleged inadequacies in agent safeguards, and Microsoft's announced expansion of Agent 365 spending and usage controls. The allegations in the lawsuit are not judicial findings.

What connects these developments is the growing importance of knowing what an AI workload is authorized to do, where it can operate, and what evidence exists when something goes wrong.

An agent should not be responsible for deciding the limits of its own authority. Those limits belong in identity, policy, infrastructure, and application controls that can be inspected and enforced independently of the model.

## The engineering takeaway

If I were reviewing an enterprise AI platform after reading November's Runbook, I'd ask five questions:

- Can we identify every third-party service that holds our credentials or data?
- Can we reproduce the versions and configuration used by a production AI workload?
- Will we know if a scheduled agent never runs or produces an invalid result?
- Do we know what it costs to produce an accepted result, rather than just a model response?
- Can we demonstrate that agent permissions and operating constraints are enforced outside the model?

These are not exclusively AI problems. They're familiar concerns from software development, platform engineering, and production operations.

AI changes the capabilities of the systems we build. It doesn't change our responsibility for the systems we operate.

## Sources

- [Rackspace AI Runbook, Volume 1, Issue 7 — November 6, 2026](https://go.rackspace.com/rackspace-ai-runbook/volume-1/issue-7), covering October 21–November 3.
- [Rackspace AI Runbook, Volume 1, Issue 8 — November 20, 2026](https://go.rackspace.com/rackspace-ai-runbook), covering November 3–17.

*Both issues were verified using their displayed issue numbers and dates in the Runbook archive. Issue 8 was accessible from the main publication page, but the separate `/volume-1/issue-8` URL could not be verified. The main page may display a newer issue in the future. This recap covers the November editions as published, including developments from late October reported in Issue 7; provider statements and legal allegations are attributed through Rackspace's reporting, not presented as independently verified findings.*
