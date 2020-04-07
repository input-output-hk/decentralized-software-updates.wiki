# Tezos

- Tezos' update mechanism is divided in 4 phases:
  - Proposal
  - Exploration
  - Testing
  - Promotion
- There is only **one** update proposal that makes it to the _exploration_
  phase.
- Needs both quorum and a super-majority
  - Quorum required is set to 80%.
  - Quorum is adjusted at the end of the voting period.
  - Super-majority threshold seems to be fixed at 80%.
- Voting stake is evaluated at the beginning of voting period.
- Only a XTZ roll has a vote (currently 8k XTZ).
- Replay protection of votes seems to be based on one vote per-baker,
  per-proposal, per-period.
- Cancellations, security updates, and hot-fixes fall outside the update
  mechanism.
- It takes about three months for an update to go though all the voting
  process.
  - Baking cycle length: about 2 days, 20 hours, and 16 minutes.
- Something that both Tezos and our solution do not have is that we haven't
  considered fees or timelocked deposits for preventing spam attacks.
- Lessons learned from first Tezos update:
  - A good channel for off-chain discussions is very important.
  - It is crucial to incentivize voters to participate, since turnout tends to
    be low.

## What our update mechanism lacks w.r.t Tezos

- Compilation on the fly. Proposals contain hashes of compiled code that can be
  hot-loaded.
- Notion of quorum, and automatic adjustment of the quorum threshold based on
  stakeholders' participation.
- Proposals are tested on a testnet, and it is not clear whether this happens
  automatically.

## What Tezos lacks w.r.t our update mechanism

- Notion of ideation phase. Experts (bakers, which are also block issuers) vote
  directly on implementations.
- A vote tallying process that occurs at the end of the voting period. What we
  do seems like a better solution since delegators can change their stake if
  they know what their delegate voted.
- Concurrent phases
  - No need to wait for a a proposal to be activated to start discussing the
    next SIP (or CIP).
- Multiple proposals per-phase, except for the activation phase. Allowing more
  than one proposal at the activation phase would split the stakeholders'
  stake. However multiple implementations of the same CIP can compete.
- Possibility of voting improvements and hot-fixes. This seems quite important
  since the mechanism allows for monetary incentives that might promote:
  - the arrival of new contributors that can fix small issues.
  - the continuous improvement of the codebase, even if it doesn't mean a
    protocol upgrade.
- Possibility of canceling updates that are waiting for activation. Although
  Tezos provides enough instances for doing this. For instance, stakeholders
  can reject an update that had problems during its evaluation on the testnet.
- Possibility of re-casting votes.
- Ability of delegators to override their delegate's vote.
- Notion of safety lag.
- Distinction between stake pools and expert pools. It seems Tezos does not
  distinguishes between bakers and experts
- Notion of re-voting when the approval threshold is not met.
- Variable length phases, which are specified in the proposal itself(metadata
  driven).

## References

- [Tezos: A Self-Amending Crypto-Ledger Position Paper](https://tezos.com/static/position_paper-841a0a56b573afb28da16f6650152fb4.pdf)
- [Reflecting on Athens, the first self-amendment of Tezos](https://medium.com/tqtezos/reflecting-on-athens-the-first-self-amendment-of-tezos-4791ab3b1de1)
- [Tezos - a self-amending crypto-ledger (white paper)](https://tezos.com/static/white_paper-2dc8c02267a8fb86bd67a108199441bf.pdf)
- [Amending Tezos](https://medium.com/tezos/amending-tezos-b77949d97e1e)
