# Review protocol

This protocol is for a read-only architecture health review.

## 1. Set scope

State what is being reviewed and what is not.

```yaml
scope:
  root: "packages/web"
  included_paths: []
  excluded_paths: []
  context_paths_read: []
```

## 2. Identify likely changes

List two to five changes the repo is expected to absorb. If this is unknown, say so and infer cautiously.

## 3. Build the risk profile

Classify the repo's lifecycle and commitments. Do not invent compatibility duties.

## 4. Inspect evidence

Use the smallest evidence set that can answer the question. Prefer direct files, imports, tests, schemas, CI, and generated-code rules over prose.

## 5. Ask the four questions

- **TRUTH**: Where is the source of truth?
- **LOCALITY**: Can semantic changes be completed locally?
- **PROOF**: What proves important behavior has not broken?
- **CONTEXT**: Can repository context mislead humans or agents?

## 6. Apply the review rubric

Use the rubric before writing findings:

| Criterion | Pass condition |
| --- | --- |
| Change relevance | The finding names a plausible future change that may fail. |
| Evidence quality | The finding cites concrete files, schemas, tests, imports, generated artifacts, docs, or CI behavior. |
| Root question | The finding is tied to TRUTH, LOCALITY, PROOF, CONTEXT, or a specific combination. |
| Agent failure mode | The finding explains how a coding agent may make a wrong edit, copy a stale pattern, or trust the wrong context. |
| Human review difficulty | The finding explains why a time-bounded reviewer may miss the issue. |
| Minimal remediation | The recommendation is the smallest anti-decay move that plausibly reduces the risk. |
| Validation proof | The recommendation includes an executable or repeatable check. |
| Risk calibration | The recommendation matches actual commitments and does not invent compatibility burden. |

## 7. Filter findings

A finding needs:

- evidence;
- future change that may fail;
- how an agent may go wrong;
- why human review is hard;
- minimal remediation;
- validation proof;
- risk profile.

Do not report proxy smells by themselves. Large files, duplication, dependency direction, folder shape, and missing patterns matter only when connected to a future failure path and proof gap.

## 8. Produce a roadmap

Use three buckets:

- Now: small, high-leverage, verifiable moves;
- Next: changes that need planning;
- Later: monitoring, docs, governance, or larger structural evolution.

Also say what not to do. Avoid grand rewrites and fake compatibility work.
