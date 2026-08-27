# R&D — APV Request Flows End-to-End Trace and Their Re-modeling as a WFA Node System

## 1. Research Information

| | |
|---|---|
| **Date** | 2026-08-04 |
| **Researcher** | BA (Claude) — per PO brief, new WFA research round |
| **Problem** | The ERP is moving to a no-code direction with WFA as the automation core (n8n-style drag-drop node graph; a change in one module can trigger business logic in another or in itself). APV request flows are the guiding example: users can create request templates, but the business logic behind each request type is fixed in code. Trace the full e2e flow in both repos, then re-model the system as a WFA node graph. |
| **Scope** | 3 flows verified in code: leave request (`nghỉ phép`), overtime request (`xin OT`), attendance correction (`sửa công`). Minimum node set required by PO: field queries as input · switch-case condition gate · field updates per branch · step-based approval with APV parity · plus any additional nodes justified by analysis. |
| **Sources** | `connext-erp-frontend` + `connext-erp-backend`, branch `develop`, read 2026-08-04 |
| **Verdict** | ✅ GO (PO approved 2026-08-04) — every hard-coded behavior in the 3 flows maps to node configuration; no fragment resists the no-code model |

## 2. Executive Summary

- The current system already contains **half of a WFA**: a versioned dynamic form builder, a linear approval chain with ALL/ANY + SLA + CC, and a post-approval action handler. What makes it "fixed" is that **every condition, query, data write, and notification around that chain is TypeScript**, keyed to a closed enum of exactly 4 `postApprovalAction` types.
- The full e2e path is: template builder (3-step wizard, immutable versions) → employee submits from the Đơn từ screen (dynamic form + per-type pre-checks) → `submitRequest` runs a block of per-type hard-coded validations → paid leave reserves balance in a ledger → approval chain advances (ALL/ANY, PIC override, SLA breach cron) → on final approval, an action handler writes domain data (leave records per shift, OT upsert, attendance row update/create); on rejection, the reservation is released.
- Re-modeled, the whole system fits **9 node types**: the 4 the PO specified (Query, Switch, Update Record, Approval) plus 5 additions justified line-by-line from the trace (dynamic Form Trigger, Create Record, Notify, For-each, End/Outcome). Every flow runs in **two phases**: a dynamic form phase (query-bound fields react to input, declarative rules block invalid submissions on the form and are re-evaluated at submit — one definition, two evaluation points) and a flow phase (the Switch re-checks authoritatively against data drift and handles business routing).
- The already-merged `workflow-automation` module (5 steps, 3 triggers, builder + executions UI) is the natural foundation; the gap list is concrete: form trigger, multi-branch switch, Create Record, For-each, an open entity registry, and approval-step parity.

## 3. Context & Problem

Each company runs different policies (different OT forms, different approval chains, different thresholds). Today every variant is backend code. The target: a user configures the entire e2e flow of each request type on a drag-drop node canvas — the WFA module — and changes to policy are edits to a diagram, not code releases.

Success criterion for this research: the 3 real flows, with **all** their conditions and queries as found in code, must be expressible purely as node configuration — and every hard-coded fragment must be accounted for in the mapping.

## 4. References

- Frontend: `libs/hrm/src/pages/settings/approval/` (template wizard) · `libs/hrm/src/pages/request/` (Đơn từ screen, `SubmitRequestDialog.tsx`, `leaveRequestHelpers.ts`) · `apps/main/src/pages/approval/DynamicApprovalForm.tsx` (+ `utils/fieldDataSource.ts`) · `libs/shared/src/services/approval*.ts` · `libs/workflow/` (existing WFA builder/list/executions UI).
- Backend: `libs/hrm/src/modules/approval/` — `approval.controller.ts` (~30 endpoints under `/approval/*`), `approval.service.ts` (`submitRequest` L865, approve flow L1770–2005, reject + unreserve L2229), `approval-action-handler.service.ts`, `approval.sla.scheduler.ts`, `approval.validation.ts`; entities `libs/shared/src/database/entities/approval/` (template, template-version, workflow, workflow-node `START/APPROVAL/END` + `ALL/ANY`, request, action); existing WFA engine `libs/shared/src/{database/entities,modules}/workflow-automation/`.
- Internal docs: `APV/` SRS.ERP.WF.001–008 (documentation of the as-built system).

## 5. E2E Trace — the As-Built Flow

