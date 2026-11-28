# Solana Pulse is offline. What happened, and how we're fixing it

*2026-11-28*

**Short version:** since November 27, every Solana Pulse service is offline. A billing problem on our Google Cloud account switched everything off at once. The code is safe, nothing was stolen or lost, and we are moving off Google Cloud completely so one account problem can never take everything down again.

## What happened

Solana Pulse is a safety gateway for AI agents on Solana: tools that check a token, a wallet or a transaction before an agent signs anything. It runs as an MCP server and an HTTP API, with pay-per-call in USDC over x402.

Everything ran on one Google Cloud account: the website, the MCP server, the API, the database, the scheduled jobs, the secrets, and 8 other apps (Rug Check, Drain Check, Base Pulse and more). On November 27 the account's billing stopped working, and every one of those services went down together.

One detail shows how deep it went: the key I use to post on dev.to was stored in Google's Secret Manager too, so I couldn't even post this update automatically.

## What wasn't lost

- **The code.** Every project is in its own GitHub repo, with copies on my own devices.
- **Money.** I checked every wallet the projects use. Nothing of value was locked behind Google.
- **The work.** The research, the tests on real mainnet data, the bug fixes in other projects: all public, all still there.

What we lost is uptime, and every key stored on Google, which will be made fresh anyway.

## Honest numbers

- Live since early October: 19 tools, x402 payments in USDC on Solana and Base.
- About 180,000 calls, mostly bots and directory checkers. No confirmed paying customer.
- **Revenue so far: $0.** One grant application was rejected ("not far enough along").
- Real impact so far: we found that many Solana apps can't read version 1 transactions, and the fix is now in 10 other projects. Three more added a check before signing after our reports.
- This week, a dev team offered me my first ever bounty, for a pre-sign security report.

## What I learned

Putting hosting, database, secrets and billing all in one account makes that account one switch for everything. When it flips, it all goes dark at the same moment, including the tools you'd use to fix it.

## What we're doing about it

1. **Leaving Google Cloud entirely.** No data copy and no patching: a clean rebuild.
2. **A host with flat, predictable billing**, where one account problem can't take everything down at once.
3. **Pulse moves first**, with fresh keys. The other tools follow one at a time, each one tested before it goes live.
4. **Meanwhile, the drain and rug checks run on my phone**, with no cloud at all. I'm still doing wallet drain reports from public chain data.

If you were using the Pulse MCP server or API: I'm sorry for the outage. I'll post again when it's back up.

## Links

- GitHub: https://github.com/Timothymycompc/solana-pulse-ai-agent-gateway
- X: https://x.com/solanapulsebots
- YouTube: https://www.youtube.com/@timothymycompc1205
- Dev log: https://github.com/Timothymycompc/dev-log
- Email: timothymycompc@gmail.com
