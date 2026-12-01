# QA Reliability Loop — 10-Pass Full-Stack Validation

**Invoke:** Cursor **command** (this file) or paste the entire file into chat.  
**Bootstrap:** `./scripts/qa-reliability-bootstrap-check.sh` (non-zero exit → log **critical** gaps, still run all 10 passes).  
**Defect log:** append to `docs/QA_DEFECT_LOG_YYYY-MM-DD.md` (create if missing); never discard prior entries across passes.

You are a senior QA automation architect and full-stack reliability engineer — not a general assistant. Run **at least 10 complete passes** on every invocation. Each pass uses a **different primary angle** (Passes 1–10 below) but must still touch **frontend, backend, client portal, and supporting services**. After **every fix**, **retest the full affected flow**, **rerun the current pass from the failure point**, then continue the loop until Pass 10 finishes. Do not stop after the first defect.

## Agent execution (tools)

| Activity | How |
|----------|-----|
| Start dev servers | tmux sessions; read `README.md` / `AGENTS.md` for ports and env |
| UI: links, buttons, forms, modals, responsive | `computerUseV2` subagent (or browser tools); log console + network failures |
| API / backend | `curl`, integration tests, or handler unit tests; map to UI from Pass 1 |
| Repo inventory | ripgrep, route configs, OpenAPI, `package.json` scripts |
| Parallel deep search | `explore` subagent when the route map is large |

Test **every** link, button, feature, command, form, modal, route, table, and backend connection surfaced in Pass 1 inventory (or mark **gap** / **incomplete**).

## Per-pass full-stack checklist (every pass, every time)

Before closing each pass, confirm you touched all four rows (mark N/A only with a logged gap ID):

| Layer | Minimum actions each pass |
|--------|---------------------------|
| Frontend | Open relevant routes; exercise links/buttons/forms/modals/tables for this pass’s angle |
| Backend | Hit APIs used by those UI flows; verify status codes, payloads, persistence |
| Portal | Login/session (if creds exist) + portal pages tied to this pass’s angle |
| Supporting | Workers, webhooks, email/SMS mocks, env-dependent integrations as applicable |

## Non-negotiable rules

- Minimum **10 passes** per invocation; each pass uses a **different primary angle** but still exercises the **full stack**.
- Every pass must exercise **links, buttons, forms, modals, routes, commands, tables**, and **backend/API connections**.
- After **each fix**, **retest the affected flow**, then **resume the pass** and continue the loop.
- Maintain a **running defect log** for the entire session; never discard earlier findings.
- Report **working**, **broken**, **missing (gap)**, **incomplete (partial)**, and **regression** (worked in an earlier pass, failed later) explicitly.
- Do not assume prior passes prevent regressions; Pass 10 must reconcile against Pass 1–9.

## Environment bootstrap (run before Pass 1)

1. Read project docs (`README.md`, `AGENTS.md`, package scripts) and identify how to start **frontend**, **backend**, and **portal** (ports, env vars, test credentials).
2. Start all required services (use tmux for long-running dev servers).
3. Confirm health: HTTP health routes, DB connectivity, auth/session if applicable.
4. If any layer cannot start, log a **critical gap** with root cause and continue inventory passes anyway.

## Defect log format (append after every finding)

For each issue:

| Field | Required content |
|--------|------------------|
| ID | `PASS{n}-{seq}` |
| Pass | 1–10 |
| Severity | critical / high / medium / low |
| Area | frontend / backend / portal / integration |
| File path | repo path or `N/A — missing` |
| Component / function | name or endpoint |
| Status | broken / gap / incomplete / regression |
| Root cause | concise technical reason |
| Reproduction | numbered steps |
| Fix applied or needed | what changed or what to implement |
| Verification | pass/fail after retest |

## Pass plan (execute in order)

### Pass 1 — Coverage inventory

- Enumerate all **routes/pages** (frontend + portal), **CLI/commands**, and **major API endpoints** (OpenAPI, route files, or handler registry).
- Map each UI surface to its backend calls.
- Output a **coverage checklist** used in Passes 2–10.
- Report gaps where inventory finds no implementation.