### 5.1 Stage 1 — Template creation & configuration (HR admin)

FE 3-step wizard (`settings/approval/`):

| Step | Configured | Notes |
|---|---|---|
| Basic info | name, category, submitter scope (`ALL` / `CUSTOM` + `appliedEmployeeIds`), link to a leave type | linking a leave type silently sets `postApprovalAction` = `MARK_PAID_LEAVE` or `MARK_UNPAID_LEAVE` (`BasicInfoStep.tsx` L187) |
| Form builder | drag-drop fields `TEXT / NUMBER / DATE / TIME / DATE_RANGE / SELECT / FILE / CHECKBOX / …` + formula fields; `SELECT` may carry a `dataSource` key resolved by the FE adapter registry (USERS, DEPARTMENTS, …) | `LEAVE_PERIOD` is auto-injected when a leave type is linked — not user-addable (`types.ts` L146) |
| Workflow | linear chain of APPROVAL nodes: assignees (user list), structure `ALL`/`ANY`, CC list, SLA value + unit (hour/day/month) | node types are only `START / APPROVAL / END` — no conditions, no branches |

BE: every template save publishes an immutable **template version** (form schema + workflow node set). The template's business effect is one of a **closed enum of 4**: `MARK_PAID_LEAVE`, `MARK_UNPAID_LEAVE`, `CREDIT_OVERTIME`, `ATTENDANCE_CORRECTION` — plus a `fieldMapping` from form field keys to action parameters. Three templates are seeded (leave, late/early, overtime).

### 5.2 Stage 2 — Employee submits (Đơn từ screen)

FE (`SubmitRequestDialog.tsx` + `DynamicApprovalForm.tsx`):

- The dialog branches **per hard-coded action type**: paid leave → fetch balance and display "remaining X days"; `LEAVE_PERIOD` fetches **the submitter's shifts for the chosen date** (`workScheduleService.getMyShiftsForDateRange`) and renders them as checkboxes — requested days = selected ÷ scheduled shifts (half day = 0.5); leave-type rules validated client-side (`validateLeaveTypeRules`); attendance correction pre-checks `checkLeaveConflictForDate`.
- Submit = `POST /approval/requests { templateId, payload }`.

BE `submitRequest` sequence (all in `approval.service.ts`):

1. Template active + submitter authorization (`whoCanCreate`).
2. `validatePayloadAgainstFields` — server-side re-validation against the versioned schema.
3. **Per-type hard-coded validation block**:
   - `CREDIT_OVERTIME` → `validateOvertimeNotOverlapping` (requested OT window vs work schedule); params resolved via `fieldMapping` with a fragile fallback that matches "the first `DATE` field, the first two `TIME` fields" when keys go stale after a version bump;
   - `ATTENDANCE_CORRECTION` → corrected in/out within the day's shift window (`validateAttendanceCorrectionPayload`), `checkSameDayConflict` (an open request already covers the date), `checkCorrectionConflictsWithLeave`;
   - leave → `resolveLeaveContext` (recompute requested days from shifts), `validateLeaveHasShifts`, `validateSelectedShifts`, `checkLeaveOverlap`, `validateLeaveTypeRules`, then balance check `getLeaveBalance(...).remaining`.
4. Paid leave → `ledgerService.reserveStandalone` — **days reserved at submit time**.
5. Request persisted: `requestNumber` (`YYYYMMDD` + 4-digit seq), a frozen `nodeSnapshot` of the workflow, pointer to the first APPROVAL node, computed `currentSlaDueAt`, status `IN_PROGRESS` (auto-`APPROVED` when the chain has no approval node). Audit-logged.
6. Notification `approval.turn` to the first node's assignees; CC users recorded on the request.

### 5.3 Stage 3 — Approve / Reject

- `approveRequest`: assignee check with **PIC override** ("duyệt thay" — a PIC approving a node they are not assigned to satisfies it at once, so an inactive assignee cannot block forever); saves an `ApprovalAction` row; `ALL` waits for every assignee (partial state emits `approval.node_partially_approved`), `ANY` advances immediately; advance = next node + fresh SLA, or end = `APPROVED` + `endedAt` → `actionHandler.handleApproval`.
- `rejectRequest` → `REJECTED` + **release the paid-leave reservation** + notify.
- SLA: hourly cron flags `isSlaBreached` + overdue digest notifications; no auto-reject yet (BullMQ delayed jobs planned per code comment). Bulk approve/reject endpoints exist.

