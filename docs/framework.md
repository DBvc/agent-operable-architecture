# Framework

Agent-Operable Architecture is a way to review whether a repository can be safely changed by AI-assisted development.

It starts from a plain observation: AI makes edits cheaper, but the hard parts of software architecture remain stubbornly human and systemic.

- Which source of truth is correct?
- How far does one semantic change spread?
- What proves the behavior still holds?
- Which files, docs, examples, and generated artifacts will a coding agent read or copy?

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
