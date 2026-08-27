---
name: competitor-research
description: "Research a competitor ERP (Lark, Misa, Base, 1Office…) by driving the user's logged-in session via claude-in-chrome: per-submodule browser_batch deep-dives in parallel tabs, per-submodule research docs + a synthesis doc with .mmd linkage diagrams, sidebar publication, then a mandatory PO interview (adopt vs adapt cho ngách khách hàng hiện tại). Business features only — AI/notification/chatbot are out of scope. Typical Vietnamese triggers: 'research đối thủ', 'quét hệ thống của Misa/Lark/Base/1Office', 'phân tích phần mềm đối thủ', 'benchmark ERP', 'nghiên cứu app chấm công của...'."
---

# Competitor Research — Connext BA

## What

Drives a **live, logged-in competitor system** through the claude-in-chrome MCP and turns what is actually on screen into Connext design input. One run covers ONE competitor module (e.g. Chấm công) and produces:

1. **One research doc per submodule** — `output/research/{Competitor}-{Submodule-Slug}-{YYYY-MM-DD}.md` (e.g. `Misa-WS-Work-Schedule-2026-07-16.md`), written by parallel researcher subagents, each driving its own browser tab.
2. **One synthesis doc** — `output/research/{Competitor}-System-Synthesis-{YYYY-MM-DD}.md`: how the submodules join into one system, mapped against Connext's current design decisions.
3. **Linkage diagrams as separate `.mmd` files** — one per submodule doc (component linkage inside the submodule) + one in the synthesis (linkage between submodules).
4. **Sidebar publication** — a per-competitor subfolder group under Research in `.vitepress/sidebar/research.ts`.
5. **A PO interview** — mandatory closing phase: AskUserQuestion rounds that convert findings into adopt/adapt decisions, recorded back into the synthesis doc.

## Why

Marketing pages lie; a logged-in demo does not. Reading the competitor's real tables, forms, and settings yields evidence-grade data models and business flows that can be compared 1:1 against Connext R&D decisions. The closing interview turns a passive report into recorded PO decisions — the difference between "we looked at Misa" and "we decided what to reuse from Misa for our customer niches".

## When

Invoke when the user is **already logged in** to a competitor system in Chrome and asks to research/benchmark it (see the Vietnamese triggers in the frontmatter). One invocation = one competitor module; run again for another module or competitor. The MCP cannot see the user's already-open tabs — if the prompt has no URL, asking for it is the skill's first action (Phase 1).

**When NOT to use:**
- No logged-in session / only public info needed → `/po-research` (external facts, no browser driving).
- Comparing solution options already gathered → `/rnd`.

## Hard rules (read before phase 1)

