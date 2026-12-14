# Threat model

- Single fake source: quorum of two independent sources plus consensus.
- Prompt injection: evidence is untrusted data, injection flagged, never obeyed.
- Conflicting or stale sources: NOT_MET, funds stay locked, re-claim allowed.
- Builder self-dealing: only the named builder can claim, only the funder can fund or refund.
- Premature refund: blocked until every milestone was attempted.
- Insolvency: invariant asserted on every save, slices sum to budget.
- Limits: testnet only, public evidence only, logical timestamps, no audit.
