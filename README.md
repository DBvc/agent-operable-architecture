# Agent-Operable Architecture

A practical framework for architecture health in AI coding repositories.

AI coding makes code editing cheaper. It does not make truth, review, validation, or context cheap. A repository that is easy for an agent to edit can still be hard for a human to trust.

Agent-Operable Architecture asks a smaller question than “is this codebase beautiful?”:

> Can a fallible coding agent and a bounded human reviewer make the next likely change safely, with small enough context and explicit proof?

This repository is a working engineering framework, not a standard. It is meant to help architecture reviews, repository health checks, and AI-coding readiness audits stay grounded in evidence instead of pattern worship.

## The frame

Start with two calibrations:

1. **Likely change scenarios**: what changes must this repo absorb?
2. **Risk profile**: what commitments does this repo actually have?

Then review four questions:

1. **TRUTH**: where is the truth?
2. **LOCALITY**: can likely changes stay local?
3. **PROOF**: what proves important behavior?
4. **CONTEXT**: will the repo context mislead humans or agents?

Compatibility, migration, rollout, rollback, and versioning are not universal architecture duties. They matter when the repository has real commitments: public APIs, persisted data, external clients, package releases, long-lived workflows, security or money paths, or explicit product promises.

## Repository map

```text
docs/
  framework.md              Overview and framing
  framework.zh-CN.md
  change-scenarios.md       How to reason from likely changes
  change-scenarios.zh-CN.md
  risk-profile.md           How to calibrate rigor by real commitments
  risk-profile.zh-CN.md
  core-questions.md         TRUTH / LOCALITY / PROOF / CONTEXT
  core-questions.zh-CN.md
  review-protocol.md        Evidence-first review protocol
  review-protocol.zh-CN.md
  evaluation.md             How to evaluate the framework and skills built on it
  evaluation.zh-CN.md
  glossary.md               Terms
  glossary.zh-CN.md

templates/
  repo-profile.yaml
  change-scenario.md
  architecture-finding.md
  review-report.md

scripts/
  collect_repo_signals.py   Optional read-only repo signal collector

evals/
  cases.json
  rubric.yaml
```

## Use it for

- architecture health review;
- repo decay diagnosis;
- AI coding readiness audit;
- source-of-truth and ownership cleanup;
- validation topology review;
- context hygiene review for agent workflows.

## Do not use it for

- enforcing a favorite architecture pattern;
- requiring compatibility where no commitment exists;
- turning every smell into a refactor;
- replacing concrete PR review;
- making claims without file-level evidence.

## Status

Version: `0.2`

This framework is intentionally small. Its value should be judged by whether it improves real architecture reviews: fewer decorative findings, clearer root causes, better validation, and fewer AI-generated changes that drift away from the intended model.