1. **Business scope only.** Research nghiệp vụ: data structures, business flows, settings/rules, linkage between screens. SKIP entirely: AI features ("Thêm bằng AI", trợ lý AI), notification, chatbot, chat, user/role/permission admin, system admin, trash. Note their names in the inventory at most.
2. **Read-only on the demo — absolute.** Opening popups/forms/tabs to READ fields is expected. NEVER click Lưu / Gửi / Xóa / Đồng ý / Phê duyệt / Từ chối / Import / Nhập khẩu (final step) / Lấy lại dữ liệu. Close everything with Hủy / X / Escape. If the app shows "Thông tin đã được thay đổi. Bạn có muốn lưu lại không?" → always click **"Không lưu"**. End of run: demo must be byte-identical to how it started.
3. **Vietnamese throughout.** Research + synthesis docs are written **entirely in Vietnamese with thuần-Việt business terminology** — no English terms like "roster", "event store", "rule-based" in the body (write `bảng phân ca`, `kho sự kiện thô`, `quy tắc phân ca`). Keep verbatim only: product names (Lark, Misa…), URLs/screen slugs, and untranslatable technical terms (API, GPS, UUID). **Visible thinking and narration during this skill run in Vietnamese too** — for the main loop AND the researcher subagents (state it in their prompts).
4. **Evidence only.** Write only what was actually seen on screen. Anything not reachable (empty demo data, broken popup) is recorded as *"chưa quan sát được"* — never guessed.
5. **Diagrams are separate `.mmd` files** (per `authoring/srs.md` — no inline ```mermaid): `output/research/diagrams/{competitor-slug}/{submodule-slug}.flowchart.mmd`, referenced from the doc with a `> 📊 Sơ đồ liên kết — …: [link](diagrams/…)` callout. Diagram labels in Vietnamese.
6. **browser_batch for everything.** Batch click → wait → screenshot/get_page_text chains; never single calls when 2+ steps are predictable.

## Rules — what you already have, and what to read

The four `core/` rules (`doc-naming`, `links`, `change-safety`, `operating-behaviors`) and the
project `CLAUDE.md` are already in your context when you start. The `paths:`-gated
rules load themselves as soon as a matching file enters your context — whether the
prompt names that file or you open it — so reading an `SRS.*.md` pulls in
`authoring/srs.md` (kèm template + ví dụ chuẩn) on its own.

Read the list below when the prompt has not yet put a matching file in play, or when
you need a rule for a file type you will not open. **Templates under `template/` are
never auto-loaded** — always read the one for the doc type you are writing.


- `.claude/rules/client/po-output.md` — output docs live under `output/**`.
- `.claude/rules/authoring/srs.md` — `.mmd` conventions for the linkage diagrams.
- `.claude/rules/core/change-safety.md` — sidebar registration is part of Done.

## Process

### Phase 1 — Setup & guard (main loop)

1. **Hỏi user URL trước tiên** (nếu user chưa đưa sẵn trong prompt). `tabs_context_mcp` chỉ thấy tab group riêng của MCP — **không thấy và không tiếp quản được các tab user đã mở sẵn**, kể cả tab đang đăng nhập hệ thống đối thủ. Tab mới do MCP tạo dùng chung Chrome profile nên session/cookie đăng nhập vẫn còn — nhưng skill phải biết đi đâu: prompt user nhập **URL sau đăng nhập** của hệ thống đối thủ (tốt nhất là URL trang chủ module cần quét; kèm URL các màn con nếu user biết). Không đoán URL, không lục lịch sử trình duyệt.
2. Load chrome tools via ToolSearch (one call, comma-separated list), `tabs_context_mcp` (createIfEmpty), create a fresh tab, navigate to the URL from step 1.
3. **Probe**: take one screenshot. If it fails with `Cannot access a chrome-extension:// URL of different extension` → another Chrome extension is blocking click/screenshot/JS; ask the user to pause other extensions (IDM, password manager, dịch trang, ad-blocker) and retry. `navigate` + `get_page_text` + `find` usually still work — usable for recon but NOT for popups, so resolve the conflict before phase 3.
4. Confirm the session is logged in (page title/tenant name), not a login wall. If a login wall appears, ask the user to log in in their own browser window, then re-navigate — never touch credential fields.

### Phase 2 — Recon & scope (main loop)

1. Expand every sidebar/menu group (click group + screenshot; menus are often flyouts that render only on click — read item names from screenshots). SPA submenus may not be real `<a>` links; when clicks are blocked, fall back to guessing routes + `read_page` for `href`s.
2. Build the inventory table: submodule → child screens → URL slugs.
3. Apply Hard rule 1 to strike out non-business items, then **confirm scope with the user** (which submodules, which to drop) before fanning out.

### Phase 3 — Fan-out research (parallel subagents, one tab each)

Launch one `general-purpose` subagent per submodule **in a single message** (they run concurrently). Each prompt must contain, adapted from this template:

```text
Bạn nghiên cứu submodule "{X}" của {Competitor} qua Chrome MCP. Suy nghĩ và narration bằng tiếng Việt.

Setup: ToolSearch "select:mcp__claude-in-chrome__tabs_context_mcp,mcp__claude-in-chrome__tabs_create_mcp,
mcp__claude-in-chrome__navigate,mcp__claude-in-chrome__computer,mcp__claude-in-chrome__get_page_text,
mcp__claude-in-chrome__browser_batch,mcp__claude-in-chrome__read_page" → tabs_context_mcp →
tabs_create_mcp tạo TAB RIÊNG (chỉ dùng tabId này) → navigate {URL}.

Kỹ thuật: gom mọi thao tác qua browser_batch; vì có tab khác chạy song song, TRƯỚC MỖI cụm click
chụp screenshot mới để lấy tọa độ tươi; sidebar tại {tọa độ/anchor đã recon}; extension timeout →
thử lại 1 lần thao tác nhẹ, 3 lần lỗi liên tiếp → dừng và ghi phần đã có.

AN TOÀN TUYỆT ĐỐI: read-only — mở popup/form để đọc field rồi đóng bằng Hủy/X/Escape; KHÔNG BAO GIỜ
click Lưu/Gửi/Xóa/Đồng ý/Phê duyệt/Import; dialog "Bạn có muốn lưu lại không?" → "Không lưu".
Bỏ qua AI/notification/chatbot/phân quyền.

Phạm vi: {danh sách màn con của submodule + điểm cần soi: cột bảng, form Thêm, tab cấu hình,
popup chi tiết, cuộn ngang lấy đủ cột, expand mọi section}.

Trước khi viết phần đối chiếu, đọc nhanh context Connext: {đường dẫn các R&D/feasibility hiện hành}.

Viết file: output/research/{Competitor}-{Submodule-Slug}-{YYYY-MM-DD}.md — TOÀN BỘ bằng tiếng Việt,
thuật ngữ thuần Việt (không "roster"/"event store"; giữ tên riêng + API/GPS/UUID). 4 mục:
(1) Inventory màn hình + vai trò; (2) Cấu trúc dữ liệu suy ra từ UI — chỉ ghi cái THẤY THẬT, thiếu
ghi "chưa quan sát được"; (3) Luồng nghiệp vụ + điểm nối sang submodule khác; (4) Đối chiếu Connext
→ dùng lại / cải tiến / bỏ qua theo bối cảnh {khách hàng}. Markdown: bullet "-", em dash "—",
không mermaid inline, không emoji (trừ callout 📊).

Sơ đồ (bắt buộc): viết output/research/diagrams/{competitor-slug}/{submodule-slug}.flowchart.mmd —
flowchart liên kết các THÀNH PHẦN trong submodule (nhãn tiếng Việt), cú pháp theo authoring/srs.md;
tham chiếu từ doc bằng callout: > 📊 Sơ đồ liên kết {submodule}: [diagrams/...](diagrams/....mmd)

Kết thúc: tóm tắt ≤15 dòng insight + path file. KHÔNG đóng tab.
```

While waiting, the main loop may write the doc for any submodule it already researched itself during recon.

### Phase 4 — Synthesis (main loop)

Read all N submodule docs, then write `{Competitor}-System-Synthesis-{YYYY-MM-DD}.md`:

- Đường ống dữ liệu end-to-end: vai trò từng submodule + bảng "hợp đồng dữ liệu" giữa chúng (bên ghi / bên đọc).
- **Sơ đồ liên kết giữa các submodule**: `output/research/diagrams/{competitor-slug}/system-linkage.flowchart.mmd` + 📊 callout (replaces ASCII fences).
- Map từng tầng/khối sang thiết kế Connext hiện hành (R&D đang có hiệu lực) — mức khớp, khác biệt kiến trúc.
- Trả lời các Open Questions nội bộ mà khảo sát soi sáng được (bảng OQ → cách đối thủ làm → gợi ý).
- Khoảng trống đối thủ không giải → Connext phải tự thiết kế.
- Chừa sẵn mục `## Quyết định PO sau interview` (điền ở phase 6).

### Phase 5 — Publish (main loop)

1. Add a per-competitor collapsed subgroup at the TOP of the Research group in `.vitepress/sidebar/research.ts` (precedent: nhóm "Misa"). Synthesis entry first, then submodule entries.
2. Links to private sources (`output/rnd/**` is srcExcluded) are already covered by the `../rnd/` pattern in `ignoreDeadLinks` (config.mts) — add a pattern only if a new private path appears.
3. `npx vitepress build` must pass; verify the new pages exist in dist.

### Phase 6 — PO interview (main loop — MANDATORY, never skip)

Use AskUserQuestion in two rounds; record every answer.

- **Round A — per submodule**, questions follow the business chain end-to-end: thiết lập/chế độ → cấu trúc dữ liệu → gán người dùng → vận hành hằng ngày. Ví dụ Lịch làm việc: mode ca (cố định/khoán/hiện trường) → quy tắc phân ca theo đối tượng → gắn người vào lịch → điều chỉnh trong ngày.
- **Round B — cross-submodule linkage**: các khớp nối lộ ra từ sơ đồ synthesis, ví dụ lịch làm việc ↔ chấm công ↔ nghỉ lễ ↔ nghỉ phép (nghỉ lễ có đè lịch không, phép nửa ngày ghi vào bảng công thế nào…).
- Standard options per question: **"Dùng lại cấu trúc như {Competitor}"** / **"Cải tiến cho ngách khách hàng hiện tại (vd. Thuận Thành — xây dựng · môi trường)"** / **"Bỏ qua giai đoạn này"** — plus free-text via Other. Batch up to 4 questions per call; multiple calls until both rounds are covered.
- Write the outcomes into synthesis `## Quyết định PO sau interview` (bảng: câu hỏi → lựa chọn → ghi chú).

## Usage example

Phiên Misa 16/07/2026 (module Chấm công) là worked example: recon lộ 4 nhóm sidebar → 3 subagent song song (ATT · Quản lý đơn · Thiết lập, mỗi agent 1 tab) + main loop tự viết WS → 4 doc submodule + 1 synthesis trong `output/research/Misa-*.md` → nhóm sidebar "Misa" trong `research.ts` + pattern `../rnd/` vào `ignoreDeadLinks` → build sạch. (Phiên đó chưa có phase 6 interview và sơ đồ `.mmd` — skill này bổ sung hai phần đó.)

## Output (report back to user)

- Danh sách file đã viết (docs + `.mmd`) và entry sidebar.
- Insight đắt nhất per submodule (≤ 3 dòng mỗi cái) + kết luận synthesis.
- Bảng quyết định PO sau interview + đề xuất bước kế (SRS nào nên viết trước).
- Xác nhận demo không bị ghi dữ liệu.

## Cross-references

- `client/po-output.md` — conventions for files under `output/**`.
- `authoring/srs.md` — `.mmd` syntax + callout pattern for the linkage diagrams.
- `core/change-safety.md` — sidebar entry là một phần của Done.
- `/po-research` — external facts without a logged-in session; `/rnd` — compare solution options.
