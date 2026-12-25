# Suite reliability report

**Suite:** Legion QA Playwright (Didaxis Studio)  
**Repo:** `legion-qa-ai-assisted-program-ann`  
**Window:** `e2e.yml` runs 2026-12-04 → 2026-12-24 (daily backlog-scan branches) + prior window 2026-07-10 → 2026-07-22  
**Generated:** 2026-12-25  

**Note:** Cursor has **no built-in telemetry** for these metrics. Every number below was measured from CI logs (`gh`), PR history, and session review. Refresh via the `eval-report` skill — do not invent numbers; use `insufficient data` when evidence is missing.

**This refresh trigger:** **Backlog batch** (cron `0 10 * * *`, automation `1e8b0ec6-3214-47ed-ad52-fe5e53731673`). **0 / 5 tickets** processed — **Atlassian MCP `needsAuth`** (`mcp_auth_error`; interactive `mcp_auth` unavailable in Cloud Agents); JQL queue not enumerated. Run: https://cursor.com/agents/bc-32428e70-9f3b-49a4-8878-f09b1ddca93c

---

## Flake rate

| | |
|---|---|
| **Number** | **0** flaky outcomes across **14** `e2e.yml` runs (2026-07-10 → 2026-07-22). **Insufficient data** for flakes in Dec 2025 backlog-scan window — most recent runs fail at `playwright install chromium` before tests execute (~12–20s). → **0%** flake in the July pass window; **insufficient data** for Dec 2025. |
| **How measured** | `gh run list --workflow=e2e.yml --limit 30`. July window: `gh run view <id> --log` grepped for `flaky`, `Retry #`, `passed`. Dec 12–24: sampled failures (e.g. runs `51029636885`, `51304997438`, `51561546310`) — exit at browser install, no test results. CI uses `retries: 2` (`playwright.config.ts`). |
| **What it tells us** | Recent daily doc-scan CI reds are **install/env**, not Playwright retries — do not treat as suite flake regression. |

---

## Heal success rate

| | |
|---|---|
| **Number** | **Unchanged: 1 / 2 (50%)** — no new locator-heal PRs this window. **Masked-regression count: 0** (required target: **0**). |
| **How measured** | `gh pr list --state all` — no `heal/*` or "Heal:" PRs since the last window; latest heal-related PRs remain [#10](https://github.com/aprocopov-gif/legion-qa-ai-assisted-program-ann/pull/10) (first CI failed) / [#11](https://github.com/aprocopov-gif/legion-qa-ai-assisted-program-ann/pull/11) (first CI passed). No red run this session, so no heal was invoked. |
| **What it tells us** | Metric is stale by design (no drift to repair). Masked-regression discipline holds at 0. |

---

## Generation-gate pass rate

| | |
|---|---|
| **Number** | **Unchanged: first-PR CI green 2 / 2 (100%)** ([#7](https://github.com/aprocopov-gif/legion-qa-ai-assisted-program-ann/pull/7) DS-4, [#8](https://github.com/aprocopov-gif/legion-qa-ai-assisted-program-ann/pull/8) DS-1). **Full gate (green + conforming + maps-to-AC): still incomplete / unknown.** |
| **How measured** | `gh pr list` — no new `test(DS-*)` generation PRs this window (recent PRs #112–#118 are `docs(eval-report)` blocked-scan commits). No ticket specs generated this run. |
| **What it tells us** | Backlog pipeline has produced **0** generation PRs since Jira auth broke; gate metrics frozen. |

---

## Ask-vs-guess

| | |
|---|---|
| **Number** | **This session (backlog batch): 0 asks vs 0 invented product values.** |
| **How measured** | Session review. Did **not** invent a ticket queue from the stale 2026-06-30 snapshot in automation memory; stopped at blocked queue per orchestrator. No locators, credentials, or AC invented. |
| **What it tells us** | Without live Jira, guessing In Progress tickets would violate constitution “never invent”; backlog correctly no-ops. |

---

## Top reliability risk

**Atlassian MCP disconnected on Cloud Agent automations (19+ consecutive blocked cron runs, 2026-12-06 → 2026-12-25).** Generation, labeling, and queue selection are fully blocked until **Integrations → Atlassian** is reconnected for automation runs. Secondary: recent `e2e.yml` failures on doc-only backlog branches fail at **Playwright browser install** — fix CI install separately from suite health.

## Next action

1. **Reconnect Atlassian MCP** for automation `1e8b0ec6-3214-47ed-ad52-fe5e53731673` (Cursor dashboard → Integrations).
2. Investigate **`playwright install chromium`** failures on backlog-scan PR CI so future generation PRs get meaningful green/red signal.
3. On the **next real generation or heal PR**, capture first-PR-green + conformance + AC-map in the PR body.