### 5.4 Stage 4 — Post-approval data updates (`approval-action-handler.service.ts`)

`resolveParamsWithFallback` maps form values → params (same type-matching fallback), then a `switch (action.type)`:

| Action | Writes |
|---|---|
| `MARK_PAID/UNPAID_LEAVE` | one leave attendance record **per selected shift**; `date_range` mode iterates days **skipping holidays and days without shifts**; `consumeLeaveDay` debits exactly the reserved fraction (selected ÷ scheduled) |
| `CREDIT_OVERTIME` | `upsertOvertimeRecord(date, start, end)` tagged with the request id |
| `ATTENDANCE_CORRECTION` | **updates** the day's regular attendance row (overnight checkout +1 day handled) or **creates** a new row (`source WEB`) when none exists; leave rows on the same day untouched |

All handlers are idempotent (skip when records for this request already exist).

### 5.5 Hard-coded inventory — what WFA must turn into configuration

1. Business effects = closed enum of 4 `postApprovalAction` types; a new request type with a new effect requires backend code.
2. Every submit-time validation is an `if → throw` block keyed to the action type.
3. `LEAVE_PERIOD` is a bespoke composite field hard-wired to the work-schedule service on both FE and BE.
4. `fieldMapping` is brittle — the fallback resolves parameters by field type position.
5. FE duplicates validations the BE re-runs (balance, leave rules) — two sync points.
6. Reserve/consume/release ledger logic exists only for paid leave, embedded in submit/approve/reject code paths.
7. Notification points are fixed in code.
8. The workflow itself is a linear approval chain only — no conditions, branches, or data writes inside it.

## 6. Node-Set Options

Common scoring criteria: covers the 3 traced flows purely by configuration · operable by a non-technical admin · distance from the merged `workflow-automation` code · per-company extensibility.

- **Option A — PO minimum only (4 nodes: Query, Switch, Update, Approval).** Fails coverage: leave approval **inserts** rows (one per shift) and correction may create a row — Update cannot express inserts; there is no user entry point (no form trigger) and no iteration for date-range leave. Fit: low.
- **Option B — 4 + 5 additions (recommended, detailed below).** Full coverage of all traced behavior; every addition has direct trace evidence and industry precedent; builds on both existing assets (WFA engine + APV form engine). Fit: high.
- **Option C — full BPMN (parallel gateways, sub-flows, DMN).** Exceeds what any traced flow needs; heavy for non-technical operators. Keep as a later extension path. Fit: low for v1.

## 7. Recommended Node Set & Flow Simulations (Option B)

### 7.1 Node set — 9 types

| # | Node | Origin | Justification (mechanism · trace evidence · precedent · cost) |
|---|---|---|---|
| 1 | **Query** | PO minimum | fetch fields as flow input (balance, shifts of date, monthly OT, attendance row) — every hard-coded validation begins with such a query |
| 2 | **Switch (multi-branch condition)** | PO minimum | two roles: (a) **authoritative re-check** of form-validated conditions against data drift between submit and decision; (b) **business routing** — tiered policies (thresholds → extra approval steps), post-approval variants |
| 3 | **Update Record** | PO minimum | consume/release balance; correct in/out on an existing row |
| 4 | **Approval (stepwise)** | PO minimum | APV parity: assignees, `ALL`/`ANY`, CC, SLA + breach flag, PIC override; outcome branches Approved/Rejected replace the fixed code paths |
| 5 | **Form Trigger (dynamic)** | addition | human-initiated trigger carrying a **dynamic form** rendered at an **attach point** in the business module (Đơn từ screen), with three declarative capabilities (§7.3): **query-bound fields** with parameter dependencies (pick a date → the bound query "my shifts of that date" re-runs → options re-render), **live validation rules** evaluated in-form and re-evaluated server-side at submit (one definition, two evaluation points — invalid submissions never start a run), and computed display fields. Evidence: all of Stage 2; `LEAVE_PERIOD` and `dataSource` SELECT are this primitive, hard-coded. Precedent: n8n Form Trigger, ServiceNow record producer. Cost: APV's form schema + renderer already exist — lift, not build |
| 6 | **Create Record** | addition | leave approval inserts N rows; correction creates when none exists; OT upserts. Distinct from Update (ServiceNow precedent: Create Record vs Update Record) |
| 7 | **Notify** | addition | `approval.turn` / partial / result notifications are fixed calls today; the node already exists in the merged WFA module |
| 8 | **For-each** | addition | iteration option on Create/Update over a Query result set — date-range leave loops days × shifts, skipping holidays and no-shift days |
| 9 | **End/Outcome** | addition | terminal node setting request outcome + user-facing message; every rejection reason today carries a distinct localized message |

