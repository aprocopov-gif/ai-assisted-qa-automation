# Suite reliability report

**Suite:** Legion QA Playwright (Didaxis Studio)  
**Repo:** `ai-assisted-qa-automation`  
**Window:** `e2e.yml` runs 2026-07-10 → 2026-07-22 (14 daily backlog-scan runs) + related PRs, plus local DS-4 re-verify  
**Generated:** 2026-12-17  

**Note:** Cursor has **no built-in telemetry** for these metrics. Every number below was measured from CI logs (`gh`), PR history, and session review. Refresh via the `eval-report` skill — do not invent numbers; use `insufficient data` when evidence is missing.

**This refresh trigger:** **Backlog batch** (cron 2026-12-17 10:03 UTC) — **0 / 5** DS tickets processed. **Atlassian MCP** `needsAuth`; interactive `mcp_auth` unavailable in Cloud Agents (`cursor-cloud-get-events` → `mcp_auth_error`). Queue JQL never executed. Core metric tables below are **unchanged** from the 2026-07-22 window; only **Generated**, this note, **Ask-vs-guess**, **top risk**, and **next action** were updated for the blocked run.

---

## Backlog scan log (2026-12-17)

| Field | Value |
|---|---|
| **Trigger** | Cron `0 10 * * *` (weekday ~06:00 EST) |
| **Budget** | 5 tickets |
| **Processed** | **0** — blocked before Jira JQL |
| **Run** | https://cursor.com/agents/bc-4497f6e8-1a76-4dcd-a5c7-153ac825e434 |
| **Remediation** | Reconnect **Atlassian** integration for automation `1e8b0ec6-3214-47ed-ad52-fe5e53731673` |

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
| **Number** | **This session (backlog cron): 0 asks vs 0 invented product values** (no ticket work — auth blocked before queue fetch). |
| **How measured** | Session review. Attempted Atlassian MCP discovery → `needsAuth`; did not invent ticket keys, AC, or queue results. CI slice via `gh run list --workflow=e2e.yml --limit 5` for context only. |
| **What it tells us** | Correct stop at the confidence gate: without Jira, the automation must not guess which DS tickets are In Progress. |

---

## Top reliability risk

**Atlassian MCP auth for scheduled backlog automation.** Eleven consecutive weekday cron runs (2026-12-08 → 2026-12-17) have been unable to enumerate `project = DS AND status = "In Progress" AND labels != tests-generated`, so generation-gate and heal metrics remain stale and no `tests-generated` labels are applied.

## Next action

1. **Owner:** Reconnect **Atlassian** under Cursor **Integrations** for the team/environment running automation `1e8b0ec6-3214-47ed-ad52-fe5e53731673` (Cloud ID `f72d2b24-8968-4705-8538-069e61d5ed43`, site `legionqaschool.atlassian.net`).
2. After auth restores, re-run backlog mode; confirm the queue returns tickets before spending generation budget.
3. On the **next real generation or heal PR**, capture first-PR-green + conformance + AC-map in the PR body so generation-gate and heal metrics leave the stale state.
