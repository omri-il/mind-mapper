# Mind-Mapper - history

## Moved from CLAUDE.md (2026-12-05)

## Status
- **Phase 1 ✅ DONE & verified** (9/9 smoke checks, 0 console errors): RTL mapping, colors, emoji,
  2 themes, save/load + drawer, autosave, export PNG/SVG/JSON/MD/OPML, import, direction toggle.
- **Phase 2 ✅ DONE & verified live**: AI map from a prompt, from pasted text (grounded), and
  expand-a-branch. Front-end `js/ai.js` + AI modal; backend `server/` Express Gemini proxy
  (`gemini-3.5-flash`, flat-list `responseSchema`, CORS allow-list, rate limit, `/api/health`).
  Verified end-to-end in the browser against real Gemini (generate + expand).
- **Phase 3 ✅ DONE & verified**: full-screen presentation mode (`js/presentation.js`) — DFS step
  walk, smooth zoom-to-each-idea (`mm.presentFocus`), current-node highlight, caption + counter,
  arrow/space/Esc keys, editing locked, fullscreen. (Progressive collapse/reveal was dropped — it
  tripped mind-elixir's `refresh()`; we use a zoom tour over the fully-expanded map instead.)
- **Phase 4 ⏳** Real-time co-editing. **Phase 5 ⏳** Stylus ink.
- Full roadmap: `C:\Users\omrii\.claude\plans\that-can-also-support-elegant-papert.md`.

## Where we left off (session close)
- **Done & live:** Phases 1–3 (core RTL mapping, AI generate/expand/paste-text, UX overhaul with
  grab-pan + fluid zoom + unified sidebar, RTL off-screen fix, node-drag polish, presentation mode).
  All verified by the Playwright suites above; live at https://mindmap.omri-iram.co.il.
- **Next session — Phase 4: real-time co-editing** (Yjs + a y-websocket service on the VPS, share
  via `?room=`, presence/cursors). Biggest/most infra-heavy phase; spike the mind-elixir↔Yjs binding
  first. See the roadmap plan for the design.
- **Open optional follow-ups:** list Mind-Mapper in `tools-hub` + the global project list; consider
  a safer "progressive reveal" for presentation; raise the AI rate limit if needed.

## Deploy notes
- GitHub repo: omri-il/mind-mapper. GitHub Pages on `master` (root).
- To list publicly: add a `tool-card` in `tools-hub/index.html` (general category) once a public
  URL exists.
- Phase 2 server follows the **Bio-Podcast** pattern (Express + `.env` + systemd + Nginx);
  CORS allow-listed to the Pages origin; `GEMINI_API_KEY` in `server/.env` (gitignored).
