# ATLAS — Software QA & Failure Analysis

**Adversarial testing · Bug reproduction · Regression testing · Fix validation**

I am transitioning into software quality assurance from a non-traditional background.

Since October 2026, I have investigated failures in open-source software through AI-assisted code analysis and test execution, with human-directed problem framing, counterexamples, and evidence review.

My focus is verifiable outcomes: a failure on an unchanged baseline, controlled comparisons, independent corroboration when available, and clear distinctions between proposed and merged fixes.

## 10 Selected Case Studies

These are **ten documented examples of my work**, not a claim that I personally wrote all fixes or that every report was accepted upstream. Each entry states my role, the outcome and the evidence boundary.

### 1. OpenAI Agents SDK — Completed guardrail results disappear

**My role:** Original issue reporter  
**Outcome:** Upstream fix merged in [PR #5634](https://github.com/openai/openai-agents-python/pull/5634) on 2026-11-09.

- Reproduced missing sibling guardrail results in controlled tripwire-first tests, including reverse-order controls and public CI evidence.
- A third-party contributor investigated and supplied a fix candidate; the upstream maintainer merged a fix.
- **Boundary:** This is a missing completed-result reporting bug, **not** a demonstrated guardrail bypass.

[Issue #5567 and evidence](https://github.com/openai/openai-agents-python/issues/5567)

### 2. OpenAI Agents SDK — Guardrail retry in streamed runs

**My role:** Independent reproducer and additional edge-case contributor; not original reporter  
**Outcome:** Upstream fix merged in [PR #5644](https://github.com/openai/openai-agents-python/pull/5644) on 2026-11-09.

- Identified a retry-boundary case after a parallel input guardrail had already rejected the request.
- The original reporter reproduced my scenario on main, contrasted regular and streamed execution, and confirmed that the extra condition needed to be handled.
- **Boundary:** Focused SDK reproduction; not evidence of a live production incident.

[Issue #5469 and independent response](https://github.com/openai/openai-agents-python/issues/5469#issuecomment-6734056709)

### 3. CCXT — Incorrect executed quantities for Binance conditional orders

**My role:** Original issue reporter  
**Outcome:** Correction incorporated in merged batch [PR #31138](https://github.com/ccxt/ccxt/pull/31138), 2026-11-07.

- Reproduced wrong filled/remaining quantities in REST and WebSocket parsing using unchanged CCXT sources offline.
- Another contributor independently reproduced the four cases against TypeScript sources and proposed a correction in PR #31079, which was closed rather than merged separately.
- **Boundary:** Offline parsing evidence; no live exchange order or financial loss demonstrated.

[Issue #31078 and confirmation](https://github.com/ccxt/ccxt/issues/31078#issuecomment-6547893269)

### 4. Gainium — Failed reservation read incorrectly treated as zero

**My role:** Original issue reporter  
**Outcome:** Maintainer confirmed correction in version **1.123.3**.

- Used real MongoDB with injected read failures to show that a new-deal balance check could pass while existing reservations were unreadable.
- The maintainer changed the result to **unknown** rather than zero and prevented new deals for that cycle.
- **Boundary:** Balance-check code path; not a live exchange execution.

[Issue #19 and maintainer confirmation](https://github.com/Gainium/main-app-sh/issues/19#issuecomment-6502248783)

### 5. ib_async — Live order incorrectly marked cancelled

**My role:** Additional regression discovery on another reporter's issue  
**Outcome:** Maintainer acknowledged the added case and reported a correction with regression tests for **ib_async 3.0**; release delivery was not independently verified.

- Found that a repeated order-status callback could invalidate an earlier proposed correction.
- Maintainer `mattsta` expressly confirmed the additional issue, corrected the behavior, and added project regression tests.
- **Boundary:** Tested offline with simulated TWS helpers, not against a live broker session.

[Issue #243 and maintainer response](https://github.com/ib-api-reloaded/ib_async/issues/243#issuecomment-6644286227)

### 6. Gainium — Kraken Futures cancellation under-counts fills

**My role:** Original issue reporter  
**Outcome:** Maintainer confirmed fix **7d45d32**, exchange-connector version **1.27.22**.

- Demonstrated an accounting error when executions happened before the cancellation event batch.
- Proposed a lower-bound comparison that avoids double-counting executions already present in later snapshots.
- Maintainer confirmed the offline reproduction and added regression cases.
- **Boundary:** Real connector functions tested offline, not a live exchange execution.

[Issue #7 and maintainer confirmation](https://github.com/Gainium/exchange-connector-sh/issues/7#issuecomment-6486327493)

### 7. Gainium — Stop-loss split orders can remain unfilled

**My role:** Original issue reporter  
**Outcome:** Maintainer confirmed fix in **1.129.3**, including a regression test.

- Flagged an accepted stop-loss configuration where limit slices might remain above a falling market without a timeout.
- The correction rejects that configuration, normalizes previously stored settings, and adds a timeout and breached-floor handling.
- **Boundary:** Runner-harness reproduction; not evidence of live trading losses.

[Issue #20 and maintainer confirmation](https://github.com/Gainium/main-app-sh/issues/20#issuecomment-6980349218)

### 8. LangGraph — Stale result reused after crash recovery

**My role:** Original issue reporter  
**Outcome:** Independently reproduced by other contributors; intended recovery contract remains open.

- Demonstrated recovery in which an upstream task reruns but a dependent result from an older input is reused.
- Other contributors reproduced the behavior with in-memory and SQLite savers, including a process-kill recovery path.
- **Boundary:** No maintainer-approved correction or merged fix established.

[Issue #9546 and independent reproduction](https://github.com/langchain-ai/langgraph/issues/9546#issuecomment-6694053005)

### 9. LangGraph — Incomplete nested fan-out after resume

**My role:** Candidate fix and regression validation; not original reporter  
**Outcome:** Third-party regression test reported baseline failure and candidate success in **3/3 cases**; not merged upstream.

- Investigated the combination of node timeout, child graph timeout and checkpoint-backed recovery.
- Prepared a candidate correction that an independent contributor compared against a focused regression.
- The contributor's test [PR #9708](https://github.com/langchain-ai/langgraph/pull/9708) was closed without merge under contribution requirements.
- **Boundary:** Focused tests, not a general recovery guarantee.

[Issue #9484 and independent test feedback](https://github.com/langchain-ai/langgraph/issues/9484#issuecomment-6874652091)

### 10. Anthropic Claude Agent SDK — Cancellation leaves write outcome unknown

**My role:** Original issue reporter  
**Outcome:** A contributor to an earlier related PR acknowledged the uncovered scope and offered to review a regression; issue remains open.

- Isolated the case where cancellation occurs **during** `store.append()`, after the write may already have committed.
- Distinguished this from cancellation while waiting for the flush lock, which an earlier PR addressed.
- **Boundary:** Offline reproduction; the reply was from a related contributor, **not an official Anthropic acceptance or a merged fix**.

[Issue #1554 and contributor response](https://github.com/anthropics/claude-agent-sdk-python/issues/1554#issuecomment-6978438212)

## Further Public Work

The ten examples above are **a selection**, not a complete issue count.

- [OpenAI Agents SDK #6072](https://github.com/openai/openai-agents-python/issues/6072) — Exact rejection overwritten by a later sticky approval; independently reproduced by third parties, with a candidate patch discussed. Open; no merged fix verified.
- [OpenAI Codex #60491](https://github.com/openai/codex/issues/60491) — Additional independent *offline* validation of an existing concurrent-stream report; not my original discovery, and no live Codex production run demonstrated.
- [Gainium Hyperliquid #8](https://github.com/Gainium/exchange-connector-sh/issues/8) — Incomplete fill pagination can under-report fees; maintainer-confirmed fix in exchange-connector **1.27.22**.
- [Gainium OKX #9](https://github.com/Gainium/websocket-connector-sh/issues/9) — WebSocket endpoint/port migration; maintainer-confirmed correction in websocket-connector **1.16.11**, based on source and exchange announcement.
- [OpenAI Agents SDK #5413](https://github.com/openai/openai-agents-python/issues/5413) — Approval decision reused across runs with the same call ID; reported and locally reproduced, but not presented as fixed upstream.
- [CCXT #31080](https://github.com/ccxt/ccxt/issues/31080) — Stale position state after WebSocket reconnect; do not infer a merged fix without checking the linked resolution.

## Evidence Standards

I distinguish:
- **Original finding** vs. **independent reproduction** vs. **additional regression discovery**.
- **Maintainer confirmation** vs. **third-party contribution**.
- **Candidate fix** vs. **merged upstream fix** vs. **released version**.
- **Offline tests** vs. **production observations**.

AI tools assist with code analysis, test creation and execution. I direct the investigations, develop the counterexamples, and review the evidence; I do not present AI-generated implementation as unaided programming.

**Professional goal:** Software quality assurance, adversarial testing and AI-assisted failure analysis.
