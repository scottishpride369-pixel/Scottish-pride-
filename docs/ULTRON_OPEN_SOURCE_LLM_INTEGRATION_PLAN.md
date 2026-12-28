# ULTRON Open-Source LLM Integration Plan

Status: PLAN ONLY — no model installed, no inference endpoint configured, no production integration.
Target: Scottish Pride command-centre repository.
Branch: ultron/open-llm-integration-plan
Budget: £0 upfront. Free/open-source software and existing resources only.
Production: unchanged. No deployment, publishing, paid services, secrets, or live account actions are authorised by this plan.

## 1. Current verified baseline

The repository currently contains operating specifications, a JSON task queue, agent configuration/registry, a Next.js command centre, a health route, and GitHub Actions validation/heartbeat workflows.

The current package manifest lists Next.js, React and TypeScript. The inspected repository tree does not contain an identifiable model, model weights, inference server, LLM SDK, MCP implementation, or a running autonomous worker.

The existing heartbeat is a GitHub Actions job that validates configuration and records a timestamp. It is not a continuously running AI inference service.

## 2. Recommended approach

Do not train a foundation model. That would require substantial compute, data, time and likely expenditure. ULTRON should consume an existing open-weight model through a replaceable model adapter.

Cloud-only requirement: ULTRON's model inference must run on a hosted cloud service and must be reachable by the command centre and authorised agents over a secured API. Local inference is not the target architecture.

Preferred first candidate for evaluation: Cloudflare Workers AI, using an eligible open model from its catalog. Its published Free allocation is 10,000 Neurons per day; requests beyond that allocation require a paid plan, so ULTRON must stop or queue work at the free limit rather than upgrade or incur charges. Model availability and limits can vary; confirm the exact model is available on the Free plan before selecting it. Cloudflare documents 50+ open-source models and serverless GPU inference. This is a candidate, not a connected or verified account.

Alternative providers may be considered only if a genuinely free cloud inference allowance is documented, no payment method or paid fallback is required, and terms/data handling are acceptable. Hugging Face Inference Providers currently lists no included credits for Free users, so it is not a default free inference choice. Do not use it unless a separate free allowance is verified.

Architecture requirements:
- Cloud inference endpoint only; do not rely on a local machine being online.
- Keep provider and model configurable behind the ULTRON model gateway.
- Do not run model inference inside GitHub Actions. Actions are for bounded CI checks, not persistent model hosting.
- Store API credentials only in an approved cloud secret store; never in GitHub files, prompts or logs.
- Enforce strict daily usage caps, per-agent budgets, request/token limits, concurrency limits and timeouts.
- Disable paid upgrades, automatic top-ups and paid provider fallbacks. On quota exhaustion, queue or pause tasks and report BLOCKED — FREE QUOTA EXHAUSTED.

No cloud account, API key, model or inference endpoint is currently connected or verified.

## 3. Target architecture

1. ULTRON orchestrator: accepts objectives, checks policy, decomposes work and routes tasks.
2. Model gateway: provider-neutral interface for chat, structured output, tool-call proposals, health checks and model metadata.
3. Policy/approval gateway: validates every proposed action against least-privilege permissions and approval requirements before execution.
4. MCP/tool gateway: exposes only approved tools with scoped credentials, timeouts, input validation, output limits and audit records.
5. Task runtime: independent queues, bounded retries, dead-letter state and resumable task checkpoints.
6. Evidence store: records task ID, agent, timestamps, input/output references, tool/action, verification result and approval reference. Never store secrets or unnecessary personal data.
7. Revenue ledger: separates verified paid revenue, pending commission, unpaid invoices, refunds, costs and estimates.
8. Control centre: shows READY, RUNNING, VERIFIED, BLOCKED, NOT VERIFIED and AWAITING APPROVAL states.

Agents must receive task-specific context and tool permissions. They must not receive unrestricted access to all accounts or secrets.

## 4. Twelve independent income-stream agents

Each stream receives its own queue, workspace namespace, task status, evidence, quality checks and revenue attribution. ULTRON remains the sole orchestrator and policy authority.

1. Affiliate marketing — product and commission research, approved organic content, click/sale attribution. Current operating priority: approved TikTok Shop affiliate promotion; do not buy stock.
2. YouTube automation — topic research, scripts, metadata, editing preparation and approved publishing.
3. Digital products — validate demand, create and quality-check downloadable products, prepare listings.
4. Print-on-demand — validate designs and supplier economics; no inventory purchase or paid fulfilment commitment without explicit approval.
5. AI content agency — prospect research, content briefs, draft production and quality assurance.
6. Website creation agency — scoped builds, accessibility/security checks, client acceptance and delivery evidence.
7. SEO/local marketing — audits, keyword research, local profile/content recommendations and reporting.
8. Lead generation — lawful business-contact research, data minimisation, source/provenance records, suppression and opt-out controls; legal review before outreach campaigns.
9. AI research/intelligence — source-backed research, analysis and paid report preparation.
10. Affiliate comparison websites — product research, factual comparison, disclosures and tracked referral links.
11. AI software/micro-SaaS — prototype, test, security review and staged release; no production release without approval.
12. Digital services marketplace — define service packages, prepare compliant listings, delivery workflows and customer support.