Deliberately **not** a node: the paid-leave reserve → consume/release pattern — expressible as three Update nodes (main path / Approved branch / Rejected branch) against the ledger entity. Whether a dedicated Reservation node earns its place is an open question (§10).

### 7.2 Flow simulations

> 📊 AS-IS vs TO-BE diagrams, one pair per flow:
> - Leave: [leave-request.as-is](diagrams/apv-wfa/leave-request.as-is.flowchart.mmd) · [leave-request.to-be](diagrams/apv-wfa/leave-request.to-be.flowchart.mmd)
> - Overtime: [overtime.as-is](diagrams/apv-wfa/overtime.as-is.flowchart.mmd) · [overtime.to-be](diagrams/apv-wfa/overtime.to-be.flowchart.mmd)
> - Correction: [attendance-correction.as-is](diagrams/apv-wfa/attendance-correction.as-is.flowchart.mmd) · [attendance-correction.to-be](diagrams/apv-wfa/attendance-correction.to-be.flowchart.mmd)

Every TO-BE flow runs in **two phases**, per the dynamic-form model detailed in §7.3: a **form phase** (no run exists yet — query-bound fields react to input, live rules block invalid submissions on the form, submit re-evaluates the same rules server-side) and a **flow phase** (the run starts; the Switch acts as the authoritative re-check against data drift plus business routing).

**Leave request (TO-BE):**
- *Form phase:* form opens at the HRM → Đơn từ attach point; leave-type options come from the bound query "my granted types + remaining"; **picking a date re-runs the bound query "my shifts of that date"** and renders shift checkboxes; live rules (requested ≤ remaining, notice days) block on the form with instant messages; submit re-evaluates the same rules — an invalid submission never starts a run.
- *Flow phase:* Query (balance · scheduled shifts · overlapping requests) → Switch (authoritative re-check — anything drifted since submit → End Fail with reason) → Update (reserve balance) → Approval (direct manager, ALL, SLA) → Rejected: Update (release) → Notify → End(Rejected) · Approved: For-each selected shift → Create (leave record) → Update (consume reservation) → Notify → End(Approved).

**Overtime (TO-BE):**
- *Form phase:* picking a date pulls bound queries "my shifts of that date" + "OT total this month"; the form displays shift windows and current usage; live rule blocks an OT window overlapping a shift.
- *Flow phase:* Switch = drift re-check **plus company-specific routing** — over-monthly-cap routes through an extra Approval step (routing is a business decision, so it stays in the flow, not the form); Approved → Create/Update OT record. *A company with a different OT policy edits form fields, rules, and branches — no code.*

**Attendance correction (TO-BE):**
- *Form phase:* picking a date pulls the day's attendance row (current in/out shown), shift window, leave records, and open requests; live rules (within shift bounds · not on approved leave · no open same-day request) block on the form.
- *Flow phase:* drift re-check → Approval → Approved → Switch (row exists → Update in/out · none → Create row) → Notify → End.

**Coverage check:** every condition and query listed in §5.2–§5.4 appears exactly once as logic — as a declarative form rule and/or a Switch re-check reading the **same registered query source** (the dual appearance of decision-time checks is by design, §7.3); every data write appears as exactly one Create/Update node. No unaccounted rows remain.

### 7.3 The dynamic form in WFA — how "pick a date → your shifts appear" works

Today this behavior is a bespoke widget: the `LEAVE_PERIOD` composite calls `getMyShiftsForDateRange` whenever the date changes, and the balance banner calls `getLeaveBalance` — both hard-wired to the leave flow on FE and BE. In WFA, the Form Trigger's form definition carries three **declarative** capabilities that generalize it:

1. **Query-bound fields with parameter dependencies.** A field declares: `source` = a registered form data source (the same registry the Query node uses), `params` referencing sibling field values (e.g. `date: ${form.date}`), `context` = the submitter. The form runtime tracks the dependency graph: when `form.date` changes → re-run the bound source → re-render the options (shift checkboxes). `LEAVE_PERIOD` stops being a special field type — it becomes an ordinary date field + a multi-select bound to `work_schedule.my_shifts(date)`. Owning modules expose sources through the entity/query registry (declared params + row shape); the form resolves them through one generic endpoint, submitter context enforced server-side.

