<p align="center"><img src="assets/banner.svg" alt="Tim's Dev Log" width="100%"></p>

<p align="center">

[![Solana Pulse: offline, moving hosts](https://img.shields.io/badge/Solana_Pulse-offline%2C_moving_hosts-f59e0b?style=flat-square&labelColor=0a0f19)](updates/2026-11-28-pulse-offline.md) ![projects: 10+](https://img.shields.io/badge/projects-10%2B-dfc58a?style=flat-square&labelColor=0a0f19) ![Telegram bots: 5](https://img.shields.io/badge/Telegram_bots-5-cfab66?style=flat-square&labelColor=0a0f19) ![bug fixes merged: 13 projects](https://img.shields.io/badge/bug_fixes_merged-13_projects-10b981?style=flat-square&labelColor=0a0f19) ![profit so far: $0](https://img.shields.io/badge/profit_so_far-%240-f59e0b?style=flat-square&labelColor=0a0f19) ![built on: a phone (leaving Google Cloud)](https://img.shields.io/badge/built_on-a_phone%2C_leaving_Google_Cloud-b8914b?style=flat-square&labelColor=0a0f19)

</p>

# Tim's dev log: Aug–Nov 2026

> **Update, Nov 28:** every Solana Pulse service has been offline since Nov 27, after a billing problem on our Google Cloud
> account switched them all off at once. The code is safe. We're rebuilding off Google Cloud, Pulse first.
> [What happened and the plan](updates/2026-11-28-pulse-offline.md).

Portfolio site: **[timothymycompc.github.io](https://timothymycompc.github.io)**

Everything I've built in my spare time since late August 2026, mostly on a phone, with AI pair-programmers (Claude Code,
plus Google's Antigravity/Gemini for reviews): what each project is, the data it uses, what we tested, what went wrong, how we
fixed it, what we learned, and what we're doing with it now. All numbers come from real data and say where they come from.

| Part | One line |
|---|---|
| [Solana Pulse](solana-pulse.md) | Safety gateway for AI agents on Solana: 15+ tools, x402 payments, public benchmark, found an ecosystem-wide bug. Live since early October |
| [Telegram bots and other projects](bots-and-tools.md) | Five Telegram bots, Base Pulse, Rug Check, V1 Ready, 32 bug reports with fixes merged in 6 projects, ops tools and videos |
| [APIs, cloud hosting and AI](apis-cloud-ai.md) | What I learned using ~20 APIs, running everything on Google Cloud, and building with (and for) AI |
| [Secrets and security](security.md) | How keys, wallets and user data are kept safe: Secret Manager, hard wallet limits, check-before-sign, no IPs stored |
| [Study log](study/README.md) | Daily lessons from real bugs in my live projects, with honest grades: what I'm good at and what to work on |
| [Investigator case studies](cases/README.md) | Real Solana wallet traces written up like a fraud analyst: what the chain proves, what it can't, and the tool's own misses |
| [Trading review](https://github.com/Timothymycompc/trading-review) | Honest backtests of memecoins, stocks and forex — with all code and the raw price data |

## Timeline
| Date (2026) | Milestone |
|---|---|
| Aug 30 | First commit of Solana Pulse (started in Google AI Studio) |
| early Oct | Pulse live on Google Cloud Run with x402 payments; listed in the official MCP registry |
| Oct 14 | Base Pulse live |
| Oct 16–19 | Pulse rebuilt for honesty: no-JS pages, `token_safety` audit, public benchmark 9/9, 200-tx everyday test |
| Oct 19 | Found that ~35–44% of Solana swaps are version 1 transactions many apps can't read; Pulse fixed; Solana Foundation grant submitted |
| Oct 18–26 | Listed in 4 curated lists (awesome-remote-mcp-servers, TensorBlock, Awesome-AI-Agents, mcpHQ); Pay.sh and sendaifun PRs open; npm plugin; demo videos |
| Oct 22–25 | CashOut Check, Money Scan, Gig Bidder, Firewood Buyers; @SolanaPulseCheckBot |
| Oct 28 – Nov 1 | 32 version 1 bug reports posted by a scheduled job; first fixes merged; V1 Ready pipeline; Pulse v0.8.0 (Oct 31) |
| Nov 1 | Grant rejected ("not far enough along"); Trade Desk memecoin desk starts |
| Nov 5 | 3 pull requests fixing version 1 reading in openbook-v2, x402scan and ibc-contracts |
| Nov 8–9 | Memecoin lanes all lose → retired; Night Desk stocks + forex research; Rug Check live; forex forward paper test starts |
| Nov 11 | Drain Check live; first real outside users (3 wallet lookups, all from X links) |
| Nov 11–17 | 80 free-month offers to agent teams: 0 Pulse callers; 2 teams built their own check from the write-up. Stopped Nov 19 |
| Nov 27 | Google Cloud billing problem takes every service offline at once (Pulse, Base Pulse, Rug Check, Drain Check and more). Decision: leave Google Cloud, clean rebuild, Pulse first ([update](updates/2026-11-28-pulse-offline.md)) |
| Nov 28 | First ever bounty offer, from a wallet app team, for a pre-sign security report. Pulse Phone: drain + rug checks running on the phone with no cloud |

## Time spent (estimated)
Measured two ways: **git commits** (commits under 2 hours apart = one session, plus 30 minutes of lead-in) and **Claude Code
chat history** (messages under 30 minutes apart = active time, credited to the project being worked on). Chat history only
goes back to Oct 10, so Aug 30 – Oct 9 comes from git alone. Script: [`tools/hours.py`](tools/hours.py).

| Project | ≈ Hours | Notes |
|---|---|---|
| Solana Pulse | **~165** | ~26 h of git sessions Aug 30 – Oct 9 + ~139 h since Oct 10 (incl. grant, listings, videos, Telegram bot) |
| Trade Desk (memecoins) | ~40 | Nov 1–9 |
| Phone setup + AI tooling | ~17 | Termux, voice mode, second-AI handoff, desk tools |
| V1 Ready + bug reports | ~19 | Measurement pipeline, 32 reports, 3 fix PRs |
| CashOut Check | ~10 | |
| Base Pulse | ~9 | |
| Freelance (Fiverr, Freelancer, Gig Bidder) | ~6 | |
| Night Desk (stocks + forex) | ~5 | Most of the forex research ran in long automated test batches |
| Firewood Buyers | ~4 | |
| Dev log + portfolio | ~4 | |
| Rug Check, Money Scan, Clip Drop | ~2 | |
| **Total** | **≈ 250 hours** | Aug 30 → Nov 9; active **every one of the 31 days** from Oct 10 to Nov 9 (~7 h a day on average), outside a day job |

These are estimates: chat time counts sessions where the AI was working, not just minutes at the keyboard, and work done
outside Claude Code (Google AI Studio in August, reading, outreach in apps) isn't counted. Parallel sessions overlap a little.

## Money made so far: $0
All-time revenue is $1.11, and that was our own test payments. No grant (one rejected), no paid users, no trading profit.
What it did produce: a live product with a public benchmark, an ecosystem bug found and fixed in 10 other projects (13 counting pre-sign checks), five bots,
a pile of honest research, and the skills to build and run cloud services end to end, starting from almost nothing.

## What I'd say I learned
1. **Building is the easy part; getting real users is the hard part.** 180k calls to Pulse and none of them a confirmed
   outside customer.
2. **Honest measurement beats big claims.** The benchmark, the track record with misses, and the trading tests that admit failure
   are the most valuable things here.
3. **Most "wins" are bugs until proven otherwise.** In trading especially.
4. **Real problems found in real data are worth the most.** The version 1 transaction bug got fixes in 10 other projects.
5. **A phone and a cloud account are enough to build real services.** Heavy work goes to the cloud; the phone runs the show.
6. **Don't hand the answer to the people you want as customers.** 80 detailed offers got 0 callers; teams copied the
   fix. The only real users came from a link posted right where someone had just been robbed.
7. **AI makes you fast, not right.** It writes the code; checking the numbers, the claims and the edge cases is still on me.
   ([more on APIs, cloud and AI](apis-cloud-ai.md))

## What we're doing with it now
- **Pulse:** upkeep. Developer outreach stopped (Nov 19); the focus is Drain Check, the only tool strangers have used.
- **Funding:** next targets Superteam, Colosseum, and re-applying to the Solana Foundation once there are real users.
- **Trading research:** the four surviving forex systems run as a forward paper test (fake money) from Nov 9; the stock desk
  keeps tiny $50 test buys; memecoin lanes are mostly retired.
- **Bots:** deploy the finished ones (CashOut Check, Money Scan, Gig Bidder) one at a time.

## Principles
We build to make the networks better for AI agents and for people — not to add slop, junk or false data, and never to lead
anyone astray. A safety check can't make something safe; it looks for the known ways people get robbed. Every fact names its
source; missing data is "unknown". Ideas wait in LATER.md until the current work is done. Nothing here is financial advice.
