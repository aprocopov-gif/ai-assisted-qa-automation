# Suite reliability report

**Suite:** Legion QA Playwright (Didaxis Studio)  
**Repo:** `legion-qa-ai-assisted-program-ann`  
**Window:** `e2e.yml` runs 2026-07-10 → 2026-07-22 (14 daily backlog-scan runs) + related PRs, plus local DS-4 re-verify  
**Generated:** 2026-12-16  

**Note:** Cursor has **no built-in telemetry** for these metrics. Every number below was measured from CI logs (`gh`), PR history, and session review. Refresh via the `eval-report` skill — do not invent numbers; use `insufficient data` when evidence is missing.

**This refresh trigger:** **Backlog mode** cron (automation `1e8b0ec6-3214-47ed-ad52-fe5e53731673`, 2026-12-16 10:03 UTC). **Processed 0 / 5 tickets** — Atlassian MCP signed out (`namespaceStatus: needsAuth`; `cursor-cloud-get-events` → `mcp_auth_error`; interactive `mcp_auth` unavailable in Cloud Agents). JQL queue could not be fetched. Core quantitative metrics **unchanged** from 2026-07-22 window (no new generation/heal evidence). Run: https://cursor.com/agents/bc-4403ef2e-66bb-4715-bcf8-522203253f31

**CI infrastructure (this run):** Pinned `e2e.yml` and `test-generation.yml` to **ubuntu-24.04** — recent `ubuntu-latest` runners (**ubuntu26.04**) fail at `playwright install chromium` (`Playwright does not support chromium on ubuntu26.04-x64`; measured on run `49514245036`).

---

## Flake rate

| | |
|---|---|
| **Number** | **Insufficient data** for flake rate in the 2026-12-01 → 2026-12-16 window — last 30 `e2e.yml` runs failed before tests executed (Playwright browser install on ubuntu26.04). Prior green window: **0** flaky outcomes across **14** runs (2026-07-10 → 2026-07-22) → **0%**. |
| **How measured** | `gh run list --workflow=e2e.yml --limit 30` — 30/30 recent runs **failure** at npm postinstall / `playwright install chromium`. `gh run view 49514245036 --log` — no test execution, no `flaky` / `Retry #`. Historical green runs grepped in prior eval window (2026-07-16→07-22). |
| **What it tells us** | Current CI does not measure suite flake until runner image is fixed; pinning ubuntu-24.04 in this run restores the ability to score flakes on the next PR. |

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
| **How measured** | `gh pr list` — no new `test(DS-*)` generation PRs since July window (recent PRs #96–#110 are `docs(eval)` blocked-scan commits). No ticket processed this session. |
| **What it tells us** | No fresh generation evidence; backlog pipeline blocked at Jira auth before analyze step. |

---

## Ask-vs-guess

| | |
|---|---|
| **Number** | **This session (2026-12-16 backlog): 0 asks vs 0 invented tickets/values.** Prior blocked crons: 2026-12-08 → 2026-12-15 (0/0 each). |
| **How measured** | Session review. Atlassian MCP unavailable (`namespaceStatus: needsAuth`; `cursor-cloud-get-events` → `mcp_auth_error`). Confirmed no `ATLASSIAN_*` / `DIDAXIS_*` in pod env; no `.env`. Did **not** infer queue from local `features/DS-*` or `tests/ds*.spec.ts` — JQL is the sole queue source per orchestrator. |
| **What it tells us** | Tenth consecutive blocked cron window; hard stop on missing Jira auth remains correct — no silent guessing of In Progress tickets. |

---

## Top reliability risk

**Jira auth blocks the entire backlog pipeline.** Atlassian MCP is not authenticated for automation `1e8b0ec6-3214-47ed-ad52-fe5e53731673` in Cloud Agents; the pod has no `ATLASSIAN_*` secrets, so **0/5 tickets** for ten straight cron runs. Secondary: **ubuntu-latest → ubuntu26.04** prevented Playwright install on all doc-scan PRs until **ubuntu-24.04** pin (included in this run).

## Next action

1. **Reconnect Atlassian MCP** for this automation under Cursor **Integrations**, and bind `ATLASSIAN_*` + `DIDAXIS_*` on Cloud Agent environment `3a226ccb-ba5a-11f1-977f-f6b8f2fcf9b2`.
2. Confirm Jira REST `GET /rest/api/3/myself` → **200** before the next cron run.
3. Merge the **ubuntu-24.04** workflow pin when this PR is approved so generation/heal PRs can run smoke in CI again.
4. Queue work: move a **DS** ticket to **In Progress** without the `tests-generated` label.