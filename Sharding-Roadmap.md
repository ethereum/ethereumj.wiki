#### Change log
Date        | Action                  | Author
:---------- | :---------------------- | :---------------
2018-28-06  | Initial draft           | Mikhail Kalinin
2018-02-08  | Beacon chain section updated according to [Sharding spec v2.1](https://notes.ethereum.org/SCIg8AH5SA-O4C1G1LYZHQ?view), [Epoch-less Casper FFG](https://ethresear.ch/t/epoch-less-casper-ffg-liveness-safety-argument/2702), [Beacon chain RPJ mini-spec](https://ethresear.ch/t/beacon-chain-casper-ffg-rpj-mini-spec/2760) | Mikhail Kalinin
2018-26-09  | Move *Casper* and *BLS* milestones to Beacon chain section. Update *Block proposers* timing with 8 weeks, that is how much time it took to get it ready. Mark *Block proposers* as completed | Mikhail Kalinin
2018-20-11  | Mark *Attesters with primitive signature aggregation* as completed in 6 instead of 3 weeks | Mikhail Kalinin
2018-27-11  | Moves *Phase1. Shards* out of scope. Extends Roadmap with minimal libp2p implementation in Java and adds Beacon chain network stack implementation. | Mikhail Kalinin

* * *
### Timeline:
### 5 months. Alpha release: Standalone Beacon chain

- [X] **2 weeks. Main chain validator contract with RANDAO**

   Initial stage. Addresses [Main chain changes](https://notes.ethereum.org/SCIg8AH5SA-O4C1G1LYZHQ?view#Main-chain-changes) section of the spec omitting `prioritize(block_hash, value)` method. RANDAO seeding is being implemented here. There is a deposit contract published [here](https://github.com/ethereum/beacon_chain/blob/master/contracts/validator_registration.v.py), it might need to be improved.

- [X] **8 weeks. Block proposers**

   Block production part of the Beacon chain, see details under [Beacon chain processing](https://notes.ethereum.org/SCIg8AH5SA-O4C1G1LYZHQ?view#Beacon-chain-processing) section. This step implies an implementation of block import process that includes state transition, validator set shuffling and a stub for fork choice rule. Keeping real fork choice rule for the next step as [new fork choice rule](https://ethresear.ch/t/beacon-chain-casper-ffg-rpj-mini-spec/2760) tied to attesting.

- [X] **6 weeks. Attesters with primitive signature aggregation**

   Introduce attesters. Update block production and processing with aggregated signature, see [details](https://notes.ethereum.org/SCIg8AH5SA-O4C1G1LYZHQ?view#Checking-attestation-signatures). XOR'ed signatures are going to be used as a primitive aggregation scheme. When attestation is ready, stubbed fork choice rule will be replaced with a real one.

- [ ] **2 weeks. Finality**

   Introduce Casper FFG running on the beacon chain. Details are in [Casper FFG RPJ mini-spec](https://ethresear.ch/t/beacon-chain-casper-ffg-rpj-mini-spec/2760).

- [ ] **3 weeks. Full signature aggregation scheme**

   Replace primitive signature scheme with BLS one. The description is [here](https://ethresear.ch/t/pragmatic-signature-aggregation-with-bls/2105).
  
- [ ] **3 weeks. Prototype of network layer**

   This stage aims to get a network layer for beacon chain in as short and _determined_ time as it's possible, having no fallback into sharding network R&D. We would like to use gossipsub protocol as a transport layer solution but if there is a risk of falling in development with unpredicted time resources we will go with plan B. The plan B is to implement a modified version of ETH subprotocol which will be suitable for beacon chain data structures. The time will show us the way.

### 1+ month(s). Beta release: Wired Beacon Chain
  
- [ ] **1+ month. Minimal Java implementation of libp2p**

   Addresses a part of libp2p that is required by Beacon chain networking stack which is based on gossipsub protocol. Parts of libp2p spec that should be implemented are listed [here](https://github.com/ethresearch/p2p/issues/4#issuecomment-436702674)

- [ ] **4 weeks. Beacon chain wire protocol**

   The wire protocol is not yet designed and it will be doable only when Beacon chain spec gets solidified. But at the moment Prysmatic Labs has something for their [Demo release](https://medium.com/prysmatic-labs/ethereum-2-0-prysm-demo-release-v0-0-0-78d33e9cdbdf) and it might be a good way to hit this direction.
  

* * *
&ast; This roadmap is not final and may be changed according to changes in [Ethereum 2.0](https://github.com/ethereum/eth2.0-specs/blob/master/specs/core/0_beacon-chain.md) specification