2. **Declarative validation rules — one definition, two evaluation points.** A rule is an expression over form values + bound-query results (e.g. `requested_days <= balance.remaining`, minimum notice days). The same rule definition runs (a) **live in the form** for instant feedback while filling, and (b) **again server-side at submit** — because data can drift between form-open and submit (exactly why today's BE re-checks what the FE already checked). This removes the current FE/BE duplication: one definition, evaluated twice, no logic drift.

3. **Computed display fields** — formulas over form values + source results ("requested 1.5 days · remaining 3") — carried over from APV's existing formula fields.

**Boundary with the workflow (resolves Open Question 2):** form rules guard *input validity* for UX; the **Switch node remains the single authority for business branching**. Checks that must hold at decision time (the balance check) appear in both layers by design — soft and instant on the form, authoritative in the flow — but both read the **same registered query**, so the logic lives once. The alternative — dry-running the first flow segment on every field change — was considered and rejected for v1: chattier, requires an engine dry-run mode, and adds no UX benefit over rules bound to the same sources.

### 7.4 Gap vs the merged `workflow-automation` module

| Already built (`develop`, BE + FE) | Missing for this simulation |
|---|---|
| 5 steps `QUERY / CONDITION / APPROVAL / UPDATE / NOTIFY`; triggers `MANUAL / SCHEDULE(cron+tz) / EVENT`; builder canvas + per-node config forms; list + executions screens; `DRAFT→ACTIVE→INACTIVE→ARCHIVED` + version int | **Dynamic Form Trigger** (MANUAL carries no form — `triggerConfig` union has only Schedule/Event): query-bound fields with dependencies + **declarative form-rule engine evaluated in-form and at submit** · **Switch** (CONDITION is binary with fixed `conditionTrue/FalseStepId` pointers) · **Create Record** · **For-each** · entity/query registry is a closed 4-value enum (`PRODUCTION_SALE_ORDER`, `PRODUCTION_EXECUTION_ORDER`, `USER`, `DEPARTMENT` — no leave/OT/attendance/work-schedule sources for forms or queries) · approval-step parity (ALL/ANY, CC, PIC override, SLA breach flag) · the "my pending approvals" inbox APV users already have |

## 8. Next Steps

1. ✅ PO approved the direction (2026-08-04).
2. `/po-brief-writer` for the WFA module — the §10 open questions feed the brief interview.
3. After the brief: doc-set layout table (screen-first, per `authoring/srs-layout.md`) → PO gate → author the WFA doc set; the APV replacement roadmap runs as its own track.

## 9. Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Form engine with query-bound fields is the largest new block; each query source needs a contract from the owning module | High | High | v1 registry limited to the sources the 3 flows need (work schedule, leave balance, attendance row, OT records); grow per business case |
| Duplicated validation (form-level vs in-flow Switch) recreates today's FE/BE double-maintenance | Medium | High | decide the boundary early (open question §10.2) — one source of truth for each check |
| Non-technical admins cannot build graphs from scratch | Medium | High | ship the 3 traced flows as editable seeded templates (APV already seeds 3 templates — same pattern) |
| `fieldMapping`-style brittleness re-imported into node config | Medium | Medium | node parameters reference form fields by stable field id, validated at publish time — no type-position fallback |
| In-flight APV requests during migration | High | Medium | freeze APV template creation, drain open requests on APV, route new submissions to WFA (separate roadmap) |

## 10. Open Questions

- [ ] **Reservation mechanism:** three Update nodes on the ledger entity across branches (recommended — keeps the node set minimal) or a dedicated Reserve node?
- [ ] **Pre-submit validation placement:** analysis in §7.3 recommends declarative form rules bound to registered query sources, evaluated live in-form AND re-evaluated at submit; the Switch stays the business authority. Confirm this model (the dry-run-flow alternative was rejected for v1).
- [ ] **v1 entity registry:** proposed — leave balance, leave record, attendance record, OT record, work schedule (sufficient for the 3 flows). Confirm?
- [ ] **APV in-flight migration:** freeze-and-drain acceptable, or must open requests be transplanted?
