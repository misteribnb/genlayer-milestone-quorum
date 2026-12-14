# MilestoneQuorum

Multi-party milestone escrow on GenLayer with evidence quorum. Built by MisteriBNB (GenLayer Portal), wallet `0xd61DBd798DE3961d5128fc2581af8b9B297475cD`, X @Go099x.

## Why this exists
Grant and bounty milestones are usually verified by one reviewer clicking through links. MilestoneQuorum locks the full budget up front, then releases each milestone slice only when at least two independent live evidence sources support completion under validator consensus. Rejected milestones stay locked and can be re-claimed with better evidence. Nothing auto-releases.

## Flow
`create_project -> fund_project -> claim_milestone (per milestone, quorum evidence) -> RELEASED | REJECTED -> refund_unreleased`

- Up to 12 milestones, each with amount and checkable criteria naming public evidence.
- Builder claims with 2+ distinct https URLs. Validators fetch every source live, quote exact excerpts, and count supporting sources.
- Release requires verdict MET and supporting_sources >= 2. Conflict, staleness, injection, or ambiguity keeps funds locked.
- Funder can reclaim unreleased slices only after every milestone was attempted at least once.
- Invariant on every mutation: `locked >= obligations`.

## Honest limits
Testnet only, not audited. Evidence must be public https. Criteria quality decides outcome quality. Caller-supplied logical timestamps for rehearsal; production should bind chain time.

## Layout
- `contracts/milestone_quorum.py` GenVM v0.6 Intelligent Contract
- `docs/ARCHITECTURE.md`, `docs/THREAT_MODEL.md`
- `examples/project.json` labeled sample project
- `tests/test_invariants.py` offline tests
- `index.html` demo page, sample data labeled as sample

## Status
Not deployed yet. On-chain proof will be added after the first testnet run.
