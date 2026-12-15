# Suite reliability report

**Suite:** Legion QA Playwright (Didaxis Studio)  
**Repo:** `ai-assisted-qa-automation`  
**Window:** `e2e.yml` runs 2026-07-10 → 2026-07-22 (14 daily backlog-scan runs) + related PRs, plus local DS-4 re-verify  
**Generated:** 2026-12-15  

**Note:** Cursor has **no built-in telemetry** for these metrics. Every number below was measured from CI logs (`gh`), PR history, and session review. Refresh via the `eval-report` skill — do not invent numbers; use `insufficient data` when evidence is missing.

**This refresh trigger:** **Backlog mode** cron (automation `1e8b0ec6-3214-47ed-ad52-fe5e53731673`, 2026-12-15 10:01 UTC). **Processed 0 / 5 tickets** — Atlassian MCP signed out (`namespaceStatus: needsAuth`; `cursor-cloud-get-events` → `mcp_auth_error`; interactive `mcp_auth` unavailable in Cloud Agents). JQL queue could not be fetched. Core quantitative metrics **unchanged** from 2026-07-22 window (no new generation/heal evidence). Run: https://cursor.com/agents/bc-17d0edf7-2819-47c4-bc70-7f8a67b0b6e7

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
| **Number** | **This session (2026-12-15 backlog): 0 asks vs 0 invented tickets/values.** Prior blocked crons: 2026-12-08 → 2026-12-14 (0/0 each). |
| **How measured** | Session review. Atlassian MCP unavailable (`namespaceStatus: needsAuth`; `cursor-cloud-get-events` → `mcp_auth_error`). Confirmed no `ATLASSIAN_*` / `DIDAXIS_*` in pod env; no `.env`. Did **not** infer queue from local `features/DS-*` or `tests/ds*.spec.ts` — JQL is the sole queue source per orchestrator. |
| **What it tells us** | Ninth consecutive blocked cron window; hard stop on missing Jira auth remains correct — no silent guessing of In Progress tickets. |

---

## Top reliability risk

**Jira auth blocks the entire backlog pipeline.** Atlassian MCP is not authenticated for automation `1e8b0ec6-3214-47ed-ad52-fe5e53731673` in Cloud Agents; the pod has no `ATLASSIAN_*` secrets. Recent `e2e.yml` runs on **ubuntu-latest** (currently **ubuntu26.04**) fail at Playwright install (`Playwright does not support chromium on ubuntu26.04-x64`), so doc-scan PRs cannot prove green in CI until the runner image is pinned (e.g. **ubuntu-24.04**) or Playwright is upgraded.

## Next action

1. **Reconnect Atlassian MCP** for this automation under Cursor **Integrations**, and bind `ATLASSIAN_*` + `DIDAXIS_*` on Cloud Agent environment `3a226ccb-ba5a-11f1-977f-f6b8f2fcf9b2`.
2. Confirm Jira REST `GET /rest/api/3/myself` → **200** before the next cron run.
3. Pin `e2e.yml` / `test-generation.yml` to **ubuntu-24.04** (or upgrade Playwright) so PR checks can run after generation resumes.
4. Queue work: move a **DS** ticket to **In Progress** without the `tests-generated` label.
