# Core questions

Agent-Operable Architecture uses four questions. They are meant to find root causes, not to fill a checklist.

## TRUTH: Where is the source of truth?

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

Review output:

- name the authoritative file, schema, module, service, or process;
- show where competing truth appears;
- explain which future change may update one place but not another.

## LOCALITY: Can semantic changes be completed locally?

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

Review output:

- describe the likely change;
- list the surfaces that must change together;
- distinguish intentional cross-boundary coordination from accidental spread.

## PROOF: What proves important behavior has not broken?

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

Review output:

- identify the important behavior or commitment;
- name the executable or repeatable proof;
- state what remains unproven.

## CONTEXT: Can repository context mislead humans or agents?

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

Review output:

- name the misleading context path;
- explain why it looks authoritative;
- describe how an agent or human reviewer may follow it into the wrong change.
