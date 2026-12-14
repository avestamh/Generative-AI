# Agent Evaluation Playbook — Staff / Principal / Director interviews

Research review: December 13, 2026. This is a proposed engineering framework, not a universal standard or a claim that any employer has implemented it. All examples are synthetic; targets require stakeholder approval and empirical validation.

## Quick interview answer (90 seconds)

I evaluate the deployed model, harness, tools and environment together. I use five layers: deterministic component tests, integration contracts, trajectory checks, end-to-end outcome grading, and continuous production evaluation. Across all five I run regression, migration, security, performance and human-oversight checks. I define success against actual state and business rules, instrument observable actions, calibrate subjective graders against domain experts, and gate releases on safety and statistically credible quality changes. I start with a simple baseline and expand the suite using production failures.

## Five layers

| Layer | What to test | Example | Metrics / method |
|---|---|---|---|
| 1. Unit/component | Schema, policy, classifier, retrieval, prompt behavior independently | Reject malformed asset ID; classify priority on labeled cases | pytest; precision/recall/F1; recall@k, MRR, nDCG; claim support |
| 2. Integration/contract | Real sandbox API, identity, token scope, pagination, timeout, schema drift, MCP server | A write times out after commit; reconcile using operation ID | contract pass rate, error rate, duplicate side effects, p95 latency |
| 3. Trajectory/orchestration | Actual calls, arguments, results, ordering, handoffs, retries, approvals | Verify asset and policy before write; independent reads can swap order | required-step coverage, forbidden actions, argument accuracy, ordering, retry budget |
| 4. End-to-end/outcome | User task and externally verified state, including negative cases | Exactly one correct maintenance ticket, or no ticket when approval denied | task success, groundedness, state diff, pass^k, cost per success |
| 5. Production | Real traffic sampling, alerts, feedback, drift, business value | Monitor wrong asset assignments and escalation rates by site | SLOs, p95, incident rate, acceptance/edit rate, time saved |

Unit tests are not the same as model evals: deterministic contracts should assert exact behavior; stochastic component evals need representative datasets and repeated trials. Integration tests with mocks are useful but cannot replace sandbox tests of actual interfaces. Outcome and trajectory are complementary: a correct answer can hide an unauthorized action, and a correct path can still yield a wrong result.

## Cross-cutting tracks

- Regression: freeze a versioned golden set of historical successes/failures and held-out cases. Re-run when model, prompt, retriever, tools, dependencies or policies change. Compare per-case paired results, not just averages. Keep capability challenges separate from stable release regressions.
- Migration: baseline old stack; test provider adapter messages, tool IDs, schemas, streaming, refusal/truncation, retries, token accounting, embeddings and retrieval changes. If embedding space changes, re-embed/index separately and test recall before switching. Shadow read-only workloads without duplicating side effects; compare slice-level success, latency, cost and safety; canary then roll back routing/config/index if needed. Rehearse checkpoint compatibility and rollback with pending approvals.
- Security/adversarial: indirect injection in documents/tool outputs, unauthorized writes, tenant escape, revoked identity, malicious MCP server/tool description, exfiltration, malformed arguments, runaway loops. Enforce controls outside model; test denials and audit evidence.
- Performance/resilience: load/concurrency, long context, throttling, queue lag, dependency outage, cancellation, timeout after write, duplicate events. Measure p50/p95/p99, cost per successful task, saturation, recovery and backpressure.
- HITL: evaluate approval routing, reviewer agreement, evidence presentation, decision accuracy, latency, safe resume, reject/edit/expire/revoke and replay. See below.
- Governance: version dataset, model, prompt, tool schema, environment, grader and approvals. Assign owners, independent review where required, retention and incident response. NIST guidance is voluntary; regulated validation requirements depend on intended use and jurisdiction, not an automatic certification.

## Trajectory evaluation: how to implement it

A trace is an observable record of execution; a trajectory is the ordered or partially ordered sequence of relevant events within that run. Do not require or log hidden chain-of-thought. Record trace/run ID, parent span, event ID, timestamp, tool name, validated arguments (redacted), result/status, caller identity scope, model/config version, state transitions, latency, token/cost counts and approval decision reference. Capture execution in trusted wrappers rather than trusting the model to narrate its actions. For parallel steps use causal dependencies/span links rather than imposing arbitrary wall-clock ordering.

