# ATLAS — Software QA & Failure Analysis

Open-source bug reproduction · Regression testing · Fix validation

I am transitioning into technical software quality assurance from a non-traditional background.

Since October 2026, I have been investigating failures in open-source software, using AI-assisted development and testing workflows under human direction.

My focus is producing verifiable evidence: reproducible failure scenarios, controlled comparisons, regression tests, and clearly stated limitations.

## Selected Work

### 1. OpenAI Agents SDK — Missing Guardrail Results

**Role:** Original issue reporter
**Status:** Fixed upstream — PR #5634 merged

* Reproduced a guardrail result-reporting defect in 20/20 affected observations in each of two tested tripwire-first configurations, with reverse-order controls.
* Published a pinned Python reproducer and GitHub Actions evidence covering 80 trials.
* Upstream fix merged as PR #5634 by a maintainer.
* The reproduction concerns missing completed guardrail results, not a demonstrated bypass of the guardrail itself.

Dates: Issue opened 2026-11-06; fix PR opened and merged 2026-11-09.

[Issue #5567](https://github.com/openai/openai-agents-python/issues/5567) · [Merged PR #5634](https://github.com/openai/openai-agents-python/pull/5634) · [Public CI evidence](https://github.com/openai/openai-agents-python/issues/5567)

### 2. ib_async — Incorrect Order Cancellation

**Role:** Additional regression discovery and verification
**Status:** Maintainer-confirmed correction for ib_async 3.0; release not independently verified

* Identified an edge case remaining after an initial correction.
* Reproduced incorrect cancellation following a repeated order-status callback using the project's simulated TWS test helpers.
* The maintainer explicitly confirmed the additional finding and extended the correction with regression coverage.
* The additional case was reproduced offline, not against a live TWS/Gateway session.

Dates: Issue opened 2026-11-04; additional finding and maintainer confirmation 2026-11-04.

[Issue #243](https://github.com/ib-api-reloaded/ib_async/issues/243) · [Maintainer confirmation](https://github.com/ib-api-reloaded/ib_async/issues/243)

### 3. OpenAI Agents SDK — Streamed Guardrail Retry

**Role:** Independent verification and additional edge-case discovery
**Status:** Fixed upstream — PR #5644 merged

* Independently reproduced the original streamed-guardrail failure.
* Identified an additional retry-boundary scenario after an input guardrail had already rejected the request.
* The original reporter independently reproduced the additional case and extended the proposed correction.
* The final merged fix includes a guardrail check before retry attempts.

Dates: Issue opened 2026-11-02; additional case published 2026-11-06; independent confirmation and fix merge 2026-11-09.

[Issue #5469](https://github.com/openai/openai-agents-python/issues/5469) · [Merged PR #5644](https://github.com/openai/openai-agents-python/pull/5644)

### 4. CCXT — Incorrect Binance Execution Quantities

**Role:** Original issue reporter
**Status:** Independently reproduced; fix merged upstream via batch PR #31138

* Identified incorrect executed quantities in Binance USD-M algo-order REST and WebSocket normalization.
* Tested the original parsing behavior offline using unmodified CCXT sources.
* Another contributor confirmed the findings directly against TypeScript sources.
* A separate contributor prepared fix PR #31079, which was later closed without a separate merge. Its correction was incorporated into merged batch PR #31138.
* No live CCXT exchange session or financial loss was demonstrated.

Dates: Issue opened 2026-10-31; original fix PR opened 2026-10-31; batch PR opened and merged 2026-11-07; issue closed 2026-11-07.

[Issue #31078](https://github.com/ccxt/ccxt/issues/31078) · [Original fix PR #31079](https://github.com/ccxt/ccxt/pull/31079) · [Merged batch PR #31138](https://github.com/ccxt/ccxt/pull/31138)

### 5. Gainium — Funding Reservation Failure

**Role:** Original issue reporter
**Status:** Maintainer-confirmed fix, version 1.123.3

* Tested against a real MongoDB instance with server-injected database failures.
* Demonstrated that an unreadable reservation could be treated as zero, allowing the new-deal balance check to pass despite existing reservations.
* Published controlled failure and recovery observations with GitHub Actions evidence.
* The maintainer confirmed the defect and corrected the behavior.
* Testing covered the application balance-check path, not live order placement or exchange execution.

Dates: Issue opened and maintainer fix confirmed 2026-10-29.

[Issue #19](https://github.com/Gainium/main-app-sh/issues/19) · [Maintainer confirmation](https://github.com/Gainium/main-app-sh/issues/19) · [Real MongoDB CI evidence](https://github.com/Gainium/main-app-sh/issues/19)

### 6. LangGraph — Incomplete Recovery After Failure

**Role:** Candidate fix and regression validation; not the original issue reporter
**Status:** Candidate tested, not merged upstream

* Investigated incomplete task fan-out after recovery involving nested timeouts and checkpointing.
* Prepared a candidate correction and targeted controls.
* A separate contributor developed an independent regression test and reported that it failed on the baseline and passed against the candidate fix (3/3 cases).
* The independent test PR #9708 was automatically closed without merge because of repository contribution requirements.
* Candidate testing covers focused in-process recovery scenarios; broader recovery guarantees and full upstream regression coverage have not been established.

Dates: Issue opened 2026-10-29; public candidate and independent test PR published 2026-11-14; test PR closed without merge 2026-11-14.

[Issue #9484](https://github.com/langchain-ai/langgraph/issues/9484) · [Candidate branch](https://github.com/langchain-ai/langgraph/issues/9484) · [Independent test PR #9708](https://github.com/langchain-ai/langgraph/pull/9708)

## Additional Public Work

* [Anthropic Claude Agent SDK #1554](https://github.com/anthropics/claude-agent-sdk-python/issues/1554) — Cancellation during store.append() leaves the write outcome uncertain and bypasses on_error. Isolated offline reproduction; scope acknowledged by an earlier PR contributor. Open, no merged fix verified. Opened 2026-11-18; response 2026-11-18.
* [OpenAI Agents SDK #6072](https://github.com/openai/openai-agents-python/issues/6072) — Approval-decision ordering can erase a previously recorded exact rejection. Independently confirmed in a focused context-level reproduction. Open. Opened 2026-11-18; independent confirmation 2026-11-18.
* [OpenAI Codex #60491](https://github.com/openai/codex/issues/60491) — Additional offline validation of an existing concurrency report using test doubles and a local JSON-RPC subprocess. Not the original discovery; no live model or production Codex execution tested. Opened 2026-11-10; additional evidence posted 2026-11-17.
* [LangGraph #9546](https://github.com/langchain-ai/langgraph/issues/9546) — Crash recovery can reuse a stale dependent result after an upstream task is retried. SQLite and process-restart evidence; independently reproduced by other contributors. Intended recovery contract remains open. Opened 2026-11-02; independent confirmations 2026-11-05 and 2026-11-06.
* [Gainium Hyperliquid #8](https://github.com/Gainium/exchange-connector-sh/issues/8) — Incomplete fill lists can lead to under-reported fees. Maintainer-confirmed correction in exchange-connector 1.27.22. No captured live incomplete-fill response in the original report. Opened 2026-10-28; fix confirmed 2026-10-29.
* [Gainium Kraken Futures #7](https://github.com/Gainium/exchange-connector-sh/issues/7) — Cancel/fill accounting could under-report executed quantity. Reproduced offline using real connector functions; maintainer-confirmed correction and regression tests in 1.27.22. Opened 2026-10-28; fix confirmed 2026-10-29.
* [Gainium OKX #9](https://github.com/Gainium/websocket-connector-sh/issues/9) — WebSocket endpoint migration from port 8443 to 443. Report based on source inspection and the exchange announcement; maintainer-confirmed correction in websocket-connector 1.16.11. No live connection was performed for the original report. Opened 2026-10-28; fix confirmed 2026-10-29.

## Evidence Standards

I distinguish original discoveries from independent reproductions, proposed fixes from merged fixes, and offline tests from production observations.

AI tools assist with code analysis, test creation, and execution. Their use is disclosed rather than represented as unaided implementation.

My goal is not to maximize the number of reported issues. It is to make software failures understandable, reproducible, and testable.