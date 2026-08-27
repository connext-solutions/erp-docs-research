# Workflow Automation Engine — Feasibility Study & Proposal

**Audience:** Connext Solutions — Product + Engineering (internal)
**Author:** BA / PO workspace
**Date:** 25/06/2026
**Version:** 1.0
**Source design:** `materials/erpdev-Workflow Automation Engine - Architecture Design` (v2.0, Jun 2026)
**Status:** Recommendation — pending go/no-go

> Internal technical proposal. Unlike the Vietnamese DongBac client proposals in this folder, this doc keeps technical terms (it is the SRS/BRD carve-out audience, not a stakeholder-facing doc). A condensed Vietnamese BOD summary can be cut from §1 + §8 on request.

---

## 1. Recommendation summary

Build the Workflow Automation Engine **as an evolution of the existing Approval module**, not as a new system. Four decisions frame this proposal:

| Decision | Choice | Rationale |
|---|---|---|
| **Builder persona** | Connext BA / System Admin builds + parameterizes per tenant; DongBac managers only **trigger, approve, and tweak template parameters** | Variable templating + branching logic is programming-adjacent. The personas with the most pain (HR/Finance/Contractor managers) are department heads, not automation engineers. Template-led keeps adoption realistic. |
| **MVP scope** | **Internal engine first** (query / condition / approval / update / notify over ERP modules + scheduled & event triggers). External connectors (Google Sheets / Gmail / chat) **deferred to Phase 2** | Matches the source design's own phasing (webhook = Phase 2, external = Phase 3). Connectors are perpetual ops cost (OAuth, rate limits, secrets) and must be justified per real need. |
| **Relationship to Approval** | **Extend / absorb** the Approval module into the engine; `approval` becomes one step type among several | Avoids two overlapping systems, drift, double maintenance, and a forced migration. ~40% of the engine already exists here. |
| **Pilot** | **HRM — leave / OT / contract** | Closest to what the Approval module already does → lowest new-step risk, fastest credible win, exercises trigger + condition + approval + update + notify on familiar ground. |

**Feasibility verdict:** **Technical = HIGH** (identical stack, ~40% built). **Product/UX = MEDIUM**, fully mitigated by the template-led operating model. **External-connector vision = feasible but deliberately deferred** — it is the payoff phase riding on an internal engine that must come first.

---

## 2. What we already own vs. what we build

The source design's stack — NestJS, TypeORM, PostgreSQL, React + `@dnd-kit`, BullMQ/Redis, multi-tenant `tenant_id`, AWS — **is the Connext stack**. The Approval module already implements a large share of the engine.

