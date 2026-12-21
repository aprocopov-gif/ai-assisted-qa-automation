# Suite reliability report

**Suite:** Legion QA Playwright (Didaxis Studio)  
**Repo:** `ai-assisted-qa-automation`  
**Window:** `e2e.yml` runs 2026-12-04 → 2026-12-20 (daily backlog-scan branches) + prior window 2026-07-10 → 2026-07-22  
**Generated:** 2026-12-21  

**Note:** Cursor has **no built-in telemetry** for these metrics. Every number below was measured from CI logs (`gh`), PR history, and session review. Refresh via the `eval-report` skill — do not invent numbers; use `insufficient data` when evidence is missing.

**This refresh trigger:** **Backlog batch** (cron `0 10 * * *`, automation `1e8b0ec6-3214-47ed-ad52-fe5e53731673`). **0 / 5 tickets** processed — **Atlassian MCP `needsAuth`** (`mcp_auth_error`; interactive `mcp_auth` unavailable in Cloud Agents); JQL queue not enumerated. Run: https://cursor.com/agents/bc-c88e74cf-37e1-4f32-b692-9750195ad811

---

## Flake rate

| | |
|---|---|
| **Number** | **0** flaky outcomes across **14** `e2e.yml` runs (2026-07-10 → 2026-07-22). Local DS-4 re-verify: **20 passed, 0 flaky, 0 retries**. → **0%** flake in the current window. |
| **How measured** | `gh run list --workflow=e2e.yml --limit 30`, then `gh run view <id> --log` grepped for `flaky`, `Retry #`, `passed`. Sampled runs 2026-07-16→07-22 (smoke slice **40 tests → 39 passed** + 1 skip; sanity slice **54 tests → 49 passed** + 5 skips) — none reported `flaky`. Local: `npx playwright test tests/ds4-delete-program.spec.ts` → 20 passed, no `Retry #`. CI uses `retries: 2` (`playwright.config.ts`); skips are the non-admin TC-007/TC-010 gates, not failures. |
| **What it tells us** | The prior window's flake candidates (**DS-4 TC-004/TC-017**, **DS-2 TC-002**) did **not** recur — DS-4 TC-004 and TC-017 passed first-try both in CI and locally. Note: recent CI runs are daily **empty-backlog** scans exercising the standing suite, not new-code runs. |

---

## Heal success rate

| | |
|---|---|
| **Number** | **Unchanged: 1 / 2 (50%)** — no new locator-heal PRs this window. **Masked-regression count: 0** (required target: **0**). |
| **How measured** | `gh pr list --state all` — no `heal/*` or "Heal:" PRs since the last window; latest heal-related PRs remain [#10](https://github.com/aprocopov-gif/ai-assisted-qa-automation/pull/10) (first CI failed) / [#11](https://github.com/aprocopov-gif/ai-assisted-qa-automation/pull/11) (first CI passed). No red run this session, so no heal was invoked. |
| **What it tells us** | Metric is stale by design (no drift to repair). Masked-regression discipline holds at 0. |

---

## Generation-gate pass rate

| | |
|---|---|
| **Number** | **Unchanged: first-PR CI green 2 / 2 (100%)** ([#7](https://github.com/aprocopov-gif/ai-assisted-qa-automation/pull/7) DS-4, [#8](https://github.com/aprocopov-gif/ai-assisted-qa-automation/pull/8) DS-1). **Full gate (green + conforming + maps-to-AC): still incomplete / unknown.** |
| **How measured** | `gh pr list` — no new `test(DS-*)` generation PRs this window (all recent PRs #16–#24 are `docs(eval-report)` empty-scan commits). DS-4 re-verified **CI-adjacent green locally** this session (20/20) and its 19 TCs **map to AC** (both AC scenarios — confirm-delete + cancel — plus negatives/edges); conformance to `playwright-conventions.mdc` holds (role/label locators, one tag/test, self-cleaning via cleanup fixture). |
| **What it tells us** | No fresh generation evidence; DS-4's existing spec still passes and maps to AC, but the full conforming+AC checklist remains only half-instrumented across the suite. |

---

## Ask-vs-guess

| | |
|---|---|
| **Number** | **This session (backlog batch): 0 asks vs 0 invented product values.** |
| **How measured** | Session review. Did **not** invent a ticket queue from the stale 2026-06-30 snapshot in automation memory; stopped at empty/blocked queue per orchestrator. No locators, credentials, or AC invented. |
| **What it tells us** | Without live Jira, guessing In Progress tickets would violate constitution “never invent”; backlog correctly no-ops. |

---

## Top reliability risk

**Atlassian MCP disconnected on Cloud Agent automations (15+ consecutive blocked cron runs, 2026-12-06 → 2026-12-21).** Generation, labeling, and queue selection are fully blocked until **Integrations → Atlassian** is reconnected for automation runs. Secondary: recent `e2e.yml` failures on doc-only backlog branches (~12–19s) are **CI/env**, not Playwright flakes — do not conflate with suite health.

## Next action

1. **Reconnect Atlassian MCP** for automation `1e8b0ec6-3214-47ed-ad52-fe5e53731673` (Cursor dashboard → Integrations).
2. On the **next real generation or heal PR**, capture first-PR-green + conformance + AC-map in the PR body.
3. When a heal is needed, use branch `heal/<spec-slug>` and prove green with **assertions unchanged**.
