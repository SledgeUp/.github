# Sledge

![Sledge. Predict with your people.](assets/rally-header.png)

Sledge is a social prediction app for groups of friends. Create a custom pool, back a side, or combine picks on a ticket you can own and fund with friends. Sledge runs on **Solana devnet with test USDC** and sponsors transaction fees.

[Home](https://sledge.live) · [Try Sledge](https://sledge.live/app) · [App tour](https://sledgeup.mintlify.site/guide/app-tour) · [User Guide](https://sledgeup.mintlify.site/guide/first-prediction) · [Technical Docs](https://sledgeup.mintlify.site/technical/architecture) · [Technical walkthrough](https://gist.github.com/ManiBAJPAI22/37969499448b5dad114098309824e5bb) · [Program on Solana Explorer](https://explorer.solana.com/address/6r2eQFQed2DD9PzfgQ3cf5SUkQC5JS4tsfgLw1xkaQR3?cluster=devnet) · [Devnet stats](https://sledge.live/stats) · [@Sledge_Live](https://x.com/Sledge_Live)

## What you can do

- **Explore and try it out.** Try sample picks and ticket splits on the landing page. In the app, browse featured pools, In play and Most played, or save a pool for later.

- **Bring your group.** Start a public or invite-only group with chat and dedicated match rooms. Open chat, matchdays, standings, competitions and shared slips from the group sidebar. In a dedicated room, switch between Chat and Pools.
- **Create a pool.** Ask a Yes/No question and set the source, close time and objection window. Winners share the losing side proportionally after fees. Follow the stake distribution or share a pool as a Solana Action. [Example pool](https://sledge.live/pool/3GTcEoLqC6whs5ShsMXpX9a1YPA4rY3wtMwFeecBLHYw)
- **Co-own a parlay.** Combine 2–10 questions and choose whether every pick must hit or the highest score wins. Up to five owners can fund one ticket. The program locks the ticket when everyone pays and splits any prize by contribution.
- **Follow your picks.** Expand pool and parlay receipts in My Predictions, respond to invites and funding requests in Activity, and manage wallets and preferences in Account.
- **Watch together.** Matchday watch-alongs combine video, a cricket scorecard, chat, reactions and host-created quick pools. Public Explore also lists pools, parlays, and replay rooms.

## How settlement works

Users can sign in with Google or a supported Solana wallet and approve payments from their funding wallet. A fee-paying relayer can top up eligible wallets with test USDC. Custom results are proposed by the creator. For supported football pools, Sledge reads football-data.org and commits an evidence hash on-chain. Participants can object, with disputes handled by an arbiter. A scheduled keeper uses Helius RPC to finalize pools and send payouts from program-controlled vaults.

## Verified on devnet

- **One ticket, two owners.** Two rehearsal wallets funded a 10 test USDC ticket that hit all three picks. It was the only funded ticket and each owner received 5. [Host payout](https://explorer.solana.com/tx/5dksbeNRceVwMHEeCpM5a7PTdno2bCiqH4JgRyLFwpKnjuz92mXxMv62TgoCaPcHdoYGjyxG9KpBTBztMJcptbrW?cluster=devnet) · [Friend payout](https://explorer.solana.com/tx/3ndaAfkivuUg1jKWmDie7HTpDTt76bhbJrbCDu7vuNCwsWkJcrW1UEWDAHFpNX6q7WRfKrsxEbPv43DoD8v2qEWw?cluster=devnet)
- **Custom pool.** Two wallets backed opposite sides with 5 each. The creator proposed Yes and the keeper paid 10 test USDC to the winning wallet. [Pool payout](https://explorer.solana.com/tx/58UVBy8oWbcwPBcjYmMvyn1sANccGQ8QdNzqXmAkTRACXSiA4XmeUYBa8HHKTtLNas2Wu92gVK2GBLJxkQGWiAgN?cluster=devnet)
- **Official football data.** The Feyenoord proposal includes a SHA-256 evidence hash in its Solana transaction memo. [Proposal](https://explorer.solana.com/tx/9XB3UFH2wuNoZYdVfVh2tYdt9pku14279Y4SKC1WY7g3Y1xe3F3P5VGyPcf6nCH8Z1jz7oPygHah5wjJpCp1vst?cluster=devnet)

The team seeded public demo markets and activity for the Solana Foundation’s Perps and Prediction Markets hackathon.

## Repositories

| Repository | Role |
| --- | --- |
| [Frontend](https://github.com/SledgeUp/sledge-frontend) | Groups, match rooms, pools, parlays and watch-alongs |
| [Backend](https://github.com/SledgeUp/sledge-backend) | API, receipt verification, sponsored fees, resolution and settlement jobs |
| [Solana program](https://github.com/SledgeUp/sledge-svm) | On-chain vaults, stakes, funding, scoring and payouts |
| [Docs](https://github.com/SledgeUp/sledge-docs) | User guides and technical reference |
