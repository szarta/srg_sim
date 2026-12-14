# Run It Back (retired web gameplay)

The web gameplay that was on get-diced.com: playing against the engine, PvP
matches, saved and public game records, and its decks. Moved here from
get-diced's `reference/run-it-back/` on 2026-12-13, when get-diced became a
static card search. Gameplay now belongs to the mobile apps.

Kept to read, not built or deployed. It ran inside get-diced's old FastAPI
server; the full server and the SPA before removal are at the tag
`pre-static-migration` in srg_card_search_website.

| Path | What it was |
|---|---|
| `frontend/RunItBack/` | the pages: play, PvP, replays, saved/public games, deck editor, sign-in |
| `frontend/runitback/` | the engine glue; `pkg/` is the JS side of the srg-core WASM build it shipped with; the 1.4 MB `srg_core_bg.wasm` is left out (over this repo's file size limit): it's in srg_card_search_website at `reference/run-it-back/frontend/runitback/pkg/` up to commit `2770189`, or rebuild it from this repo |
| `frontend/lib/`, `frontend/auth/` | its API clients and sign-in context |
| `backend/` | its FastAPI routers, schemas, match tokens, accounts and table setup |
| `PVP_DESIGN.md`, `FRONTEND_FRAME_ASKS.md` | design notes |
