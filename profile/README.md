# Sledge

**Talk is cheap. Sledge with stakes.**

Sledge is for cricket and football group chats where friends already bet with each other. They argue about who holds the money, and someone always "forgets" to pay. In Sledge, somebody asks *"Will Kohli score 50 today?"* and friends back Yes or No. A Solana program holds the pot and pays the winners. There's no house, no bookie, and nobody holding the cash or chasing payments after the match.

## What you can do

- **Pools.** Ask a Yes/No question about the match. Winners split the losing side in proportion to their stakes, and a correct pick never returns less than its stake.
- **Live micro-pools.** Minute-long questions during play: *"10+ runs this over?"*, *"Goal in the next 10 minutes?"*
- **Parlays.** Stack 2 to 10 legs. Tickets that hit every leg split the pot. Buy a ticket alone, or split one with friends, each paying their share.
- **Team competitions.** Answer a set of questions as a team, and the best score takes the pot.
- **Stake from the chat.** Every pool can be shared as a Solana Blink.
- **No SOL needed.** Sledge pays the network fees, and your first stake comes with free test USDC.

## How a result is settled

1. After the match, the resolver proposes the result.
2. Anyone with money in the pool can object while the window is open. Disputes go to an arbiter.
3. If the resolver goes silent, the pool is voided and everyone is refunded.
4. The program pays every winner automatically. Splits round down, and the leftover micro-units go to a disclosed treasury account.

## Live on Solana devnet

| | |
| --- | --- |
| Program | [`6r2eQFQed2DD9PzfgQ3cf5SUkQC5JS4tsfgLw1xkaQR3`](https://explorer.solana.com/address/6r2eQFQed2DD9PzfgQ3cf5SUkQC5JS4tsfgLw1xkaQR3?cluster=devnet) |
| Test USDC | [`CLtCRJ2tAqnGaVZ1hoFbVVrHKZ77nNkp4RvMypvnwm2F`](https://explorer.solana.com/address/CLtCRJ2tAqnGaVZ1hoFbVVrHKZ77nNkp4RvMypvnwm2F?cluster=devnet) |

Sledge runs on devnet with test USDC only. Real-money play is out of scope.

## Why Solana

- **Speed and cost.** Live micro-pools open and close within one over, which needs fast confirmation and sub-cent fees.
- **Blinks.** Friends can stake straight from a link in the group chat.
- **Sponsored fees.** A relayer pays the fees, so nobody needs to hold SOL.
- **Rent back on claim.** Account rent is returned when you claim, so a $1 stake still makes sense.

## Repositories

| Repository | What it is |
| --- | --- |
| [sledge-svm](https://github.com/SledgeUp/sledge-svm) | The Solana program (Anchor): pools, live micro-pools, parlays and competitions, tested with LiteSVM |
| sledge-backend (private) | The API, the relayer (sponsored fees and the test-USDC faucet), the keeper that pays winners, and the chain adapters |
| sledge-frontend (private) | The web app |
| sledge-evm (private) | The EVM contract system, for a later Base release |

Earlier work, from the Vertigo project, is archived.

---

Built for the Solana Foundation's *Perps and Prediction Markets* hackathon, December 2026.
