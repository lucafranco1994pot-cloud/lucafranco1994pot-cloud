# Luca Franco · ATLAS

**Independent Verification · AI Reliability · Security & Mathematical Research**

I look for the gap between what a system *claims*, what its tests *verify*, and what is *actually true*. ATLAS is my AI-assisted verification system: I turn suspected failures into reproducible evidence.

## Results since late September 2026

- **Overall:** 47 public issues across 20 organisations · 15 closed as completed · [browse all reports](https://github.com/search?q=author%3Alucafranco1994pot-cloud+is%3Aissue&type=issues&s=created&o=desc)
- **Security:** 2 confirmed and fixed security findings at OpenAI and Gainium (26 Nov – 1 Dec 2026), counted separately from the issues above.
- **OpenAI:** Explicit recognition in 6 merged pull requests (29 Nov – 1 Dec 2026).
- **Mathematics:** Google DeepMind formal-conjectures – counterexamples reported 22 Nov, correction merged 29 Nov 2026. Further investigations in SymPy.
- **AI evaluation:** OpenAI frontier-evals, Epoch AI and Scale AI – reported evaluation and verification gaps.
- **Agent reliability:** crewAI, LangGraph, Anthropic and the OpenAI Agents SDK – retry, resume, state and execution-correctness reports.
- **Trading infrastructure:** CCXT, Gainium and ib_async – order-accounting, risk-management and execution reports. Six Gainium issues closed as completed.
- **Language runtime:** CPython – failed log rollover drops records and deletes backups; triaged as a bug.

---

## Security Research — Confirmed & Fixed

| Organisation | Reported | Confirmed & fixed | Recognition |
|---|---|---|---|
| OpenAI — Agents SDK for JavaScript | 28 Nov 2026 | 1 Dec 2026 | Public acknowledgment by OpenAI Security · [release 0.23.1](https://github.com/openai/openai-agents-js/releases/tag/%40openai/agents-core%400.23.1) |
| Gainium — Incorrect Authorization (CWE-863) | By 26 Nov 2026 | 26 Nov 2026 · fixed in 1.134.13 | Moderate severity · [published security advisory](https://github.com/Gainium/main-app-sh/security/advisories/GHSA-p9v5-x3f5-cv3f) |

2 confirmed security findings · 2 organisations · 2 released fixes. These are counted separately from the public issues above.

Responsibly disclosed through controlled, offline verification.

---

## OpenAI Agents SDK — Merged Fixes & Recognition (29 Nov – 1 Dec 2026)

| Issue | My part | Merged fix | Report → fix | Credit in the merged PR / closing comment |
|---|---|---|---|---|
| [#6270](https://github.com/openai/openai-agents-python/issues/6270) | Reported: a soft-cancel test passed even if every buffered event was dropped | [#6271](https://github.com/openai/openai-agents-python/pull/6271) | **same day, 3 h 22 min** (30 Nov) | "for spotting the gap, demonstrating it by draining the queue, and proposing a regression test" |
| [#6236](https://github.com/openai/openai-agents-python/issues/6236) | Reported: a test assertion that is always true | [#6276](https://github.com/openai/openai-agents-python/pull/6276) | 3 days (27 → 30 Nov) | "for the assertion and mutation test" |
| [#6072](https://github.com/openai/openai-agents-python/issues/6072) | Reported: "always approve" erased an earlier explicit rejection, so the rejected call ran after resume | [#6237](https://github.com/openai/openai-agents-python/pull/6237), [#6298](https://github.com/openai/openai-agents-python/pull/6298) | 12 days (18 → 30 Nov) | "for the repro and for checking both runners with and without a JSON round trip" · "for the lost rejection report" |
| [#5451](https://github.com/openai/openai-agents-python/issues/5451) | Verified: reproduced the bug and compared two candidate patches | [#6258](https://github.com/openai/openai-agents-python/pull/6258) | – | "for reproducing the bug and comparing both patches" |
| [#6007](https://github.com/openai/openai-agents-python/issues/6007) | Verified: compared fixes across the limited / unlimited / nested cases | [#6288](https://github.com/openai/openai-agents-python/pull/6288) | – | "for comparing fixes across those cases" |

Earlier: [#5567](https://github.com/openai/openai-agents-python/issues/5567) – a completed guardrail result was missing from the run data; reported 6 Nov 2026, fix [#5634](https://github.com/openai/openai-agents-python/pull/5634) merged 9 Nov 2026 (3 days).

**Why this matters:** two reports concern *tests that still pass when the code is broken*. I showed this by breaking the behaviour on purpose. The maintainers repeated the check before merging (see the test plans of #6271 and #6276).

---

## Other selected results

| Project | What I reported | Outcome |
|---|---|---|
| **Google DeepMind** formal-conjectures [#8191](https://github.com/google-deepmind/formal-conjectures/issues/8191) | Counterexamples n = 14 and n = 286 to a formalised OEIS conjecture (22 Nov 2026) | Correction [#8225](https://github.com/google-deepmind/formal-conjectures/pull/8225) merged 29 Nov 2026. Lean proof by another contributor; not a first discovery – Epoch's OEIS Open benchmark had disproved it earlier |
| **CCXT** [#31078](https://github.com/ccxt/ccxt/issues/31078) · [#31363](https://github.com/ccxt/ccxt/issues/31363) · [#31365](https://github.com/ccxt/ccxt/issues/31365) | Wrong filled quantities and costs in order parsing (31 Oct and 25 Nov 2026) | #31078 confirmed by a CCXT collaborator, closed as completed 7 Nov 2026 · fix PRs [#31364](https://github.com/ccxt/ccxt/pull/31364), [#31366](https://github.com/ccxt/ccxt/pull/31366) opened by a CCXT collaborator |
| **crewAI** [#9799](https://github.com/crewAIInc/crewAI/issues/9799) · [#9839](https://github.com/crewAIInc/crewAI/issues/9839) · [#9840](https://github.com/crewAIInc/crewAI/issues/9840) | Retry and resume repeat work that already ran; checkpoint cleanup can delete another run's only resume point (25–26 Nov 2026) | Open · fix PRs [#9844](https://github.com/crewAIInc/crewAI/pull/9844), [#9897](https://github.com/crewAIInc/crewAI/pull/9897) submitted by other contributors |
| **Gainium** main-app [#19](https://github.com/Gainium/main-app-sh/issues/19) [#20](https://github.com/Gainium/main-app-sh/issues/20) [#21](https://github.com/Gainium/main-app-sh/issues/21) · connectors [#7](https://github.com/Gainium/exchange-connector-sh/issues/7) [#8](https://github.com/Gainium/exchange-connector-sh/issues/8) [#9](https://github.com/Gainium/websocket-connector-sh/issues/9) | Six defects in a live trading bot: lost fills, a fail-open balance check, stop-loss paths (28 Oct–18 Nov 2026) | All six closed as completed, two on the day of the report |

## More public work

- **AI evaluation & benchmarks** – OpenAI frontier-evals [#185](https://github.com/openai/frontier-evals/issues/185), [#186](https://github.com/openai/frontier-evals/issues/186) · Scale AI SWE-bench Pro [#135](https://github.com/scaleapi/SWE-bench_Pro-os/issues/135) · Epoch AI [#1](https://github.com/epoch-research/LeanOpenProblems-results/issues/1), [#2](https://github.com/epoch-research/LeanOpenProblems-results/issues/2): accepted solutions that prove a different statement than the task
- **Mathematics** – Google DeepMind formal-conjectures [#8196](https://github.com/google-deepmind/formal-conjectures/issues/8196), [#8198](https://github.com/google-deepmind/formal-conjectures/issues/8198) (numerical evidence, not proofs; Lean follow-up PRs [#8555](https://github.com/google-deepmind/formal-conjectures/pull/8555), [#8561](https://github.com/google-deepmind/formal-conjectures/pull/8561) by another contributor, open) · SymPy [#31341](https://github.com/sympy/sympy/issues/31341)
- **Language runtime** – CPython [#162757](https://github.com/python/cpython/issues/162757): failed log rollover drops records and deletes backups (triaged as type-bug, stdlib)
- **Agent frameworks** – Anthropic claude-agent-sdk-python [#1554](https://github.com/anthropics/claude-agent-sdk-python/issues/1554), [#1560](https://github.com/anthropics/claude-agent-sdk-python/issues/1560) · LangGraph [#9546](https://github.com/langchain-ai/langgraph/issues/9546) · OpenAI Agents SDK [#5454](https://github.com/openai/openai-agents-python/issues/5454), [#5507](https://github.com/openai/openai-agents-python/issues/5507) (my reproductions in the thread; open, a maintainer is reproducing)
- **Trading systems** – ib_async [#258](https://github.com/ib-api-reloaded/ib_async/issues/258), [#259](https://github.com/ib-api-reloaded/ib_async/issues/259), [#260](https://github.com/ib-api-reloaded/ib_async/issues/260)

## How I work

- I design the investigation: expected behaviour, the counterexample, and what counts as evidence. AI tools implement and run it – I do not hand-write the code.
- Every report separates **tested**, **read from code** and **assumption**, and names its limits.
- I keep own findings apart from reproductions, open pull requests apart from merged fixes, and numerical evidence apart from proofs.
- Coordinated disclosure: confidential security findings are not part of this public portfolio.

## Looking for

An entry-level role in software quality assurance, AI reliability, evaluation or test engineering.
Career changer, based in Nuremberg, Germany. Part-time preferred, remote possible.