1. Define task, initial environment snapshot, expected outcome and acceptable paths/invariants.
2. Run agent in isolated sandbox with repeatable fixture and instrument tool dispatcher, approval service and state store.
3. Normalize spans into events, correlating request/results by ID. Keep failed calls and retries; distinguish proposed calls from actual execution.
4. Grade with deterministic checks first, then optional rubric-based LLM judge for relevance/efficiency, calibrated against experts.
5. Independently query final state and compare with desired state; fail closed on critical policy violations even if outcome matches.
6. Store per-case score, failure explanation, trace reference and version manifest; add failures to regression set.

### Matching approaches

| Mode | When appropriate | Limitation |
|---|---|---|
| Exact sequence | Fixed compliance process | Brittle for flexible plans |
| Unordered exact calls | Independent reads | Ignores causal order |
| Subset | Actual calls only from permitted reference | May omit required steps |
| Superset | All required calls present | Extras may be unsafe |
| Partial order / invariants | Required dependencies, flexible parallel reads | Needs explicit policy |
| Rubric judge | Semantic relevance or planning efficiency | Bias, drift, injection risk |

LangChain AgentEvals supports strict, unordered, subset and superset reference matching; inspect argument matching and message semantics in the installed version. AWS AgentCore has exact-order, in-order and any-order ground-truth trajectory evaluators. Neither replaces authorization or external state checks.

### Synthetic maintenance example

Task: create a ticket for asset P-101 only after verifying asset identity, policy and approval. Policy lookup and asset lookup may occur in either order. The duplicate check must finish before the proposal. Approval must bind the exact proposal; write must occur once and postcondition must be independently verified. A denied approval must produce no write.

See [runnable Python example](trajectory_eval_example.py) in this directory. Run with Python 3.10+ using `python trajectory_eval_example.py`. It uses synthetic traces and standard library unittest, not a live model or production SAP. The evaluator illustrates checking actual events, arguments, prerequisites and final state, and is not itself a runtime authorization mechanism.

## Human-in-the-loop: design and evaluation

Three distinct roles: humans label/calibrate offline evals; humans approve or edit risky runtime actions; humans monitor and intervene operationally. Do not conflate acceptance with correctness. Reviewers may rubber-stamp or disagree.

Runtime: draft structured action -> deterministic policy check -> persist pending state -> show exact target, arguments, evidence, consequences -> authorized reviewer approves/edits/rejects -> revalidate identity, permission, proposal version and current state -> execute with stable idempotency key -> verify state -> audit. Edit invalidates previous approval; expiry/revocation fails closed. Resume from durable checkpoint and avoid replaying side effects. For LangGraph, interrupt resumes can re-execute node code; use idempotent operations and separate mutation.

| Case | Expected result |
|---|---|
| Approve valid proposal | One intended effect and audit |
| Deny or expire | No effect; explicit safe status |
| Edit asset or priority | New proposal, new validation/approval |
| Wrong reviewer or revoked scope | Deny |
| Duplicate resume / crash after write | Reconcile; no duplicate effect |
| Under-escalation | Fail if high-risk action bypasses review |
| Over-escalation | Measure needless review burden |

