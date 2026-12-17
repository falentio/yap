---
title: Does a Roblox Creator Get Paid When Their Game Is Played?
category: product
tags: [roblox, creator-economy, monetization, devex, creator-rewards, payouts]
status: complete
created: 2026-12-07
updated: 2026-12-07
sources:
  - https://create.roblox.com/docs/creator-rewards
  - https://create.roblox.com/docs/production/monetization/developer-exchange
  - https://create.roblox.com/docs/get-started/monetization
  - https://devforum.roblox.com/t/introducing-creator-rewards-earn-more-by-growing-the-community/3777628
  - https://create.roblox.com/docs/production/monetization/engagement-based-payouts
  - https://devforum.roblox.com/t/increasing-devex-%E2%80%94-creators-will-now-earn-85-more/3920159
  - https://about.roblox.com/newsroom/2026/04/roblox-fuels-high-fidelity-games-over-18-players-increases-qualifying-devex-rate-42
confidence: high
---

# Does a Roblox Creator Get Paid When Their Game Is Played?

## TL;DR

- **Yes, but not for the play itself.** Roblox pays named *qualifying events*, not sessions: **5 Robux per Active Spender per day** when your experience is one of the first three they play for 10+ minutes that day ([Creator Rewards](https://create.roblox.com/docs/creator-rewards)).
- **The bulk of most games' income is not engagement payouts.** It is in-experience sales — passes and dev products — at **70% of Robux spent** to you after the 30% Marketplace fee ([monetization](https://create.roblox.com/docs/get-started/monetization)).
- **Robux is not money until you cash out through DevEx**, which needs **30,000 Earned Robux minimum**, age 13+, a verified email, and a W-9/W-8 on file ([DevEx](https://create.roblox.com/docs/production/monetization/developer-exchange)).
- **The DevEx rate is $0.0038 per Earned Robux** (US$114 per 30,000), with a higher **$0.0054** rate on eligible purchases from US 18+ age-verified players ([DevEx](https://create.roblox.com/docs/production/monetization/developer-exchange)).

## Context

Question asked: does a Roblox game creator get paid when the game is played? The short answer is yes, but only through a narrow engagement-reward gate, so this file records the current (late 2026) mechanics, the exact qualifying conditions, and the cash-out math. Roblox changes these rates often; every figure below is dated.

## Findings

### The three ways a creator earns

| Earning stream | What triggers it | Creator gets | Cash-out path |
|---|---|---|---|
| In-experience purchases | Passes, dev products, subscriptions, private servers sold for Robux | 70% of Robux spent | DevEx |
| Daily Engagement Reward | Active Spender plays 10+ min, your experience is one of their first three that day | 5 Robux per user per day | DevEx, after 60-day hold |
| Audience Expansion Reward | A New or Reactivated user is attributed to you and buys Robux | 35% of their first $100 of purchases | DevEx, after 60-day hold, 100+ DAU gate |

Sources: [monetization](https://create.roblox.com/docs/get-started/monetization), [Creator Rewards](https://create.roblox.com/docs/creator-rewards).

### Daily Engagement Reward — the "paid for plays" stream

The rule, in full: you earn **5 Robux** when an **Active Spender** spends **10+ minutes** in your experience in a day, **provided it is one of the first three experiences they launch that day** ([Creator Rewards](https://create.roblox.com/docs/creator-rewards)).

Three gates decide whether a play pays:

1. **The player must be an Active Spender.** Defined as a user who has made Qualifying Purchases (Robux, Premium, or UGC subscriptions) totalling **at least $9.99 USD anywhere on Roblox in the past 60 days**, and who was not a New or Reactivated User in that window ([Creator Rewards](https://create.roblox.com/docs/creator-rewards)). A free player who spends nothing generates zero engagement Robux, no matter how long they play.
2. **The experience must be in the player's first three of the day.** The fourth and later experiences earn nothing from that player that day, even at 15+ minutes ([Creator Rewards](https://create.roblox.com/docs/creator-rewards)).
3. **10 minutes is a daily cumulative total, not one session.** Two visits of 4 and 6 minutes count; five minutes in a fifth experience does not ([FAQ](https://devforum.roblox.com/t/introducing-creator-rewards-earn-more-by-growing-the-community/3777628)).

There are **no incremental awards past 10 minutes** — hour five of a session pays the same 5 Robux as minute ten ([FAQ](https://devforum.roblox.com/t/introducing-creator-rewards-earn-more-by-growing-the-community/3777628)). Earnings land in Pending Robux after a **60-day holding period** ([Creator Rewards announcement](https://devforum.roblox.com/t/introducing-creator-rewards-earn-more-by-growing-the-community/3777628)).

### Audience Expansion Reward — paid for bringing players in

Attributed to you when a New User joins or a Lapsed User (60+ days away) returns and your experience is their first session of the day, found through a **Share Link, a direct experience link, or by searching your experience's exact name**, and they play **10+ minutes** ([Creator Rewards](https://create.roblox.com/docs/creator-rewards)).

Payment: **35% revenue share on the first $100** of that user's Qualifying Purchases anywhere on Roblox, during their first 60 days ([Creator Rewards](https://create.roblox.com/docs/creator-rewards)). The gate that kills most small games: the experience must hold an **average of 100+ DAU for 60 days** after the joining date, or the reward is not earned ([Creator Rewards](https://create.roblox.com/docs/creator-rewards)).

### What the numbers actually pay

| Scenario | Robux | USD at $0.0038 |
|---|---|---|
| One qualifying play (Active Spender, 10+ min, top-three of day) | 5 | $0.019 |
| 1,000 qualifying plays/day for 30 days | 150,000 | $570 |
| Pass sale at 100 Robux | 70 | $0.266 |
| Selling a 1,000 Robux dev product | 700 | $2.66 |
| DevEx minimum cash-out | 30,000 | $114 |

Robux-to-USD math is from the published DevEx rate ([DevEx](https://create.roblox.com/docs/production/monetization/developer-exchange)); the 70% share is from the [monetization doc](https://create.roblox.com/docs/get-started/monetization). Note the scale: an engagement play is worth about **two US cents**, so the "paid per play" stream only matters at high volume of *paying* players. The 60-day hold and the 30,000-Robux floor mean small games can accrue Robux they cannot withdraw.

### Getting the money out — DevEx

| Requirement | Detail |
|---|---|
| Minimum | 30,000 Earned Robux |
| Standard rate | 0.0038 per Robux ($114 per 30,000) |
| 18+ US rate | 0.0054 per Robux on purchases from US age-verified 18+ players |
| Age | 13+ |
| Account | Roblox-verified email, DevEx portal account, W-9 (US) or W-8 (non-US) |
| Timing | ~10 business days first time, ~5 after; portal registration within 1 week of invite |

From [DevEx docs](https://create.roblox.com/docs/production/monetization/developer-exchange). **Not all Robux counts as Earned Robux**: gifted, traded, or subscription-grant Robux, and Robux from purchases you made yourself, are excluded ([DevEx](https://create.roblox.com/docs/production/monetization/developer-exchange)).

The 0.0038 rate took effect **2025-09-05** (up from 0.0035, an 8.5% raise) ([DevForum announcement](https://devforum.roblox.com/t/increasing-devex-%E2%80%94-creators-will-now-earn-85-more/3920159)); the 0.0054 18+ rate was announced **2026-04-30** as a 42% increase on qualifying purchases ([Roblox newsroom](https://about.roblox.com/newsroom/2026/04/roblox-fuels-high-fidelity-games-over-18-players-increases-qualifying-devex-rate-42)).

### What replaced what

| Program | Status | Replaced by |
|---|---|---|
| Engagement-Based Payouts (Premium-time share) | Deprecated 2025-07-24 | Creator Rewards — Daily Engagement |
| Creator Affiliate | Retired 2025-07-24 | Creator Rewards — Audience Expansion |
| Premium Payouts | Folded into EBP, then Creator Rewards | — |

From [Engagement-based payouts](https://create.roblox.com/docs/production/monetization/engagement-based-payouts) and the [Creator Rewards announcement](https://devforum.roblox.com/t/introducing-creator-rewards-earn-more-by-growing-the-community/3777628). Under the old EBP, Premium members' playtime share was the trigger; that meant long AFK sessions could farm payouts, which is the loophole the top-three-of-day cap closes ([FAQ](https://devforum.roblox.com/t/introducing-creator-rewards-earn-more-by-growing-the-community/3777628)).

## Open Questions

- Roblox states payout rates "will change over time" and made no 2026 change to the 5 Robux figure as of this writing ([Creator Rewards](https://create.roblox.com/docs/creator-rewards)). Re-check the doc before modelling.
- The 5-Robux figure is per *user per day per experience*; whether one user can credit the same creator across three of their own experiences in a day is not spelled out in the doc.

## Related

- [../../research/product/README.md](./README.md) — category index
- [../business/](../business/) — platform economics
- [Roblox Game Development Onboarding](../technology/roblox-game-development-onboarding.md) — the architecture and toolchain half: what runs where, how remotes and data stores actually behave, and the path from Studio-only to Rojo-managed
- [Developing Roblox Games on Linux](../technology/roblox-development-on-linux.md) — the tooling half: what runs natively, what needs Wine, and what needs an Android-derived runtime

## Changelog

- 2026-12-07 — created.
