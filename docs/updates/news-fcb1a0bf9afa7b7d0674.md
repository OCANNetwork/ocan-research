[Web whitepaper](https://ocan.network/research/v1/whitepaper.html) · [PDF](https://ocan.network/research/v1/whitepaper.pdf) · [Roadmap](https://ocan.network/research/v1/roadmap.html)

# OCAN roadmap
**Independent Chains. United Strength.**

Open Chain Alliance Network is building a sovereign Layer 0. Pioneer is the development network. Its test units have no real value. The [explorer](https://ocan.network/explorer/) publishes a view of private test activity. A public testnet, mainnet and native currency launch each require a separate release decision.

## Completed in controlled tests

- **Native ledger.** Signed transfers changed account balances. Independent replay checked state commitments. The lab rejected duplicate transfers and recovered from interrupted operation.
- **Network recovery.** Four voters on one host survived one voter going offline. An even split halted progress. A separate two-host drill recovered a voter and verified a transfer. One operator controlled both hosts.
- **Developer workflow.** Private trials covered wallet recovery, an invited client, faucet access and test transfers. A read-only client can inspect published status and sample receipts. Public snapshots rely on the publisher.
- **Economic experiments.** Separate simulations tested contribution accounting, cross-asset payouts, delegation and funded rewards. These results confer no rights to real assets.

## Active · Pioneer preparation

Blockchain Development and Validation are checking application replay, recovery and the boundaries of validator eligibility. SKYNET coordinates bounded work and records review results. The next decisive test is whether separately controlled operators can join, rotate keys, recover and leave while maintaining one agreed history. An observer earns no votes by synchronizing.

## Planned · public testnet

1. Reproduce the build and genesis on independently operated machines. Document voting power, failure domains and the conditions under which finality stops. Demonstrate safe recovery, signing continuity and a reviewed membership change.
2. In parallel, qualify test-only accounts, faucet limits, peer discovery, a bounded transaction API, receipt verification, SDK examples and explorer indexing. An outside developer must be able to follow the guide from a clean installation to a verified transfer.
3. Review both paths together. Publish trust assumptions, workload measurements, incident procedures and known limitations. Open access only after independent security and release review with a distinct network identity and isolated assets.

## Planned · V1 qualification and native activation

- Demonstrate one external chain event through source-specific finality, correction handling and single-use recording on the sovereign ledger. Keep execution and consent local to the originating network. Expand only after each additional route passes its own review.
- Compare reserve and redemption scenarios under stress. Require explicit decisions on supply, issuance, fees, governance, validator incentives, custody and enforceable rights. Test funded rewards, delegation and owner revocation separately.
- Exercise upgrades and recovery with independent operators. Require reproducible builds, security audits, economic and legal review, incident readiness and explicit mainnet authorization. Real-value native $OCAN requires separate approval. There is no interim external-chain $OCAN token.

## Research and later expansion

Hybrid account signatures have been exercised privately. Validator migration, wallet compatibility and performance under realistic load still need testing. Each independent chain controls its own migration.

SKYNET will track failures through corrections and independent replay. SIA studies those outcomes locally. Proposed optimizations must improve held-out workloads within resource limits and support rollback. V1 can advance without a SIA promotion.

Longer-term work includes cooperative protection by consent, broader cross-chain participation, owner-directed liNFT activity, privacy, identity, commerce, tokenization, distributed resources and machine services. Each expansion needs evidence of benefit to participating communities.

Milestone changes require dated evidence, independent validation and publication review. A passing simulation advances only the tested scope.


---

# Open Chain Alliance Network

Independent Chains. United Strength.

Technical whitepaper · Review edition 01 · 25 December 2026

OCAN is building a sovereign Layer 0 where independent networks can cooperate on services, security and settlement while retaining control of their assets and rules.

Pioneer is a development network. All native units described in the experiments are test assets. Public voting and real-value issuance remain closed.

## Why coordinate across chains?

A merchant sells a service on one network. A customer pays there and wants a receipt that another application can use. The merchant knows what was delivered. The payment network knows what settled. Neither record alone proves both facts.

### The coordination problem

A payment can appear before it becomes final. A router may submit it for someone else. Two indexers may report the same payment under different labels. If each report creates a reward, an application can pay twice for one sale. If the application waits on a central coordinator for every trade, an outage can interrupt unrelated activity.

### OCAN’s approach

Keep the service and its payment on the customer’s network. Let a chain-specific verifier establish what happened there. Record only the authorized consequence on OCAN’s own ledger. A delayed reward should leave an ordinary external transaction free to complete.

This is the purpose of Layer 0 in OCAN. Participating communities choose what to share. A developer can integrate a receipt reader before supporting payments. A network can share a fraud warning without admitting a new validator or giving anyone control of its assets.

> Evidence guide. Implemented describes working code. A drill describes a bounded test result. A proposal needs review and release. Research identifies a question that could change the design.

## A sovereign state machine

Pioneer implements native transfers. Its consensus processes order transactions and its application computes the resulting state. The development stack uses CometBFT and an application interface called ABCI. Production consensus and membership remain open decisions.

### A transfer in three steps

1. A wallet signs an operation bound to a network, sender, recipient, integer amount, sequence number and expiry. The network identity separates otherwise similar development environments.
2. The application checks authorization, input bounds, sequence and funds. A valid transfer debits and credits the same number of atomic units. A replay must fail even after the node reopens its database.
3. Validators commit a block. A verifier checks the expected network and voting set, the signed header and the resulting state commitment. Verifying one particular payment also requires evidence connecting that payment to the committed history.

### What the tests establish

A recorded engine exercise processed 128 pre-signed transfers in eight blocks. It rejected 128 replays and nine invalid cases and reopened the persistent store. This tests application behavior. It excludes user signing time and network consensus, so it cannot establish public throughput or finality latency.

> Design constraint. External prices, provider responses and model outputs must enter through explicit, authenticated inputs. Every honest replica must compute the same result from the same ordered inputs.

## Who can finalize a block?

In the Pioneer field drill, four validators had equal voting power. A commit required more than two thirds of the voting power, or three votes. With two voters unavailable, the remaining pair must wait. A timeout alone cannot turn that pair into a quorum.

### Recovery under one operator

In a temporary two-machine exercise, three voters advanced while a fourth was absent. The returning voter caught up. All four balances under comparison agreed and a verifier checked the test transfer receipt. A digest linked the destination to an earlier Pioneer event. No external assets moved.

The permanent lab’s four voters share a host. One operator controlled both machines in the separate drill. Distinct keys test the protocol’s mechanics, but common administration can expose all voters to the same failure.

### The next trust boundary

The design assumes less than one third of voting power behaves maliciously and that communication eventually recovers for progress. Independent operators must demonstrate separate key control, peer discovery, join and exit procedures, and safe restoration without signing conflicting histories.

A recovery exercise should isolate a voter, restore a certified snapshot, replay missing history and compare commitments with peers. If signing history is uncertain, the operator must keep the key offline while resolving the discrepancy.

> Release evidence. Preserve the validator set at each height. A client verifying an older receipt needs the rules and signers that applied then.

## From observation to settlement

The proposed coordination protocol gives applications a common way to describe an event while preserving each chain’s definition of finality. Discovery, verified messaging, reserve admission and collateral eligibility are separate decisions.

### Example · one paid service

1. Quote the service, beneficiary, currency, costs, expiry and failure terms. Obtain consent. An agent must show a delegation that still permits this action. The service remains usable without rewards.
2. Execute locally. Record the network and genesis, transaction, instruction or log position, fee component and asset. Bind that event to a separate order identifier and the accepted delivery.
3. Verify inclusion and finality under the source rules. Where settlement depends on a parent chain, include its applicable settlement and dispute conditions. Hold stale or conflicting evidence for review.
4. Reconcile the controlled balance and mark the order and source event together. A retry returns the prior outcome. A replacement block triggers review before an unpaid claim can proceed.

### Where evidence ends

Isolated work has checked a Bitcoin transaction against pinned historical headers and tested Ethereum inclusion fixtures. The Bitcoin sample depends on a checkpoint. The Ethereum fixtures establish no independent finality. Neither result qualifies a general bridge.

> Cooperative security. Participants could exchange signed warnings and corrections. Each recipient decides whether to act. A warning conveys no authority to seize assets, change another network’s rules or reverse its transactions.

## Native utility and earned income

$OCAN is the sole planned native currency. The design calls for minting on the sovereign ledger under adopted issuance rules. No temporary external-chain $OCAN is planned. Proposed uses include network fees, service settlement and compensation for verified participation.

### A fee is only the starting point

The customer’s payment may include someone else’s principal, network costs or fees owed to other providers. Only the collected portion earned for OCAN’s delivered service can enter the revenue account. Deduct execution, refunds, liabilities, losses and other applicable costs before allocating surplus.

A treasury receipt might be a contribution, an internal transfer or returned capital. Record each separately. A market quote can change an asset valuation without generating realized income. Issuing more units establishes neither demand nor liquidity.

### Proposed reward settlement

Eligible paid services and qualifying purchases from projects by OCAN could reward users and authorized agents. Require independent evidence of genuine activity, source control and the native beneficiary. Exclude circular transfers, related-party activity and manufactured trades.

Only verified positive net surplus can finance transaction rewards. Reserve existing native units first. Consume the entitlement and transfer the units in one ledger operation. A second claim against a new campaign must still resolve to the original event. A later reversal creates an explicit deficit.

> Open decisions. Fee schedules, reward limits, validator compensation, supply, allocations and vesting still need economic review. No event automatically mints a reward.

## Reserves and participation

The intended reserve holds a changing mix of eligible native coins. A historical design requirement asks whether someone contributing BTC could later redeem into SOL. The answer depends on rights, custody, prices and available SOL at the time of exit.

### Two models under test

The redeemable model links issuance to verified contributions and tracks units committed to exits. An isolated prototype exercised a burn and a partial payout in test assets. A production design must handle stale prices, concentration, simultaneous exits and an interruption between submission and confirmation. A timeout cannot safely release funds already in transit.

The utility model separates issuance from the reserve and offers no automatic exit. It provides a comparison for stress tests and cannot by itself meet the cross-asset redemption requirement. Neither model establishes a peg, guaranteed liquidity or a legal claim.

### Delegation without double counting

Proposed pledges could let BTC, ETH or SOL holders participate without running a validator. A balance signature proves control at a point in time. Security weight requires an enforceable lock, stated penalty conditions, a dispute process and a verifiable release. A pledged coin cannot also back redemption.

The proposed liNFT is an owner-controlled asset that could delegate or stake within revocable permissions. Its owner should see the authorized activity, costs, results and exit terms. A checkout receipt alone cannot establish that an activity produced a return.

> Separate accounts must track reserves, security collateral, operating treasury, earned revenue and outstanding reward obligations.

## Automation and protocol change

SKYNET coordinates development and operations. Its specialist workflows can stage code and run checks. A successful eligibility test tells a reviewer whether a proposed action meets the tested conditions. It cannot change a validator key or authorize a release.

### Learning with measurable results

Architecture defines an acceptance test. Engineering builds the change. A separate validator reproduces it and records failures. Integration and release review follow. A recurring failure should become a corrective task with a regression case.

SIA develops local intelligence independently. A useful experiment might compare two ways to schedule receipt verification under load. Run both against the same saved events, compare errors and resource use, and reject any change that alters the accepted history. Pioneer can advance while SIA learns.

### Post-quantum migration

The native transfer prototype pairs Ed25519 with ML-DSA-65. An isolated test rejected a missing second signature. This covers one authorization path. Validator keys, recovery tools, external wallets and attestors have their own dependencies. Network-wide post-quantum resilience remains a research and migration objective.

### Governed upgrades

Proposed changes should identify a version, activation height, review record and recovery procedure. Rehearse old and new clients, key rotation and rollback boundaries in isolation. After finalization, preserve history through a reviewed forward correction. Governance thresholds and emergency powers remain open.

> Consensus membership, treasury custody and agent permissions must remain separate. A model recommendation grants none of them.

## The path to public participation

### Available · inspect Pioneer

Open the [Pioneer explorer](https://ocan.network/explorer/) and compare a test receipt with the [published snapshot](https://ocan.network/api/pioneer.json). Check the transaction identifier, height and confirmation height. Both views depend on the publisher. Agreement checks presentation consistency. It cannot establish independent consensus.

An invited wallet has exercised a faucet and sent Test OCAN. A read-only client can inspect published receipts. Public transaction submission and voting admission remain closed.

### Active · prepare a public testnet

Rehearse independent validator control, membership changes, rotation and recovery. Have an external developer use documented tools to obtain test units, preview fees, sign a transfer and verify its receipt. Exercise abuse limits, monitoring and incident response. Opening access requires review and explicit authorization.

### Planned · qualify V1 and native activation

Verify an external adapter through finality and duplicate rejection. Reconcile economic prototypes and adopt monetary rules. Require reproducible builds, independent audits, custody and legal review, operational readiness and an explicit release decision. Keep unqualified financial modules disabled.

### Research · expand participation

Evaluate wallet recovery, independent indexing, liquidity and automated clients with disclosed costs and conflicts. Broader goals include privacy, identity, commerce, tokenization, decentralized resources and payments between machines. Each integration needs evidence of useful service to its community.

> Evidence boundary. This edition summarizes development records through 25 December 2026. A milestone depends on demonstrated behavior and release approval. No launch date or market access is promised.
