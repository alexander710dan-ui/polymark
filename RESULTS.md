# Polymark paper-trading results

**Fake money.** Read-only Polymarket public data; no wallet, no real orders. Each strategy starts with a simulated $10,000 and bets $100 per position on markets resolving within 45 days.

Ticks: 121715 · Last run: 2026-12-31T20:27:35.585Z · Database: `tester/data/polymark.db`

| Strategy | **Equity** | Realized | Unrealized | Closed | Win rate | Minus best win | Open |
|---|---|---|---|---|---|---|---|
| maker_sports | **$21188.7** | $11211.62 | $-22.92 | 2672 | 55% | $10964.4 | 16 |
| maker_flat | **$12954.27** | $2698.82 | $255.45 | 291 | 54% | $2504.7 | 25 |
| mid_momentum | **$12280.11** | $1945.62 | $334.49 | 607 | 55% | $1725.8 | 25 |
| copy_pro | **$12165.4** | $2165.4 | $0 | 535 | 55% | $1315.4 | 0 |
| mid_momentum_v2 | **$11054.93** | $720.44 | $334.49 | 442 | 52% | $500.62 | 25 |
| mm_tight | **$10813.88** | $677.59 | $136.29 | 2841 | 53% | $458.46 | 14 |
| mm_cheap | **$10577.78** | $916.84 | $-339.06 | 465 | 53% | $697.02 | 25 |
| fade_longshot | **$9943.96** | $-169.99 | $113.95 | 286 | 94% | $-180.73 | 25 |
| mm_slow | **$9761.67** | $-276.92 | $38.59 | 301 | 52% | $-496.05 | 25 |
| mm_cheap_v2 | **$9728.14** | $67.2 | $-339.06 | 482 | 52% | $-152.62 | 25 |
| conviction | **$9591.76** | $-408.24 | $0 | 4 | 0% | $-306.99 | 0 |
| ai_judge | **$9212.36** | $-787.64 | $0 | 9 | 11% | $-800 | 0 |
| mm_strong | **$8929.05** | $-1452.56 | $381.61 | 583 | 51% | $-1671.69 | 25 |
| strong_dip | **$8694.06** | $-1195.43 | $-110.51 | 436 | 59% | $-1289.06 | 25 |
| super | **$8574.36** | $-1425.64 | $0 | 133 | 50% | $-1707.54 | 0 |
| copy_top | **$8224.8** | $-1775.2 | $0 | 568 | 52% | $-3103.77 | 0 |
| random_control | **$7881.07** | $-1095.76 | $-1023.17 | 349 | 52% | $-3118.65 | 25 |
| momentum | **$7580.35** | $-1974.53 | $-445.12 | 488 | 65% | $-2462.77 | 25 |
| mm_max | **$7370.4** | $-2732.98 | $103.38 | 978 | 53% | $-2942.08 | 2 |
| whale_fade | **$6070.6** | $-3929.4 | $0 | 567 | 47% | $-4380.86 | 0 |
| mm_sports | **$6005.29** | $-3933.8 | $-60.91 | 3314 | 54% | $-4157.13 | 16 |
| mm_sports_v2 | **$4775.98** | $-5163.11 | $-60.91 | 2883 | 53% | $-5386.44 | 16 |
| copy_month (retired) | **$9447.42** | $-552.58 | $0 | 165 | 48% | $-1361.67 | 0 |
| favorite (retired) | **$9001.19** | $-998.81 | $0 | 136 | 69% | $-1062.74 | 0 |
| mean_revert (retired) | **$8629.58** | $-1370.42 | $0 | 147 | 26% | $-3398.08 | 0 |
| late_favorite (retired) | **$8338.09** | $-1661.91 | $0 | 409 | 78% | $-1703.96 | 0 |
| maker_flat_badsim (retired) | **$7579.22** | $-2420.78 | $0 | 118 | 38% | $-2614.9 | 0 |
| maker_sports_badsim (retired) | **$6470.48** | $-3529.52 | $0 | 216 | 45% | $-3732.55 | 0 |
| longshot (retired) | **$5008.45** | $-4991.55 | $0 | 84 | 2% | $-6891.55 | 0 |


### Patient (maker) execution

| Strategy | Filled | Expired | Pending | Fill rate | Spread saved per fill |
|---|---|---|---|---|---|
| maker_flat | 316 | 1 | 0 | 100% | 2.73¢ |
| maker_sports | 2688 | 11 | 0 | 100% | 1.44¢ |

These post passively at the bid instead of crossing to the ask. Unfilled orders are counted — a strategy that only fills when it is about to be wrong (adverse selection) will show a high fill rate with poor results.

**Equity is the only honest headline** — realized P&L alone hides losses sitting in open positions. In this lab unrealized has been negative 97% of the time, so a realized-only view systematically overstates performance.

**Read 'minus best win' before believing any P&L** — a strategy whose profit disappears without its single luckiest trade hasn't proven anything yet.

### Active strategies
- **super** — the best empirical part of every earlier strategy: 30–70¢ only, never in-play, momentum or pregame-whale signal (veto on disagreement), no chasing, conviction-sized stakes ($100–250)
- **mid_momentum** — momentum restricted to 30–70¢ where payoffs are symmetric (frozen as v1, the control)
- **mm_sports** — mid_momentum, sports only (the one refinement walk-forward supports)
- **mm_tight** — mid_momentum, sports + 45–70¢ (walk-forward says the band cut is unjustified; running as the fitted arm)
- **mm_slow** — mid_momentum, only markets resolving in 2+ days
- **mm_strong** — mid_momentum, requires a ≥8¢ move instead of ≥5¢
- **mm_max** — all four refinements at once: sports, 45–70¢, 2+ days, ≥8¢
- **momentum** — buys whichever side moved ≥5¢ in 24h
- **fade_longshot** — sells the lottery tickets (buys the 90–98¢ side)
- **strong_dip** — buys a side knocked down ≥10¢ that is still the favourite
- **copy_top** — mirrors top-10 leaderboard wallets' pregame buys (in-play skipped)
- **copy_pro** — copy trading with all refinements: filtered wallets, 6h freshness, no chasing, conviction stakes
- **whale_fade** — bets against copy_top's picks (its control)
- **ai_judge** — bets when a local model (Ollama on the runner) disagrees with the market by >4¢ after costs; the AI's skill is judged like any other strategy
- **random_control** — coin flips, the baseline every strategy must beat

Retired (history kept, no new bets): longshot, mean_revert, late_favorite, favorite, copy_month — each empirically buried by its own ledger.

_Runs on a 15-minute GitHub Actions schedule; GitHub throttles this in practice to roughly every 1–2 hours. Live view: [alexander710dan-ui.github.io/polymark/live.html](https://alexander710dan-ui.github.io/polymark/live.html)_
