# Luca Franco

Independent Verification · AI Reliability · Evaluation Integrity

Finding failures that existing tests, evaluations and verification systems miss.

I investigate the gap between what a system claims to guarantee and what its evidence actually supports.

## Track record

| Public contributions | Result |
| --- | ---: |
| OpenAI merged PRs explicitly crediting my work | 6 in 42 hours |
| Public issue reports | 46 |
| Repositories | 23 |
| Repository owner namespaces | 19 |
| Issues closed as completed | 19 |

Snapshot: December 2, 2026.

## Selected upstream impact

| Project | My contribution | Outcome |
| --- | --- | --- |
| OpenAI | Demonstrated that existing cancellation tests passed despite deliberately broken behavior | [Merged #6271](https://github.com/openai/openai-agents-python/pull/6271) |
| OpenAI | Diagnosed incorrect token usage attribution between parallel agents | [Merged #6323](https://github.com/openai/openai-agents-python/pull/6323) |
| OpenAI | Identified an always-true test assertion and demonstrated its weakness | [Merged #6276](https://github.com/openai/openai-agents-python/pull/6276) |
| OpenAI | Identified inconsistent approval-state behavior and verified candidate fixes | [Merged #6237](https://github.com/openai/openai-agents-python/pull/6237) |
| OpenAI | Identified missing guardrail results in run data | [Merged #5634](https://github.com/openai/openai-agents-python/pull/5634) |
| OpenAI | Independently reproduced a reported defect and compared alternative patches | [Merged #6258](https://github.com/openai/openai-agents-python/pull/6258) |
| OpenAI | Compared proposed fixes across multiple configurations | [Merged #6288](https://github.com/openai/openai-agents-python/pull/6288) |
| Google DeepMind | Reported two mathematical counterexamples; another contributor formalized the disproof in Lean | [Merged #8225](https://github.com/google-deepmind/formal-conjectures/pull/8225) |

## 42 hours of upstream recognition

Between November 30 and December 2, 2026, six OpenAI pull requests explicitly credited my reports, reproductions, diagnoses or verification work.

[#6258](https://github.com/openai/openai-agents-python/pull/6258) · [#6271](https://github.com/openai/openai-agents-python/pull/6271) · [#6276](https://github.com/openai/openai-agents-python/pull/6276) · [#6288](https://github.com/openai/openai-agents-python/pull/6288) · [#6298](https://github.com/openai/openai-agents-python/pull/6298) · [#6323](https://github.com/openai/openai-agents-python/pull/6323)

Recognition includes identifying ineffective tests, proposing regression checks, diagnosing runtime discrepancies and independently comparing patches.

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
| OpenAI Frontier Evals | Incomplete cost accounting · Context-budget handling |
| Epoch AI | Consistency between mathematical conjectures and accepted formal statements |
| Scale AI | Underspecified SWE-bench Pro tasks |

### Mathematics and formal verification

| Project | Investigation |
| --- | --- |
| Google DeepMind | Counterexamples · Numerical evidence · Formalization consistency |
| Modulus-44 research | Proposed reduction of a finite completion bound |
| Optimization Problems | Independent computational checks of an existing mathematical construction |
| SymPy | Symbolic equation-solving discrepancy |

### Software and data integrity

| Project | Investigation |
| --- | --- |
| CPython | Log rotation and data preservation |
| TypeORM | Calendar date round-trip inconsistency · Upstream candidate fix |
| CCXT | Order cost calculation · Filled quantity consistency |
| ib_async | Request error handling · Missing financial data |
| Gainium | Public software reliability reports |

Investigations listed above include open reports, preliminary findings and completed cases. They are not all externally confirmed.

## ATLAS — Independent verification project

My AI-assisted research focuses on:

* Software correctness and failure analysis
* Regression testing and test effectiveness
* Independent reproduction and patch validation
* Scientific evaluation and measurement integrity
* Mathematical counterexamples and formalization consistency
* Reproducible evidence and precise limitations

I define investigation goals, expected behavior and evidence requirements, using AI tools for implementation and execution.

I distinguish original findings from independent reproductions, preliminary results from verified outcomes, and my contributions from upstream implementations by other authors.

## Public evidence

[All issue reports](https://github.com/search?q=author%3Alucafranco1994pot-cloud+is%3Aissue+is%3Apublic&type=issues) · [Pull request involvement](https://github.com/search?q=involves%3Alucafranco1994pot-cloud+is%3Apr+is%3Apublic&type=pullrequests)

---

Correctness should be demonstrated, not assumed.

Nuremberg, Germany
