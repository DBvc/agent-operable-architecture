# Evaluation

This framework should be judged by review quality, not by how complete it sounds.

## Good signs

A review based on this framework should:

- report fewer decorative findings;
- identify root ownership and proof problems;
- avoid punishing simple systems for being simple;
- avoid adding compatibility burden without commitments;
- state uncertainty clearly;
- produce fixes that can be validated.

## Bad signs

A review is weak if it:

- starts from a pattern and hunts for violations;
- reports large files without change impact;
- says “add tests” without naming the invariant;
- treats generated duplication as hand-written knowledge duplication;
- claims compatibility risk without external commitments;
- recommends a rewrite before proving smaller moves cannot work.

## Suggested eval cases

1. A prototype with flat structure and no public commitments.
2. A public SDK with accidental breaking API changes.
3. A payment flow with happy-path tests but no idempotency proof.
4. A repo where `CLAUDE.md` points to a stale source of truth.
5. A large shared module that is healthy because it has clear ownership and contract tests.
6. A small module that is unhealthy because one business rule is copied into three surfaces.
7. A generated client that looks handwritten and receives direct edits.
8. A data migration that has forward proof but no rollback or restore proof despite real data commitments.

## Metrics

Track:

- precision of findings;
- false positives from over-architecture;
- missed source-of-truth splits;
- quality of validation suggestions;
- whether human reviewers accept the findings;
- whether follow-up changes reduce repeated mistakes.
