# Luca Franco · ATLAS

Independent Verification · AI Reliability · Security · Mathematical Research

Finding failures that existing tests, evaluations and verification systems miss.

I investigate the gap between what systems claim, what tests verify, and what the evidence actually supports.

## Track record | Late September – December 2, 2026

| Achievement | Result |
| --- | --- |
| OpenAI merged PRs explicitly crediting my work | 6 in 42 hours |
| Reported security findings with recorded fixes | 2 — OpenAI & Gainium |
| Public issue reports | 46 |
| Repositories | 23 |
| Repository owner namespaces | 19 |
| Issues closed as completed | 19 |

## Security & responsible disclosure

| Project | Timeline | Reference |
| --- | --- | --- |
| OpenAI Agents SDK for JavaScript | Reported Nov 28 · Fix recorded Dec 1, 2026 | [Release 0.23.1](https://github.com/openai/openai-agents-js/releases/tag/%40openai/agents-core%400.23.1) |
| Gainium | Reported and fix recorded Nov 26, 2026 | [Security advisory GHSA-p9v5-x3f5-cv3f](https://github.com/Gainium/main-app-sh/security/advisories/GHSA-p9v5-x3f5-cv3f) |

Both findings were responsibly disclosed. Confidential details are excluded and security findings are counted separately from public issues.

## Selected upstream impact

| Project | My contribution | Outcome |
| --- | --- | --- |
| OpenAI | Demonstrated that cancellation tests passed despite deliberately broken behavior | [Merged #6271](https://github.com/openai/openai-agents-python/pull/6271) |
| OpenAI | Diagnosed incorrect usage attribution between parallel agents | [Merged #6323](https://github.com/openai/openai-agents-python/pull/6323) |
| OpenAI | Identified an ineffective test assertion through mutation testing | [Merged #6276](https://github.com/openai/openai-agents-python/pull/6276) |
| OpenAI | Identified approval-state inconsistencies and verified candidate fixes | [Merged #6237](https://github.com/openai/openai-agents-python/pull/6237) |
| OpenAI | Identified missing guardrail results | [Merged #5634](https://github.com/openai/openai-agents-python/pull/5634) |
| OpenAI | Independently reproduced a defect and compared alternative patches | [Merged #6258](https://github.com/openai/openai-agents-python/pull/6258) |
| OpenAI | Compared proposed fixes across multiple configurations | [Merged #6288](https://github.com/openai/openai-agents-python/pull/6288) |
| Google DeepMind | Reported mathematical counterexamples subsequently formalized in Lean by another contributor | [Merged #8225](https://github.com/google-deepmind/formal-conjectures/pull/8225) |

## 42 hours of upstream recognition

November 30 – December 2, 2026: six merged OpenAI PRs explicitly credited my reports, reproductions, diagnoses or verification work.

[#6258](https://github.com/openai/openai-agents-python/pull/6258) · [#6271](https://github.com/openai/openai-agents-python/pull/6271) · [#6276](https://github.com/openai/openai-agents-python/pull/6276) · [#6288](https://github.com/openai/openai-agents-python/pull/6288) · [#6298](https://github.com/openai/openai-agents-python/pull/6298) · [#6323](https://github.com/openai/openai-agents-python/pull/6323)

## Research & investigations

### AI systems and agent reliability

| Project | Investigation |
| --- | --- |
| OpenAI | Agent usage attribution |
| Anthropic | Persistence and cancellation consistency |
| crewAI | Retry consistency · Checkpoint replay · Checkpoint retention |
| LangGraph | Crash recovery and stale results |

### Scientific evaluation and benchmark integrity

| Project | Investigation |
| --- | --- |
| OpenAI Research | Statistical significance markings and abstention detection in published experiments |
| OpenAI Frontier Evals | Cost accounting · Context-budget handling |
| Epoch AI | Consistency between mathematical conjectures and accepted formal statements |
| Scale AI | Underspecified SWE-bench Pro tasks |

### Mathematics and formal verification

| Project | Investigation |
| --- | --- |
| Google DeepMind | Counterexamples · Numerical evidence · Formalization consistency |
| Modulus-44 research | Proposed smaller finite completion bound |
| Optimization Problems | Independent computational checks of an existing mathematical construction |
| SymPy | Symbolic equation-solving discrepancy |

### Software and data integrity

| Project | Investigation |
| --- | --- |
| CPython | Log rotation and data preservation |
| TypeORM | Calendar date integrity · Upstream candidate fix |
| CCXT | Order cost calculation · Quantity consistency |
| ib_async | Request error handling · Missing data |
| Gainium | Six completed issue reports across three repositories |

Investigations include open reports, preliminary findings and completed cases. Not all findings have been independently confirmed.

## ATLAS — Independent verification project

My AI-assisted research covers:

* Software correctness and failure analysis
* Security research and responsible disclosure
* Regression testing and test effectiveness
* Independent reproduction and patch validation
* Scientific evaluation and measurement integrity
* Mathematical counterexamples and formalization consistency

I define investigation goals, expected behavior and evidence requirements, using AI tools for implementation and execution.

Original findings, independent reproductions, preliminary results and externally confirmed outcomes are distinguished. Upstream implementations remain credited to their respective authors.

## Public evidence

[All issue reports](https://github.com/search?q=author%3Alucafranco1994pot-cloud+is%3Aissue+is%3Apublic&type=issues) · [Pull request involvement](https://github.com/search?q=involves%3Alucafranco1994pot-cloud+is%3Apr+is%3Apublic&type=pullrequests)

---

Correctness should be demonstrated, not assumed.

Nuremberg, Germany
