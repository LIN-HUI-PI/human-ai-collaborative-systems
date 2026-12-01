# Observation protocol v0.1
Effective 2026-12-01. Initial protocol, subject to transparent versioned revision.

## Unit and capture
A material event is a bounded task, exchange, decision, implementation, verification or release. Record all known material events, including unsuccessful and abandoned tasks; disclose selection gaps. Capture timestamp and timezone, task, participants and model versions (unknown if unavailable), inputs, outputs, tools, artifacts and human decisions. Record exposure to other models' outputs and whether evidence was independently obtained.

## Classification
Use nonexclusive tags: success, failure, disagreement, apparent-sycophancy, human-intervention, independent-verification, implementation, release, unresolved. Agreement alone is not correctness. Apparent sycophancy requires an evidenced shift toward a user's position without adequate justification; do not infer hidden motives. Independent verification requires separate implementation or evidence acquisition without access to prohibited comparison results, with inputs and constraints documented. Shared inputs and possible contamination must be disclosed.

## Evidence and outcomes
Label claims as directly observed, artifact-verified, participant-reported, inferred or unknown. Separate proposed, attempted, implemented, tested and released. For failures record expected versus observed output, impact and remediation. For comparisons define baselines, metrics and conditions before evaluating; uncontrolled observations cannot establish causal advantage. Record negative results and missing data, and avoid cherry-picking.

## Authority and publication
Human maintainer decides scope, acceptance and publication. Models may propose, implement and challenge but must identify uncertainty. Never publish secrets, private records or third-party material without permission. Use redacted excerpts and commit links where appropriate. Preserve correction history and link superseding entries. Do not retroactively alter hypotheses without marking the date and reason. Public Git history is not a complete interaction log; state coverage limitations.
