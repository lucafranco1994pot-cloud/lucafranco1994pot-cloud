# Luca Franco · ATLAS

**Software QA · AI Reliability · Security & Mathematical Research**

**Transitioning into Software QA, AI Reliability, Evaluation & Test Engineering.** Nuremberg, Germany · Part-time preferred · Remote possible.

I turn suspected failures into reproducible evidence using ATLAS, my AI-assisted verification workflow, testing the gap between what systems claim, what tests verify and what is actually true.

## Track record | Late Sep – 1 Dec 2026

- **47 public issues** · **20 organisations** · **15 closed as completed** — [all reports](https://github.com/search?q=author%3Alucafranco1994pot-cloud+is%3Aissue&type=issues&s=created&o=desc)
- **2 confirmed and fixed security findings** — **OpenAI & Gainium**, **26 Nov – 1 Dec**.
- **6 merged OpenAI PRs** with explicit recognition — **29 Nov – 1 Dec**, three calendar days.
- Mathematics: **Google DeepMind** correction merged; further work in formal-conjectures and SymPy.
- AI evaluation: **OpenAI, Epoch AI, Scale AI**.
- System reliability: **crewAI, LangGraph, Anthropic, CCXT, Gainium, ib_async, CPython**.

## Security — Confirmed & Fixed

- **OpenAI Agents SDK for JavaScript:** Reported **28 Nov**; fix and public acknowledgment by OpenAI Security confirmed **1 Dec 2026**. [Release 0.23.1](https://github.com/openai/openai-agents-js/releases/tag/%40openai/agents-core%400.23.1).
- **Gainium:** Incorrect Authorization (CWE-863), **Moderate severity**. Reported by **26 Nov**; confirmed, fixed in **1.134.13** and published **26 Nov 2026**. [Security advisory GHSA-p9v5-x3f5-cv3f](https://github.com/Gainium/main-app-sh/security/advisories/GHSA-p9v5-x3f5-cv3f).

Both responsibly disclosed through controlled, offline verification; counted separately from the 47 public issues.

## OpenAI Agents SDK — Recognition in 6 Merged Fixes

**29 Nov – 1 Dec 2026**

- [#6270](https://github.com/openai/openai-agents-python/issues/6270) → [#6271](https://github.com/openai/openai-agents-python/pull/6271) · **3 h 22 min, same day (30 Nov)**. Reported a soft-cancel test passing despite every buffered event being dropped. "for spotting the gap, demonstrating it by draining the queue, and proposing a regression test"
- [#6236](https://github.com/openai/openai-agents-python/issues/6236) → [#6276](https://github.com/openai/openai-agents-python/pull/6276) · **3 days (27–30 Nov)**. Reported an always-true test assertion. "for the assertion and mutation test"
- [#6072](https://github.com/openai/openai-agents-python/issues/6072) → [#6237](https://github.com/openai/openai-agents-python/pull/6237), [#6298](https://github.com/openai/openai-agents-python/pull/6298) · **12 days (18–30 Nov)**. Reported: "always approve" erased an earlier explicit rejection, so the rejected call ran after resume. "for the repro and for checking both runners with and without a JSON round trip" · "for the lost rejection report"
- [#5451](https://github.com/openai/openai-agents-python/issues/5451) → [#6258](https://github.com/openai/openai-agents-python/pull/6258) · Reproduced the bug and compared two candidate patches. "for reproducing the bug and comparing both patches"
- [#6007](https://github.com/openai/openai-agents-python/issues/6007) → [#6288](https://github.com/openai/openai-agents-python/pull/6288) · Compared fixes across the limited, unlimited and nested cases. "for comparing fixes across those cases"

Earlier: [#5567](https://github.com/openai/openai-agents-python/issues/5567) → [#5634](https://github.com/openai/openai-agents-python/pull/5634) · 3 days (6–9 Nov 2026). Reported a completed guardrail result missing from the run data.

Two reports exposed tests that still passed with deliberately broken behaviour. Maintainers repeated the checks before merging ([#6271](https://github.com/openai/openai-agents-python/pull/6271), [#6276](https://github.com/openai/openai-agents-python/pull/6276)).

## Mathematics & AI Evaluation

- **Google DeepMind — formal-conjectures:** [#8191](https://github.com/google-deepmind/formal-conjectures/issues/8191) → [#8225](https://github.com/google-deepmind/formal-conjectures/pull/8225). Counterexamples n = 14 and n = 286 to a formalised OEIS conjecture; reported **22 Nov**, correction merged **29 Nov 2026**. Lean proof by another contributor; not a first discovery (previously disproved by Epoch's OEIS Open benchmark).
- **Further mathematics:** DeepMind [#8196](https://github.com/google-deepmind/formal-conjectures/issues/8196), [#8198](https://github.com/google-deepmind/formal-conjectures/issues/8198) — numerical evidence, not proofs; Lean follow-up PRs [#8555](https://github.com/google-deepmind/formal-conjectures/pull/8555), [#8561](https://github.com/google-deepmind/formal-conjectures/pull/8561) by another contributor, open. SymPy [#31341](https://github.com/sympy/sympy/issues/31341).
- **AI evaluation & benchmarks:** OpenAI frontier-evals [#185](https://github.com/openai/frontier-evals/issues/185), [#186](https://github.com/openai/frontier-evals/issues/186) · Scale AI SWE-bench Pro [#135](https://github.com/scaleapi/SWE-bench_Pro-os/issues/135) · Epoch AI [#1](https://github.com/epoch-research/LeanOpenProblems-results/issues/1), [#2](https://github.com/epoch-research/LeanOpenProblems-results/issues/2) — accepted solutions that prove a different statement than the task.

## Agent & System Reliability

- **crewAI:** [#9799](https://github.com/crewAIInc/crewAI/issues/9799), [#9839](https://github.com/crewAIInc/crewAI/issues/9839), [#9840](https://github.com/crewAIInc/crewAI/issues/9840) · 25–26 Nov 2026. Retry and resume repeat work that already ran; checkpoint cleanup can delete another run's only resume point. Open; fix PRs [#9844](https://github.com/crewAIInc/crewAI/pull/9844), [#9897](https://github.com/crewAIInc/crewAI/pull/9897) by other contributors.
- **Anthropic claude-agent-sdk-python:** [#1554](https://github.com/anthropics/claude-agent-sdk-python/issues/1554), [#1560](https://github.com/anthropics/claude-agent-sdk-python/issues/1560).
- **LangGraph:** [#9546](https://github.com/langchain-ai/langgraph/issues/9546).
- **OpenAI Agents SDK:** [#5454](https://github.com/openai/openai-agents-python/issues/5454), [#5507](https://github.com/openai/openai-agents-python/issues/5507) — my reproductions in the threads; open, a maintainer is reproducing.
- **CPython:** [#162757](https://github.com/python/cpython/issues/162757) — failed log rollover drops records and deletes backups; triaged as type-bug, stdlib.

## Trading Infrastructure

- **CCXT:** [#31078](https://github.com/ccxt/ccxt/issues/31078), [#31363](https://github.com/ccxt/ccxt/issues/31363), [#31365](https://github.com/ccxt/ccxt/issues/31365) · 31 Oct & 25 Nov 2026. Wrong filled quantities and costs in order parsing. #31078 confirmed by a CCXT collaborator, closed as completed 7 Nov; fix PRs [#31364](https://github.com/ccxt/ccxt/pull/31364), [#31366](https://github.com/ccxt/ccxt/pull/31366) opened by a collaborator.
- **Gainium:** main-app [#19](https://github.com/Gainium/main-app-sh/issues/19), [#20](https://github.com/Gainium/main-app-sh/issues/20), [#21](https://github.com/Gainium/main-app-sh/issues/21) · exchange connector [#7](https://github.com/Gainium/exchange-connector-sh/issues/7), [#8](https://github.com/Gainium/exchange-connector-sh/issues/8) · websocket connector [#9](https://github.com/Gainium/websocket-connector-sh/issues/9). Six defects in a live trading bot: lost fills, a fail-open balance check, stop-loss paths (reported 28 Oct–18 Nov 2026). **All six closed as completed**, two on the day of the report.
- **ib_async:** [#258](https://github.com/ib-api-reloaded/ib_async/issues/258), [#259](https://github.com/ib-api-reloaded/ib_async/issues/259), [#260](https://github.com/ib-api-reloaded/ib_async/issues/260).

## Methodology

Test design · Failure analysis · Counterexamples · Regression testing · Independent verification · Coordinated disclosure

I design the investigations: expected behaviour, counterexamples and evidence criteria. AI tools implement and execute the tests; I do not hand-write the code.

Every report distinguishes tested behaviour, code analysis and assumptions, and states its limits. I keep original findings apart from reproductions, open PRs apart from merged fixes, and numerical evidence apart from proofs.

Confidential security findings are excluded.
