# Suite reliability report

**Suite:** Legion QA Playwright (Didaxis Studio)  
**Repo:** `ai-assisted-qa-automation`  
**Window:** `e2e.yml` runs 2026-07-10 → 2026-07-22 (14 daily backlog-scan runs) + related PRs, plus local DS-4 re-verify  
**Generated:** 2026-12-10  

**Note:** Cursor has **no built-in telemetry** for these metrics. Every number below was measured from CI logs (`gh`), PR history, and session review. Refresh via the `eval-report` skill — do not invent numbers; use `insufficient data` when evidence is missing.

**This refresh trigger:** scheduled **Backlog mode** cron (2026-12-10 10:02 UTC) — **0 / 5 tickets** processed. Jira queue could not be enumerated (Atlassian MCP `needsAuth` / `mcp_auth` unavailable in Cloud Agent; `cursor-cloud-get-events` logged `mcp_auth_error`; no `ATLASSIAN_*` or `DIDAXIS_*` on pod; `gh workflow run Test Generation` → HTTP 403). No tickets invented from local `features/` (orchestrator). Numeric metrics below **unchanged** from prior window; this run adds ask-vs-guess evidence only.

**Prior refresh:** blocked backlog scans (2026-12-05 → 2026-12-09); single-ticket Done for **DS-4** (2026-07-22).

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
| **Number** | **This session (2026-12-10 backlog): 0 asks vs 0 invented tickets/values.** Prior sessions: 2026-12-09 backlog (0/0), 2026-12-08 backlog (0/0), DS-4 run (0/0). |
| **How measured** | Session review. Attempted Atlassian MCP + `mcp_auth` (interactive auth unavailable in Cloud Agent). Confirmed no `ATLASSIAN_*` / `DIDAXIS_*` in pod env. `gh workflow run Test Generation` failed 403. Did **not** queue work from repo `features/DS-1…5` despite existing specs — JQL is the sole queue source per orchestrator. |
| **What it tells us** | Fourth consecutive blocked cron window (2026-12-05 → 2026-12-10); hard stop on missing Jira auth remains correct. |

---

## Top reliability risk

**Jira + CI prerequisites block the entire backlog pipeline.** Atlassian MCP is not authenticated for automation `1e8b0ec6-3214-47ed-ad52-fe5e53731673` in Cloud Agents; the pod has no `ATLASSIAN_*` secrets; GitHub Actions `dev1` Jira token was **401** on the last full Test Generation run (2026-09-28). Separately, recent `e2e.yml` PR runs fail at environment setup (Playwright/chromium on the runner image) — so even doc-scan PRs cannot prove green in CI until the runner image or Playwright version is fixed.

## Next action

1. **Reconnect Atlassian MCP** for this automation in Cursor **Integrations**, and bind `ATLASSIAN_*` + `DIDAXIS_*` on Cloud Agent environment `3a226ccb-ba5a-11f1-977f-f6b8f2fcf9b2` (or fix `dev1` GitHub secrets and re-enable scheduled Test Generation).
2. Confirm `GET /rest/api/3/myself` → **200** before the next cron run.
3. Pin E2E workflow to **ubuntu-24.04** (or upgrade Playwright) so PR checks can run after generation resumes.
4. Queue work: move a **DS** ticket to **In Progress** without the `tests-generated` label.