| Engine capability (per source design) | Status in Connext today | Work |
|---|---|---|
| Visual template/workflow builder, node ordering | ✅ Approval template builder | Generalize UI to canvas |
| Approver resolution (user / role / department / submitter-picked), ANY/ALL, SLA + fallback | ✅ Exists | Reuse as the `approval` step type |
| Version freeze on submit, full audit trail, `organId` isolation | ✅ Exists | Reuse |
| **`condition`** step (data-driven if/then branching) | ❌ Approval is linear, no branching | **Build** |
| **`query`** step (read other modules' data) | ❌ | **Build** (with table-level RBAC) |
| **`update`** step (write back to ERP tables) | ❌ (only hardcoded post-actions, e.g. CREDIT_OVERTIME) | **Build** (idempotent) |
| **`notify`** step (multi-channel) | ⚠️ In-app notification only; **no email/SMTP** | **Build** email driver; channels later |
| **Scheduled** trigger (cron) | ⚠️ Only `@Cron` SLA polling | **Build** as a first-class trigger |
| **Event** trigger (record changed in another module) | ❌ | **Build** (event bus / outbox) |
| Durable async **execution engine** (`workflow_executions`, `step_executions`, BullMQ worker) | ❓ Queue infra to confirm/add — currently no general job queue | **Build** — the hardest correctness work |
| **Execution monitor** UI (run history, failure point) | ❌ | **Build** |
| `formula` / `webhook` / `subworkflow` / external connectors | ❌ | **Phase 2–3** |

**Net:** the engine is a generalization of code already in production, not greenfield. The genuinely new and hard part is the **durable execution layer + data-touching steps (`query`/`update`) with security**, not the drag-drop UI.

---

## 3. Problems solved, per persona

The engine sorts personas into **builders** (few — Connext-side), **approvers/triggers** (managers), and **beneficiaries** (frontline, whose manual work disappears).

| Persona | Pain today | What the engine removes | Pain pt |
|---|---|---|---|
| HR Manager | Manual Excel consolidation across 5 sites; contract expiry tracked by hand; no rate-change alerts | Scheduled "contract expiry −30d → notify + start renewal"; onboarding as a multi-step flow; month-end attendance auto-rollup | P1, P5 |
| Finance Manager | Paper payment approval hides budget overruns; tax/budget known only at month-end | Payment → budget query → condition (over cap?) → tiered approval → disburse, on phone, audited | P3, D4 |
| Department Manager | Leave/OT via Zalo, no audit; OT bottleneck at peak | Triggered approval flows with GPS + timestamp; auto-escalate stale approvals | P5, D2 |
| Contractor Coordinator | Roster reconciliation ~1 day/week; production-vs-pay fusion 2–3h/payout | Scheduled reconciliation: attendance + MES output → flag mismatch → approve payment | P2, P5 |
| Export Coordinator | Document bundle assembly manual; farm→container trace by hand | Order-state flow; traceability auto-assembled; "docs incomplete → block customs step" | P2 |
| Accountant | Payroll fusion from attendance + lương khoán by hand | Attendance → OT → allowance auto-feed with checkpoints | P3 |
| BOD / Executive | 10-day report latency; no cross-module view | Does not build — receives the 30-second outcomes (D5): faster approvals, real-time status | D5 |
| System Admin | Tenant onboarding manual; global rate update per-tenant | The most realistic power-builder: tenant provisioning + rate rollout as workflows | — |
| Staff / Outsource Worker | — | Beneficiaries only — faster responses; never touch the builder | — |

---

## 4. Operating model (who does what)

The template-led model is the core risk mitigation. Three surfaces, three audiences:

1. **Template gallery (primary surface, manager-facing).** Pre-built, parameterized workflows. A DongBac manager picks "Leave approval — 2 levels", sets *who approves* and *SLA*, and activates. No logic authoring. This is where 90% of usage lives.
2. **Blank drag-drop canvas (power surface, Connext BA / System Admin).** Authors new workflows, defines branching + variables + which tables a workflow may touch. Tenant-scoped, permission-gated.
3. **Execution monitor (operations surface).** Run history, current state, failure point + reason. Used by whoever owns the workflow.

This directly answers the "non-technical builder" risk: **non-technical users consume templates; technical users author them.**

---

## 5. Fundamentals a manager must understand (training scope)

Even template-consumers must grasp these. The list also bounds the training cost.

| # | Concept | Difficulty for non-tech user |
|---|---|---|
| 1 | **Trigger** — manual / scheduled / event ("when does it fire?") | Easy |
| 2 | **Step types** — query, condition, approval, update, notify | Moderate |
| 3 | **Variables / `{{templating}}`** — passing data step-to-step | **Hard — author-only** |
| 4 | **Conditional branching** — true/false routing, logic gates | **Hard — author-only** |
| 5 | **Approvers** — user/role/dept/chain, ANY vs ALL, SLA + fallback | Moderate (already learned in Approval) |
| 6 | **Execution state + monitoring** — read the run log, find the failed step | Moderate |
| 7 | **Versioning / freeze** — edits don't change in-flight runs | Easy |
| 8 | **Permissions** — who can create/edit/execute/approve | Easy |

Concepts 3 and 4 stay on the author side (Connext BA / Admin); managers operate 1, 2 (approval/notify), 5, 6, 7. This keeps the manager-facing learning curve to "configure a template + read a run log."

---

## 6. Workflow catalog by module

`T` = trigger (M=manual, S=schedule, E=event). ★ = high-value/low-complexity. Pilot set in **HRM**.

### HRM (pilot module)
| Workflow | T | Steps | Pain |
|---|---|---|---|
| ★ Leave / OT request → approval → balance + payroll feed | M | approval → update → notify | P5, P3 |
| ★ Contract expiry −30d → renew/terminate decision | S | query → condition → approval → notify | P5 |
| New-hire onboarding checklist (HR + IT + dept) | M/E | approval(chain) → update → notify | P1 |
| Probation end → confirm/terminate | S | query → condition → approval | P5 |
| Seasonal contractor roster intake → verify → activate | M | query → approval → update | P2 |
| Month-end attendance finalize → lock → notify payroll | S | query → update → notify | P1, P3 |

### PM
| Workflow | T | Steps | Pain |
|---|---|---|---|
| Task completed → roll up parent progress | E | update → notify | P1 |
| Milestone overdue → escalate to PM lead | S | query → condition → notify | P5 |
| Project needs labor → request contractors from HRM | M | approval → notify (cross-module, D1) | P1 |
| Risk status → High → notify stakeholders | E | condition → notify | P5 |

### MES / Production
| Workflow | T | Steps | Pain |
|---|---|---|---|
| ★ Harvest confirmed → create production order → update inventory | E | query → update → notify (D1 flagship) | P2, P1 |
| QA classification A/B/C → fail → block + notify | E | condition → approval → notify | P2 |
| Material request from farm → warehouse check → fulfill/approve | M | query → condition → approval → update | P4, P1 |
| ★ Cold-storage expiry countdown → alert → markdown/move | S | query → condition → notify | P4 |
| Container shipped → assemble traceability bundle (lô→box) | E | query → update | P2 |

### FM
| Workflow | T | Steps | Pain |
|---|---|---|---|
| ★ Payment request → budget query → condition → tiered approval → disburse | M | query → condition → approval → update | P3, D4 |
| Advance (tạm ứng) overdue → remind → escalate | S | query → condition → notify | P3 |
| Supplier invoice → 3-way PO match → pay/flag | E | query → condition → approval | P3 |
| Budget cap 80% reached → alert owner | E/S | query → condition → notify | P3 |
| Month-end tax obligation calc → review → file reminder | S | query → formula → notify | P3 |

**Where the third-party / n8n vision lands (Phase 2):** it is **not** a separate set of workflows. The `notify` step gains channels (Gmail / Zalo / chat) and a `webhook` / Google-Sheets step appears — riding on the *same* workflows above. Example: "payment approved → append a row to the BOD's Google Sheet"; "cold-storage alert → Zalo group message." Connectors are a layer added to existing flows, not new flows.

---

## 7. Risks & mitigations

| # | Risk | Severity | Mitigation |
|---|---|---|---|
| 1 | Two overlapping engines (new vs Approval) | High | **Extend Approval** (decision locked). `approval` = one step type. |
| 2 | "Non-technical builder" doesn't materialize → tool unused | High | **Template-led operating model** (§4); Connext authors, managers consume. |
| 3 | `query`/`update` against arbitrary tables = tenant-data manipulation path | **Critical** | Table-level RBAC on what a workflow may read/write; this is MVP, not Phase 3. Source design correctly flags formula injection + tenant leakage as CRITICAL. |
| 4 | Workflow fails mid-run → half-applied ERP writes | High | Idempotent `update` steps + `step_executions` audit + compensating logic. The hardest correctness work — budget for it. |
| 5 | External connectors = perpetual ops liability (OAuth, rate limits, breakage) | Medium | Deferred to Phase 2; each connector justified against a real DongBac need. |
| 6 | Effort optimism (source says ~22 weeks total) | Medium | Plausible for the *internal* engine on the Approval base; external vision adds on top. Stage-gate per phase. |
| 7 | Queue/execution infra may need standing up | Medium | Confirm BullMQ/Redis availability early; it is standard and assumed by the design. |

---

## 8. Phased roadmap

| Phase | Scope | Outcome | Rough effort |
|---|---|---|---|
| **P0 — Pilot (HRM)** | Generalize Approval → engine core: trigger (manual + schedule), `condition`, `update`, `notify`(in-app + email), execution monitor. Ship leave/OT + contract-expiry workflows. | One real automated flow end-to-end; validates the durable execution + monitor on familiar ground | ~8 weeks (source MVP) |
| **P1 — Internal engine breadth** | `query` step + table-level RBAC; event triggers; extend to FM (payment) + MES (harvest→production); template gallery | Cross-module automation live for the highest-pain flows (P2, P3) | ~6 weeks |
| **P2 — Connectors (the n8n layer)** | Email/SMTP hardened, then Google Sheets / Gmail / chat connectors + outbound `webhook`; `formula`; dry-run | Managers connect ERP to external services — the stated vision | ~8 weeks |
| **P3 — Advanced** | Parallel branches, subworkflow, advanced retry, workflow versioning UI | Mature engine | as needed |

**Migration:** run engine beside the current Approval flows, migrate non-approval simple flows first, then approval flows module by module, deprecate legacy paths after a parallel-run window (mirrors the source design's migration plan).

---

## 9. Open questions (to further back the research)

1. **Queue infra** — is BullMQ/Redis already provisioned in the backend, or does the durable execution layer need standing up first? (Decides P0 start.)
2. **Event source** — do the ERP modules already emit domain events (e.g. "harvest confirmed"), or do we add an outbox/event bus? (Gates event-triggered workflows.)
3. **`update`-step blast radius** — should writes be limited to a curated allow-list of tables/columns per tenant, or open with RBAC? (Security posture.)
4. **First external connector** — when P2 arrives, which single connector has a real DongBac pull: Google Sheets (BOD dashboards), Gmail (external partner email), or Zalo (field staff)? Picking one avoids building three.
5. **Pilot success metric** — what proves P0? e.g. "% leave/OT approvals fully on-system with audit" or "approval cycle time reduced from X to Y."
6. **Licensing/positioning** — is this a per-tenant premium capability (GĐ3 "automation" tier) or baseline? Affects how much self-serve UI investment is justified.

---

## 10. Next steps

1. Confirm the four framing decisions (§1) with Product.
2. Answer the open questions in §9 (esp. queue infra + event source).
3. POC: generalize one Approval template into the engine core and run the **HRM leave/OT** flow end-to-end with the execution monitor.
4. If POC holds, write the engine SRS (`SRS.ERP.WF.*`) extending the Approval specs, and a BRD anchoring the manager-facing value to P1–P5.

---

*Connext Solutions — internal feasibility study. Built on the existing Approval module foundation.*
