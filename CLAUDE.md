# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

"주간 업무 보고 도구" (Weekly work-report tool). Confirmed spec lives in [pdr.md](pdr.md). The frontend is a **single self-contained file**: [index.html](index.html) — HTML + CSS + one inline IIFE in `<script>`, no build/bundler, no npm deps. But data is **shared in real time via Supabase** (cloud Postgres), not localStorage — multiple employees open the same file and see the same data.

There is no build/lint/test toolchain. To verify JS syntax quickly:
`node -e "const fs=require('fs');new Function(fs.readFileSync('index.html','utf8').match(/<script>([\s\S]*?)<\/script>/)[1]);console.log('OK')"`

## Backend (Supabase)

- Project ref `wnbmofggzzrhegdztmlo` (org `iqryafvdpxbttfarwiwg`). The project also hosts **unrelated tables** (products, sales, users, …) for a different app — do not touch them.
- This app owns: table `public.weekly_reports` (`week_id` pk, `title`, `sections` jsonb, `reviewers` jsonb, `checks` jsonb, `updated_at`) and `public.wr_config` (single-row table holding the shared `access_code`).
- **Security model — access code, not embedded.** Both tables have RLS enabled with **no policies**, so the anon/publishable key gives zero direct table access. All reads/writes go through `SECURITY DEFINER` RPCs that validate the code first: `wr_list`, `wr_save_content`, `wr_set_check`, `wr_delete_all`. The validator `wr_check` is internal-only (EXECUTE revoked from anon/authenticated/public). So a leaked file alone is useless without the code.
- To change the access code: `update public.wr_config set access_code = '...' where id = 1;` (then re-share the new code).
- The frontend embeds `SB_URL` + the **publishable** key `sb_publishable_...` (safe to ship; it is not the service-role key).

## Frontend data flow

- Shape per week (mirrors the table row):
  ```
  { title: "경영지원본부",                        // 대제목
    sections:  [ { name, done, todo }, ... ],     // 소제목 행 (default ["재무팀"])
    reviewers: [ { id, name }, ... ],             // 검토자 목록, 추가/삭제 가능 (default 3)
    checks:    { <reviewerId>: bool } }            // 검토자별 순차 체크 (key = reviewer id)
  ```
  `done` = 지난주 업무추진사항, `todo` = 이번주 업무계획. Reviewers (formerly fixed 파트장 A/B/C) are now a per-week editable list; `checks` is keyed by `reviewer.id` (dynamic ids like `r1`, `r17ab…`). Sequential turn = first reviewer whose id isn't checked; all-checked → email draft. Reviewer list is saved via `wr_save_content` (content side), individual checks via `wr_set_check` — still split to avoid clobbering.
- **Gate**: on load a passcode overlay calls `wr_list`; success caches the code in `sessionStorage` (`wr_code`) and starts the app.
- **Writes**: content edits debounce into `wr_save_content` (title+sections only). Checks go through `wr_set_check` (one lead at a time) — deliberately split so a writer saving text never clobbers someone else's check, and vice-versa.
- **Live sync**: `poll()` re-fetches every `POLL_MS` (5s). `mergeRows` skips overwriting the section/title you are *currently editing* (`isEditingCurrent`) so your caret/text isn't lost; checks always reflect the server. Conflicts are last-write-wins (fine because realistically only 재무팀 writes, others just check).
- **초기화** now deletes ALL shared rows (`wr_delete_all`) — affects every user, hence the strong confirm. There is no localStorage anymore.

## Week identity — the core convention

A week is identified by a string ID `YYMMDD~YYMMDD` = that week's **Monday~Friday** (e.g. `260608~260612`). All week math derives from this:
- `mondayOf(date)` snaps any date to its Monday (Sunday counts as the prior week).
- `weekIdOf`, `shiftWeekId(id, ±n)`, `mondayFromWeekId`, `monthKeyOf` all round-trip through this format. If you change the ID format, every one of these breaks.
- The left tree groups weeks by year → month using `mondayFromWeekId` / `monthKeyOf`.

## Behaviors that carry real logic

- **Current-week detection** — on load, `weekIdOf(new Date())` is the active week.
- **Next-week carry-over** (`createNext`) — copies each section's `todo` into the new week's **both** `done` and `todo` (title + section names preserved, checks reset). This double-copy is intentional per user request.
- **Sequential check** — `currentTurnIndex` returns the first lead not yet checked; only that lead's button is enabled (A→B→C). `allDone` = all three checked.
- **All-done → email draft** — when `allDone`, the email panel appears with a draft built per-section; sending stays manual (`mailto:` / clipboard). Never auto-send.
- **Excel export** (`buildXlsx`) — generates a real `.xlsx` with **no library**: builds the OOXML parts then zips them with a hand-rolled STORE-method ZIP (`zipStore` + `crc32`). Columns: 구분 / 지난주 업무추진사항 / 이번주 업무계획, one row per section. If you touch this, keep entries UTF-8 (flag bit `0x0800`) and the CRC/offset bookkeeping intact, or Excel rejects the file.
- **Monthly summary** — aggregates all weeks sharing `monthKeyOf`.

## Out of scope (PRD §4) — do not add

Voice/recording, automatic email sending (draft only), attachments/comments/notifications, login or permission management (Notion sharing covers it), charts/dashboards.
