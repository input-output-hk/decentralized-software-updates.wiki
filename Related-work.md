# Tezos

- Update mechanism divided in 4 phases:
  - Proposal
  - Exploration
  - Testing
  - Promotion
- There is only *one* update proposal that makes it to the _exploration_ phase.
- Approval thresold set to 80%.
- Quorum is adjusted at the end of the voting period.
- Voting stake is evaluated at the beginning of vote period.
- Security updates and hot fixes fall outside the update mechanism.
- It takes three months for an update to go though all the voting process.


## Questions

- What is the replay protection mechanism for votes? It seems they use the
  notion of periods to identify votes.

## Main differences w.r.t. our update mechanism

- We have a notion of _ideation_ phase.
- Multiple proposals can be active past the _ideation_ and _implementation_ phases.
- Our threshold will probably be lower than 75%.
- We have no concept of quorum.
- There's no notion of "revoting" on Tezos.
