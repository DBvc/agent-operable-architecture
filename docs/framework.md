# Framework

Agent-Operable Architecture is a software architecture framework for codebases that humans and AI agents can understand, change, and verify.

It starts from a plain observation: AI makes edits cheaper, but the hard parts of software architecture remain stubbornly human and systemic.

It uses four root questions:

- Where is the source of truth?
- Can semantic changes be completed locally?
- What proves important behavior has not broken?
- Can repository context mislead humans or agents?

A repository is agent-operable when the next likely change can be made with bounded context, bounded blast radius, and executable proof.

## The review order

Do not begin with patterns. Begin with the work the system must survive.

1. Identify likely change scenarios.
2. Identify the repo's risk profile and real commitments.
3. Ask the four core questions: TRUTH, LOCALITY, PROOF, CONTEXT.
4. Report only findings with concrete evidence and a plausible future-change failure path.
5. Recommend the smallest anti-decay move that can be validated.

## Why this is not pattern review

Clean Architecture, DDD, Hexagonal Architecture, DRY, dependency direction, and small functions are still useful. But they are not verdicts.

They matter when they protect truth, locality, proof, or context. They do not matter when they only make a simple system look more sophisticated.

## Compatibility is conditional

Some systems need strong compatibility discipline. Public SDKs, migrations, payment flows, external APIs, long-lived user data, and security boundaries deserve serious protection.

Other systems do not. An internal prototype that will live for two weeks does not need the same versioning, rollout, and rollback machinery as a public platform.

The rule is simple:

> Do not demand compatibility. Identify commitments. Protect the commitments that exist.
