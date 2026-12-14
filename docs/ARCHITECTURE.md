# Architecture

Different shape from a single-case escrow: one funded budget, many milestone slices, quorum evidence per slice. State is one JSON ledger in a `str` field for reliable Studio persistence and single-read audit. Judging runs under `prompt_comparative`; each validator fetches all sources independently. Release is deterministic given the judgment: MET plus at least two supporting sources, otherwise locked.
