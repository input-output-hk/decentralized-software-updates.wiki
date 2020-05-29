This roadmap defines the scope of our work within the [Priviledge
project](https://priviledge-project.eu/) as well as integration points with
other parts of the Cardano project (both research and development). Our roadmap
revolves among three main topics:

1. **Priviledge deliverables**: build a prototype that incorporates the bulk of the
   [current research
   results](https://github.com/input-output-hk/decentralized-software-updates/tree/master/papers/FC20/paper)
   on decentralized software updates, and validate the prototype. This will
   allow us to fulfill the core requirements for the Priviledge project.

2. **Network and consensus** : provide a *networked version* of the prototype
   along with a basic *ledger consensus* mechanism. The reason is to test the
   prototype in a networked environment.

3. **Delegation and treasury** : enhance the prototype from the previous
   phase by introducing delegation to expert pools for the participation in
   the software update protocol and by integrating, as much as possible, with
   the research results of the treasury system. Note that the there is an
   identified overlap of our work with the treasury system at the level of the
   Ideation phase in the software update lifecycle.

At the moment there are two research tracks that run in parallel with the
implementation work carried out in this repository:

- **Integration with the treasury system**. Common approaches for on-chain
  governance like voting and the delegation to experts will be identified and
  research proposals will be integrated. Other open issues such as an incentive
  scheme to support the delegation will be jointly worked.

- **Secure activation of updates** based on a weaker set of assumptions (not
  requiring the updated ledger to have the same common-prefix and chain-growth
  parameters as the original one)

As the reseach progresses we will incorporate its result into our prototype,
and conversely, inform the reserachers of any insight gained during the
prototyping phase.

## Roadmap

1. :heavy_check_mark: Decentralized Software Updates for Stake Based Ledger
   Systems - Submit research paper on FC20

1. :heavy_check_mark: [Benchmark `hedgehog` generators and compare them with
   `QuickCheck`
   ones](https://github.com/input-output-hk/decentralized-software-updates/issues/42).
   Required to reach a decision on how to test our prototype.

1. :heavy_check_mark: [Implement Ideation
   phase](https://github.com/input-output-hk/decentralized-software-updates/issues/35)

1. :heavy_check_mark: [Define properties of the Ideation
   phase](https://github.com/input-output-hk/decentralized-software-updates/issues/55)

1. :heavy_check_mark: [Proof-of-Concept for testing via Abstract State
   Machines.](https://github.com/input-output-hk/decentralized-software-updates/issues/98)

1. :heavy_check_mark:[Test properties of the Ideation
   phase.](https://github.com/input-output-hk/decentralized-software-updates/issues/55)

1. :heavy_check_mark: [Write a formal spec/design document - Ideation
   Phase](https://github.com/input-output-hk/decentralized-software-updates/issues/33)

1.  :heavy_check_mark: [Prototype integration with consensus as a preparatory
    investigative task for iteration
    2](https://github.com/input-output-hk/decentralized-software-updates/issues/79)

1. :heavy_check_mark: [Write paper on update
   mechanism](https://github.com/input-output-hk/decentralized-software-updates/issues/111)

    1. :heavy_check_mark: [Perform in-depth related work
    analysis](https://github.com/input-output-hk/decentralized-software-updates/issues/86)

    1. :heavy_check_mark: [Revise software updates paper based on comments and enhance with
       experimental
       results](https://github.com/input-output-hk/decentralized-software-updates/issues/102)

    1. :heavy_check_mark: [Perform experimental evaluation for the paper](https://github.com/input-output-hk/decentralized-software-updates/issues/101)

    1. :heavy_check_mark: [Submit a paper to Esorics 2020 or ACM CCS
       2020](https://github.com/input-output-hk/decentralized-software-updates/issues/102)

1. Write an specification of the update mechanism, without treasury and
   delegation.
    1. :heavy_check_mark: Write an informal specification of the activation phase.

1. [Present the update mechanism to other IOHK
   stakeholders](https://github.com/input-output-hk/decentralized-software-updates/issues/59)
    1. Incorporate feedback from the presentation.

1. Finalize executable specification of the ledger rules
    1. :heavy_check_mark:[Implement Approval
       phase](https://github.com/input-output-hk/decentralized-software-updates/issues/61)
    1. [Define and test properties of the Approval
       phase](https://github.com/input-output-hk/decentralized-software-updates/issues/56)
    1. [Define properties of the Activation
       phase](https://github.com/input-output-hk/decentralized-software-updates/issues/58)
    1. :hammer:[Implement Activation
       phase](https://github.com/input-output-hk/decentralized-software-updates/issues/62)

1. :hammer: [Write validation criteria for the
   prototype](https://github.com/input-output-hk/decentralized-software-updates/issues/77)
   (D1.2 Validation Criteria (M30))

1. [Write final report on
   architecture](https://github.com/input-output-hk/decentralized-software-updates/issues/78)
   (D4.3 Final Report on Architecture (M30))

1. [Integrate the prototype with network and consensus
   layers](https://github.com/input-output-hk/decentralized-software-updates/issues/75)
    1. [Test the update mechanism prototype using
       `ouroboros-network`](https://github.com/input-output-hk/decentralized-software-updates/issues/63)

1. [Write final report on validation criteria testing
   results](https://github.com/input-output-hk/decentralized-software-updates/issues/82)
   (D1.3 Use Case Validation (M36))

1.  [Write final report on prototype
    implementation](https://github.com/input-output-hk/decentralized-software-updates/issues/83)
    (D4.4 Report on Tools for Secure Ledger Systems (M36))

1. [Incorporate delegation and
   treasury](https://github.com/input-output-hk/decentralized-software-updates/issues/74)