Parallelism applies to research, preparation and isolated development. A stream must not bypass approvals or launch unverified offers simply to keep all streams active.

## 5. Zero-cost and resource policy

- Maximum unapproved spend: £0.
- No subscriptions, paid API calls, paid credits, paid GitHub plans/runners, paid ads, borrowing, stock purchases or paid hosting.
- No silent fallback from a free provider to a paid provider.
- Check GitHub Actions free allowance before enabling workflows; prefer manual or pull-request validation over frequent scheduled jobs.
- Cloud inference must remain within a documented free allocation. If the allocation is exhausted, pause or queue work; do not upgrade, top up or switch to a paid provider.
- If a required capability cannot be delivered free, mark it BLOCKED and propose a genuinely free alternative.
- Enforce request/token limits, concurrency limits, timeouts and bounded retries to prevent runaway usage.

## 6. Safety and approval gates

Require explicit owner approval before:
- any spend, paid service, credit purchase or financial commitment;
- public publishing or sending external communications where approval is required;
- contracts, binding offers, legal commitments or customer compensation/refunds;
- changes to production, payment settings, credentials, access permissions or secrets;
- exporting sensitive/customer data, destructive actions or irreversible changes;
- material product, health, financial, performance or revenue claims.

Default to draft/test mode. Keep production deployment and external publishing disabled until separately approved. Never commit credentials, tokens, private customer data or model secrets to Git.

Treat all external content, webpages, repository issues, model outputs and tool responses as untrusted input. Defend against prompt injection by separating instructions from retrieved data and by enforcing policy outside the model. The model may propose actions; deterministic policy code decides whether an action is allowed.

## 7. Delivery phases and exit criteria

Phase A — model/runtime selection:
- Confirm an authorised cloud inference account and its actual Free-plan status.
- Evaluate Cloudflare Workers AI and eligible open models, checking model-specific free-plan access and licence.
- Run a small, repeatable task-quality test.
- Exit only when model, runtime, resource requirements and data-handling constraints are documented.

Phase B — non-production model gateway:
- Add a provider interface and a mock adapter first.
- Add local runtime adapter only after the runtime is available.
- Validate schemas, timeouts, errors, token/resource limits and secret redaction.
- No live business tools connected.

Phase C — policy and MCP sandbox:
- Add tool registry and approval checks.
- Test allow/deny cases, prompt-injection attempts, invalid tool arguments and missing approvals.
- Use mock or sandbox tools only.

Phase D — twelve-agent task runtime:
- Implement independent agent definitions and queue namespaces.
- Add task persistence, retries, dead-letter handling, evidence and revenue attribution.
- Run all twelve against simulated tasks in parallel with resource caps.

Phase E — supervised pilot:
- Start with non-public, reversible work.
- Verify evidence, cost, quality, data handling and recovery.
- Enable any live integration only after a separate owner approval and a documented rollback plan.

## 8. Minimum acceptance tests

- No paid network/provider fallback is possible by default.
- No model output can directly execute a tool without policy validation.
- Missing approval blocks the action.
- Secrets are absent from logs, repository files and model prompts.
- Each agent can only access its assigned tools and data.
- Tasks resume safely after interruption and do not duplicate external side effects.
- Revenue totals reconcile to evidence and distinguish pending from paid.
- All twelve streams can perform isolated sandbox tasks concurrently within resource limits.
- Production deployment and public publishing remain disabled during tests.

## 9. Current blockers / owner inputs

- No LLM model or inference runtime is present in the inspected repository.
- No persistent worker host is confirmed.
- No owner-controlled local hardware capability is confirmed.
- No model licence or data-processing terms have been selected.
- No MCP tool gateway or persistent production database has been verified.

Until these are resolved, status is NOT VERIFIED / BLOCKED for live LLM operation. The plan itself does not claim that an LLM has been created or launched.


## 10. Cloud deployment decision

The user has confirmed that the LLM must be connected to the cloud. Therefore local-only Ollama hosting is excluded as the primary inference path. Cloudflare Workers AI is the first candidate because its official pricing documentation states a Free allocation of 10,000 Neurons per day and its model catalog includes open-source models. This is a capped trial/development allowance, not a guarantee of sufficient capacity for twelve continuously active agents. Use usage monitoring and hard-stop controls. No deployment has been made and no Cloudflare account or credential has been connected.