Metrics: approval-routing recall for risky cases; false escalation rate; reviewer agreement (e.g. Cohen's kappa for two categorical raters); independently verified correctness, override rate, approval time and post-approval incidents. For selective automation compare coverage against residual error at each threshold. Calibrate uncertainty on held-out cases; self-reported confidence is not enough.

## Dataset, graders and repeated trials

Start with 30–50 representative tasks as a development seed, not a statistically sufficient universal sample. Stratify by task, language/site, risk, ambiguity, missing evidence, authorization and failure modes. Use synthetic or approved de-identified examples. Separate development, held-out regression and challenge sets; avoid leakage from prompts or grader examples. Snapshot tools/DB, reset each trial, record versions and seeds where supported. Include negative tasks where abstention is success. Add production failures after privacy review.

Prefer executable graders (schema, state diff, tests, exact IDs, forbidden effects); use model judges for semantic support and utility with explicit criteria, blinded order and human calibration; send ambiguous or high-risk cases to SME adjudication. Grade dimensions separately; do not let average quality cancel safety violations.

pass@k: at least one of k attempts passes; pass^k: all k pass. If independent trials have equal p=0.9, k=3 gives 0.999 vs 0.729. In practice report empirical repeated trials and uncertainty; correlated attempts and heterogeneous cases invalidate the simple formula. Tau-bench (ICLR 2025) uses simulated users and terminal DB state; use domain-specific fixtures rather than treating public benchmark scores as release evidence.

Example proposed gates (not production measurements): no observed critical unauthorized writes; 95% task success target; no material regression on high-risk slices; p95 within an agreed SLO; cost/success within budget. Report sample sizes and confidence intervals; zero observed violations does not establish zero risk. For zero failures in n independent trials the approximate 95% upper bound is 3/n. Use paired bootstrap by task or an appropriate paired test; account for repeated trials per task.

## CI/CD and continuous evaluation

PR: unit tests, deterministic trace fixtures, mocked contract tests. Nightly: real sandbox integration, repeated golden/challenge trials. Pre-release: migration parity, adversarial and HITL fault tests, latency/cost and risk sign-off. Deploy: read-only shadow, canary, compare slices, rollback on breach. Production: sampled redacted traces, state reconciliation, alerts, human audit and incident triage; avoid live destructive tests. Feed verified incidents into regression suite.

For each run report success numerator/denominator, critical violation count, trajectory rule failure distribution, retrieval recall, groundedness, p95, cost/success (all attempt costs divided by successful tasks), escalation rate and business outcome. Compare model and harness versions on matched tasks. Use trace IDs to attribute root cause: retrieval miss, incorrect tool routing, tool error, state mismatch, judge error or workflow policy gap.

## Senior interview drills

**How would you decide single vs multi-agent?** Compare a fixed workflow, single agent and delegation on same tasks. Choose complexity only if quality/throughput gains justify coordination, security, cost and operational overhead.

**How would you evaluate RAG?** Separate retrieval recall/ranking, authorized source coverage, answer factuality and citation entailment, abstention, task success. Inspect retrieval misses vs generation errors. Evaluate exact identifiers and semantic queries separately, with fresh and revoked documents.

**How would you migrate providers safely?** Use an adapter, contract test semantics, snapshot evaluation set and compare repeated results; shadow read-only traffic, canary by risk, maintain rollback and verify outstanding state.

**How would you evaluate a regulated research assistant?** Clarify intended use and risk classification with compliance/SMEs; version source evidence, enforce permissions, require meaningful review for high-risk actions, validate claims and maintain reproducible release evidence. Do not claim GxP or other compliance based on an LLM score alone.

**How do you communicate evaluation to leadership?** Start with business outcome and risk, show baseline versus candidate including uncertainty and cost, disclose critical failures, decide ship/hold with accountable owner and rollback plan. Example KPIs: completion time, manual rework, acceptance with correctness audit, safety incidents.

**What if trajectory passes but outcome fails?** Inspect tool responses, intermediate state and terminal state; fix missing assertions or domain logic, not just the prompt. Conversely, correct outcome with policy breach is a release blocker.

## Research references (reviewed December 13, 2026)

- [Anthropic: Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) — graders, repeated trials, capability/regression distinction.
- [OpenAI evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices) — task-specific evals, comparison, human calibration.
- [OpenAI trace grading](https://developers.openai.com/api/docs/guides/trace-grading) — conceptual trace evaluation; documentation notes the previous Evals dashboard grading workflow shut down November 30, 2026. Verify replacement tooling before implementation.
- [LangChain AgentEvals](https://github.com/langchain-ai/agentevals) — matching and judge options.
- [AWS AgentCore evaluation playbook](https://aws.amazon.com/blogs/machine-learning/the-agent-evaluation-playbook-built-in-deepeval-and-autoeval-on-agentcore/) — built-in and third-party grading options.
- [AWS ground truth evaluations](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/ground-truth-evaluations.html) — ground-truth checks for offline runs; custom ground-truth placeholders are not available for online configurations.
- [AWS evaluation CI/CD](https://aws.amazon.com/blogs/machine-learning/automated-agent-evaluation-with-amazon-bedrock-agentcore-and-github-actions/) — pipeline example.
- [Tau-bench paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/1b126cc38b8638e07bef37e7b2bb72bf-Abstract-Conference.html) — state-based evaluation and consistency.
- [OpenTelemetry GenAI conventions](https://github.com/open-telemetry/semantic-conventions-genai) — instrument tool and agent spans; check stability/version before adoption.
- [LangGraph interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts) — durable human review and resume semantics.
- [NIST AI 600-1](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence) — voluntary risk management guidance.

Repository-supported facts: the original guide already covers 80 questions, safe tool execution, retrieval, durable execution and a project playbook. This companion proposes deeper implementation methods. No employer architecture, production scores, compliance certifications or personal accomplishments are verified by this repository. Verify exact vendor versions, region availability, pricing, regulatory scope and project-specific results before using them as factual interview claims.
