# Core questions

Agent-Operable Architecture uses four questions. They are meant to find root causes, not to fill a checklist.

## TRUTH: where is the truth?

Look for the owner of facts and decisions.

Bad signs:

- same status enum in domain, API, UI, and analytics;
- API DTO treated as domain model;
- cache invalidation owner unclear;
- fixture becomes hidden business rule;
- two modules write the same state.

Good signs:

- one obvious owner for core states and rules;
- boundary mappings are generated or exhaustive;
- invariants are named and enforced;
- examples and fixtures are not confused with policy.

## LOCALITY: can likely changes stay local?

Look at the blast radius of one semantic change.

Bad signs:

- feature-private rules exported from shared barrels;
- feature modules import each other directly;
- a common change touches unrelated packages;
- public surface grows accidentally;
- circular or hidden bidirectional coupling.

Good signs:

- change paths follow ownership;
- shared code is truly shared;
- public exports have owners;
- cross-module changes are protected by contracts.

## PROOF: what proves important behavior?

Look for executable proof of important behavior.

Bad signs:

- tests only mirror implementation;
- important rule exists only in prose;
- contract behavior has no regression test;
- CI checks exist but do not protect the risky invariant;
- migration or schema behavior is untested when data commitments exist.

Good signs:

- tests name domain invariants;
- contract tests protect public surfaces;
- type/schema checks prevent stale mappings;
- manual verification paths are explicit for high-risk flows.

## CONTEXT: will the repo context mislead humans or agents?

Look at what a coding agent or new maintainer will read first.

Bad signs:

- `AGENTS.md` or `CLAUDE.md` points to stale files;
- generated code is not marked;
- old examples look authoritative;
- module entrypoints are obscure;
- rules live only in tribal memory.

Good signs:

- authoritative files are easy to find;
- generated code says it is generated;
- local docs match code and tests;
- top-level instructions point to current sources of truth.
