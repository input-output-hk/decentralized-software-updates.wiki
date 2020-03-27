This roadmap defines the scope of our work within the [Priviledge
project](https://priviledge-project.eu/) as well as integration points with
other parts of the Cardano project (both research and development).

The roadmap is defined along the four phases in the lifecycle of a software update, namely: a) *Ideation*, b) *Implementation*, c) *Approval* and d) *Activation*, which is based on our current research results for [decentralized software updates for stake-based ledger systems](https://github.com/input-output-hk/decentralized-software-updates/tree/master/papers/FC20/paper).  This roadmap consists of three main iterations over this lifecycle:
 1. **Iteration 1: Priviledge Delivery** :  This iteration's main goal is to build a prototype that incorporates the bulk of the current research results on decentralized software updates and at the same time fulfiil the core requirements for the Priviledge project.
 2. **Iteration 2: Network and Consensus** : This iteration's main goal is to provide a *networked version* of the prototype along with a basic *ledger consensus* mechanism. The reason is to test the prototype in a networked enviroinment.
 3. **Iteration 3: Delegation and Treasury** :  This iteration's main goal is to enhance the prototype from the previous iteration by introducing delegation to expert pools for the participation in the software update protocol and by integrating, as much as possible, with the research results of the treasury system. Note that the there is an identified overlap of our work with the treasury system at the level of the Ideation phase in the software update lifecycle.

At the moment there are two research tracks that run in parallel with the
implementation work carried out in this repository:

- Integration with the Treasury system. Common approaches for on-chain governance like voting and the delegation to experts will be identified and research proposals will be integrated. Other open issues such as an incentive scheme to support the delegation will be jointly worked.
- Secure activation of ledger changes based on a weaker set of  assumptions (not requiring the updated ledger to have the same common-prefix and chain-growth parameters as the original one)

As the reseach progresses we will incorporate its result into our prototype,
and conversely, inform the reserachers of any insight gained during the
prototyping phase.

**Iteration 1: Priviledge Delivery**
1. :heavy_check_mark: Decentralized Software Updates for Stake Based Ledger Systems - Submit research paper on FC20
2. :heavy_check_mark: [Benchmark `hedgehog` generators and compare them with `QuickCheck` ones.](https://github.com/input-output-hk/decentralized-software-updates/issues/42)

***Ideation Phase***

3. :heavy_check_mark: [Implement Ideation phase](https://github.com/input-output-hk/decentralized-software-updates/issues/35)
4. :heavy_check_mark: [Define properties of the Ideation phase](https://github.com/input-output-hk/decentralized-software-updates/issues/55)
5. :heavy_check_mark: [Proof-of-Concept for testing via Abstract State Machines.](https://github.com/input-output-hk/decentralized-software-updates/issues/98)
6. :heavy_check_mark:[Test properties of the Ideation phase.](https://github.com/input-output-hk/decentralized-software-updates/issues/55)
7. :heavy_check_mark: [Write a formal spec/design document - Ideation Phase](https://github.com/input-output-hk/decentralized-software-updates/issues/33)

***Software Update Benchmarking and paper Submission***
1.  :heavy_check_mark: [Prototype integration with consensus as a preparatory investigative task for iteration 2](https://github.com/input-output-hk/decentralized-software-updates/issues/79)
1. [Write paper on update mechanism](https://github.com/input-output-hk/decentralized-software-updates/issues/111)
    1. :hammer: [Perform in-depth related work analysis](https://github.com/input-output-hk/decentralized-software-updates/issues/86)
    1. [Revise software updates paper based on comments and enhance with experimental results](https://github.com/input-output-hk/decentralized-software-updates/issues/102)
    1. :hammer:[Perform experimental evaluation for the paper](https://github.com/input-output-hk/decentralized-software-updates/issues/101)
    1. :question:[Implement single-node benchmarking set-up](https://github.com/input-output-hk/decentralized-software-updates/issues/101)
    1. [Submit a paper to Esorics 2020 or ACM CCS 2020](https://github.com/input-output-hk/decentralized-software-updates/issues/102)
1. [Present the update mechanism to other IOHK stakeholders](https://github.com/input-output-hk/decentralized-software-updates/issues/59)
1. [Integrate ideation with consensus](https://github.com/input-output-hk/decentralized-software-updates/issues/100)

***Approval Phase***

1. [Define properties of the Approval phase](https://github.com/input-output-hk/decentralized-software-updates/issues/56)
11. :hammer:[Implement Approval phase and Test Properties](https://github.com/input-output-hk/decentralized-software-updates/issues/61)
12. [Write a formal spec/design document - Approval Phase](https://github.com/input-output-hk/decentralized-software-updates/issues/33)

***Activation Phase***

1. [Define properties of the Activation phase](https://github.com/input-output-hk/decentralized-software-updates/issues/58)
14. :hammer:[Implement Activation phase and Test Properties](https://github.com/input-output-hk/decentralized-software-updates/issues/62)
15. [Write a formal spec/design document - Activation Phase](https://github.com/input-output-hk/decentralized-software-updates/issues/33)

***Priviledge Deliverables***

1. :hammer: [Write validation criteria for the prototype](https://github.com/input-output-hk/decentralized-software-updates/issues/77) (D1.2 Validation Criteria (M30))
19. [Write final report on architecture](https://github.com/input-output-hk/decentralized-software-updates/issues/78) (D4.3 Final Report on Architecture (M30))

**Iteration 2: Network and Consensus**

1. [Implement second iteration of the update mechanism](https://github.com/input-output-hk/decentralized-software-updates/issues/75)
2. [Test the update mechanism prototype using `ouroboros-network`](https://github.com/input-output-hk/decentralized-software-updates/issues/63)

***Priviledge Deliverables***

1. [Write final report on validation criteria testing results](https://github.com/input-output-hk/decentralized-software-updates/issues/82) (D1.3 Use Case Validation (M36))
23.  [Write final report on prototype implementation](https://github.com/input-output-hk/decentralized-software-updates/issues/83) (D4.4 Report on Tools for Secure Ledger Systems (M36))

**Iteration 3: Delegation and Treasury**
1. [Implement third iteration of the update mechanism](https://github.com/input-output-hk/decentralized-software-updates/issues/74)