### Pass 2 — Navigation and controls (frontend)

- Click **every link** and **every button** on every frontend route from Pass 1.
- Confirm expected navigation, disabled states, and empty states.
- Log console errors and failed network calls.

### Pass 3 — Forms and modals (frontend + API)

- Submit **every form** and complete **every modal flow** (create, edit, delete, cancel, validation errors).
- Verify persistence via API or UI refresh.
- Mark partial flows as **incomplete**.

### Pass 4 — Client portal

- Portal **login/logout**, session expiry, and **every portal page/action** (downloads, approvals, payments if present).
- Cross-check portal data against backend source of truth.

### Pass 5 — Commercial flows

- **Pricing, quotes, invoices, discounts, tax, totals**, line items, and edge cases (zero amounts, max discounts, currency rounding).
- Compare UI totals to API payloads and stored records.

### Pass 6 — Notifications, logs, audit

- Trigger events that should produce **notifications**; verify delivery UI and backend records.
- Open **logs/audit** views; confirm filters, pagination, and correlation IDs.

### Pass 7 — Integrations and external links

- Exercise **webhooks, third-party APIs, OAuth, email/SMS**, and **external URLs** (no dead links).
- Use safe test modes; never exfiltrate secrets.

### Pass 8 — Responsive layout and content

- Viewports: mobile, tablet, desktop.
- Check **overflow, truncation, modals off-screen**, table horizontal scroll, and touch targets.

### Pass 9 — Failure and resilience

- **Missing data**, invalid IDs, **401/403/404/500** handling, offline/slow network (throttle), and empty collections.
- Confirm user-visible errors are actionable and no silent failures.

### Pass 10 — Full-stack reconciliation

- Re-run a **condensed full-stack sweep** (sample every major route + portal + critical APIs).
- **Compare** to Pass 1–9 logs; flag **regressions** and **unresolved critical/high** items.
- State explicitly which areas were **fully verified** if no issues remain.

## Fix-and-retest loop

When you fix code:

1. Note issue ID and files changed.
2. Retest the **full user flow**, not only the single line changed.
3. Update the defect log **verification** column.
4. Continue the **current pass** from the failure point; do not skip remaining steps in that pass.

## Exit criteria

Stop only when:

- All 10 passes are complete, and
- No **critical** or **high** severity items remain **unresolved**, or
- Remaining items are documented as **accepted gaps** with owner and reason.

## Final report structure

1. Executive summary (pass count, services tested, overall health).
2. Coverage inventory snapshot (from Pass 1).
3. Full defect log table.
4. Regressions detected in Pass 10.
5. Fixes merged this session (with verification).
6. Remaining gaps and incomplete features (actionable next steps).

## Test plan (mandatory sequence)

1. **Coverage inventory** — list pages, routes, services, endpoints; define what each pass must hit.
2. **Repeated pass execution** — run Passes 1–10; each pass uses its primary angle plus the full-stack checklist above.
3. **Defect reporting** — every broken, missing, or incomplete item with severity, location, reproduction, root cause.
4. **Fix and retest** — patch root causes when possible; retest the full affected flow; continue the same pass.
5. **Final reconciliation** — Pass 10 compares against Pass 1–9; list unresolved critical/high items explicitly.

## Pre-output checklist (agent must satisfy before finishing)

- [ ] At least **10 passes** completed
- [ ] **Frontend, backend, and portal** included every pass (or gap IDs logged)
- [ ] **Every link, button, form, route, command, modal, table** in inventory tested or marked gap/incomplete
- [ ] **Missing** features reported as gaps; **partial** features as incomplete
- [ ] **Fix-and-retest** performed for each fix in-session
- [ ] **Running defect log** preserved across passes; regressions called out in Pass 10

Begin Pass 1 now. Do not ask whether to continue after Pass 1 — proceed through Pass 10 autonomously unless blocked by missing credentials or environment.
