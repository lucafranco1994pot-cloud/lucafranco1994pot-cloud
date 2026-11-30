# Luca Franco · ATLAS

**Independent verification & failure analysis**

I look for the gap between what a system *claims*, what its tests *verify*, and what is *actually true*.

ATLAS is my verifier: an AI-assisted process that turns a suspicion into a reproducible check. I use it on agent frameworks, trading systems, test suites, AI benchmarks and mathematical conjectures.

41 public issues in 17 organisations since late September 2026 · 12 closed as completed · [browse all reports](https://github.com/search?q=author%3Alucafranco1994pot-cloud+is%3Aissue&type=issues&s=created&o=desc)

---

## Selected results

| Project | What I reported | Outcome |
|---|---|---|
| **OpenAI** Agents SDK [#6072](https://github.com/openai/openai-agents-python/issues/6072) | Approval logic: "always approve" erased an earlier explicit rejection, so the rejected call ran after resume (18 Nov 2026) | Upstream fix [#6237](https://github.com/openai/openai-agents-python/pull/6237) merged 30 Nov 2026 |
| **Google DeepMind** formal-conjectures [#8191](https://github.com/google-deepmind/formal-conjectures/issues/8191) | Counterexamples n = 14 and n = 286 to a formalised OEIS conjecture (22 Nov 2026) | Correction [#8225](https://github.com/google-deepmind/formal-conjectures/pull/8225) merged 29 Nov 2026. Lean proof by another contributor; not a first discovery – Epoch's OEIS Open benchmark had disproved it earlier |
| **OpenAI** Agents SDK [#5567](https://github.com/openai/openai-agents-python/issues/5567) | A completed guardrail result was missing from the reported run data (6 Nov 2026) | Fix [#5634](https://github.com/openai/openai-agents-python/pull/5634) merged 9 Nov 2026 |
| **CCXT** [#31078](https://github.com/ccxt/ccxt/issues/31078) · [#31363](https://github.com/ccxt/ccxt/issues/31363) · [#31365](https://github.com/ccxt/ccxt/issues/31365) | Wrong filled quantities and costs in order parsing (31 Oct and 25 Nov 2026) | #31078 confirmed by a CCXT collaborator, closed as completed 7 Nov 2026 · fix PRs [#31364](https://github.com/ccxt/ccxt/pull/31364), [#31366](https://github.com/ccxt/ccxt/pull/31366) opened by a CCXT collaborator |
| **crewAI** [#9799](https://github.com/crewAIInc/crewAI/issues/9799) · [#9839](https://github.com/crewAIInc/crewAI/issues/9839) · [#9840](https://github.com/crewAIInc/crewAI/issues/9840) | Retry and resume repeat work that already ran; checkpoint cleanup can delete another run's only resume point (25–26 Nov 2026) | Open · fix PRs [#9844](https://github.com/crewAIInc/crewAI/pull/9844), [#9897](https://github.com/crewAIInc/crewAI/pull/9897) submitted by other contributors |
| **Gainium** main-app [#19](https://github.com/Gainium/main-app-sh/issues/19) [#20](https://github.com/Gainium/main-app-sh/issues/20) [#21](https://github.com/Gainium/main-app-sh/issues/21) · connectors [#7](https://github.com/Gainium/exchange-connector-sh/issues/7) [#8](https://github.com/Gainium/exchange-connector-sh/issues/8) [#9](https://github.com/Gainium/websocket-connector-sh/issues/9) | Six defects in a live trading bot: lost fills, a fail-open balance check, stop-loss paths (28 Oct–18 Nov 2026) | All six closed as completed, two on the day of the report |

## More public work

- **AI evaluation & benchmarks** – OpenAI frontier-evals [#185](https://github.com/openai/frontier-evals/issues/185), [#186](https://github.com/openai/frontier-evals/issues/186) · Scale AI SWE-bench Pro [#135](https://github.com/scaleapi/SWE-bench_Pro-os/issues/135) · Epoch AI [#1](https://github.com/epoch-research/LeanOpenProblems-results/issues/1), [#2](https://github.com/epoch-research/LeanOpenProblems-results/issues/2): accepted solutions that prove a different statement than the task
- **Mathematics** – Google DeepMind formal-conjectures [#8196](https://github.com/google-deepmind/formal-conjectures/issues/8196), [#8198](https://github.com/google-deepmind/formal-conjectures/issues/8198) (numerical evidence, not proofs; Lean follow-up PRs [#8555](https://github.com/google-deepmind/formal-conjectures/pull/8555), [#8561](https://github.com/google-deepmind/formal-conjectures/pull/8561) by another contributor, open) · SymPy [#31341](https://github.com/sympy/sympy/issues/31341)
- **Language runtime** – CPython [#162757](https://github.com/python/cpython/issues/162757): failed log rollover drops records and deletes backups (triaged as type-bug, stdlib)
- **Agent frameworks** – Anthropic claude-agent-sdk-python [#1554](https://github.com/anthropics/claude-agent-sdk-python/issues/1554), [#1560](https://github.com/anthropics/claude-agent-sdk-python/issues/1560) · LangGraph [#9546](https://github.com/langchain-ai/langgraph/issues/9546) · OpenAI Agents SDK [#6236](https://github.com/openai/openai-agents-python/issues/6236) (a test assertion that is always true)
- **Trading systems** – ib_async [#258](https://github.com/ib-api-reloaded/ib_async/issues/258), [#259](https://github.com/ib-api-reloaded/ib_async/issues/259), [#260](https://github.com/ib-api-reloaded/ib_async/issues/260)

## How I work

- I design the investigation: expected behaviour, the counterexample, and what counts as evidence. AI tools implement and run it – I do not hand-write the code.
- Every report separates **tested**, **read from code** and **assumption**, and names its limits.
- I keep own findings apart from reproductions, open pull requests apart from merged fixes, and numerical evidence apart from proofs.
- I follow coordinated disclosure. Confidential security findings are not part of this public portfolio.

## Looking for

An entry-level role in software quality assurance, AI reliability, evaluation or test engineering.
Career changer, based in Nuremberg, Germany. Part-time preferred, remote possible.
