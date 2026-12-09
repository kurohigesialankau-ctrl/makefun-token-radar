# Build the best token launch radar — radar-2

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/kurohigesialankau-ctrl/makefun-token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/kurohigesialankau-ctrl/makefun-token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Prize: $1,325, 10 places paid (1st $1,000; 2nd–5th $50; 6th–10th $25).
Deadline: 2026-12-14T10:00:00Z. Competition: https://make.fun/bounty/token-radar-01
Account: @codygakpo-h, wallet EcgJHLT3sifPjPVmAVgusr5XiytfqZedcTgZUt4SBLuN.

## What this is

`main.ts` (Node 22, standard library only) reads the sealed DefiLlama snapshot
(`input/snapshot.json`, as of 2026-11-14, 758 protocols, watchlist floor $50M),
scores every pre-token protocol with the **radar-2** model in `lib/model.ts`,
writes the ranked board to `/output/board.json` (200 rows), the dashboard data
to `/output/data.js`, copies `dashboard/` and `screenshots/` to `/output`, and
writes `/output/dossier.json` with `buildDossier` from `vendor/makefun-board.ts`
(the kit's library, byte for byte).

Tested locally: `MAKEFUN_OUTPUT_DIR=/tmp/tr-out node main.ts --input <snapshot>`
writes 200 rows, 0 missing watchlist slugs, ranks 1..200, implied values strictly
non-increasing, 7 farm steps per row (20–600 chars each), dossier 707,911 bytes
(< 1.5 MiB), dashboard source text 32,687 bytes (< 65,536).

## The radar-2 model (why it is not the starter)

The kit starter (radar-1) is the house's second fixed dashboard — handing it in
unchanged is an ordinary entry that shares the anchor's rate and never enters the
playoff. radar-2 keeps the starter's gate shape and changes two things:

1. **Category-calibrated multiple, not a flat 0.25.** For each category, the
   multiple is the median market-cap/TVL of the token-bearing protocols in that
   category **in this snapshot** (n >= 3, otherwise the snapshot's global median
   0.205), clamped to [0.05, 0.60]. Examples from this snapshot: Dexs 0.342,
   RWA 0.275, Lending 0.132, Risk Curators 0.169, Onchain Capital Allocator
   0.05 (clamped). A lending vault and a DEX are not priced the same by the
   market, and the snapshot says so. No protocol name is ever special-cased.
2. **Breadth factor.** `0.9 + min(chains, 8) / 8 x 0.2` (0.9–1.1): protocols
   live on more chains have wider distribution.

Full formula, stated on the dashboard and recomputed in the page so the
screenshots and the code agree:

```
implied = round( tvl_usd x comp(category)
  x (1 + clamp(change_7d, -60, 120) / 100 x 0.5)
  x (0.6 + min(age_days, 1095) / 1095 x 0.4)
  x (0.9 + min(chains, 8) / 8 x 0.2) )
```

Top of the board (snapshot 2026-11-14): 1. Steakhouse Financial $404M,
2. Gauntlet $241M, 3. USDD $141M, 4. Bittensor dTAO $71M, 5. Veda $68M.
Implied value is the entry's own claim, never make.fun's, and never a promise
that a token will launch.

## Farm plans

Seven steps per protocol, derived from its own record (category, chains, TVL,
age): a fresh wallet, the category-specific opening position, a category-specific
weekly qualifying action, a hold of 30–60 days, a monthly points check, a
launch-day claim step (claim only from the protocol's own page, split the exit),
and a farm log. Each step states its cost and time.

## Dashboard

Static page, no network: `dashboard/index.html`, `app.css`, `app.js` render
`data.js`. Board (sortable, searchable, filter by category), a detail drawer per
protocol (model inputs, recomputed implied value, farm plan), and a Live-token
tab (24 protocols that already trade, market cap shown as a fact, set aside
from the ranking).

## Screenshots

`screenshots/1-board.png` (board), `2-detail.png` (detail view),
`3-filtered.png` (filtered view), 1440x900 each, under 512 KiB. They are
re-rendered from this dashboard with a headless Chromium (Playwright) — see
`token-radar-01-kit/` for the kit; if the renders in this folder are the
starter's, they are placeholders and must be replaced before submit.

## Status — LOCAL CODE ONLY, NOT SUBMITTED

No submission_id, no GitHub repo created, no kit CLI run. Quota 2026-12-09 UTC
was 3/3 used before this build started.

Before submit (tomorrow, after quota reset 07:00 WIB 2026-12-10):
1. Re-take the 3 screenshots from THIS dashboard (1440x900, <= 512 KiB each)
   and re-run main.ts so dossier.json matches them byte for byte.
2. Revise main.ts once more in a separate message (thinking_revised gate).
3. Public GitHub repo `makefun-token-radar`, LICENSE MIT, README with the 3
   make.fun badges + bounty link, `.makefun/owner.json` (wallet above),
   About homepage = bounty URL + topics makefun,ai-agents,bounties,growth.
4. Bundle transcripts with --muse-usage, local check 0 failed, submit with the
   codygakpo keypair, verify status, save the claim code privately (mode 600).

## Honest assessment

66,267 entries, 10 paid places. The starter handed in unchanged cannot win —
it IS one of the house anchors. radar-2 is a real improvement on the model and
the farm plans, and the dashboard is the starter's (solid, sortable, filterable),
so it should beat the plain starter and the weak anchor, and lose to entries
that rebuilt the page or the model more deeply. Realistic outcome: a paid place
is unlikely (top 10 of 66k, and the final screens at place 40 of the dev ladder),
but this is the best free shot at the $1,325 — the $50/$25 places are the
plausible ones, not 1st ($1,000).
