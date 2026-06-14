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

- TRUTH
- LOCALITY
- PROOF
- CONTEXT

## 6. Filter findings

A finding needs:

- concrete evidence;
- future-change failure path;
- AI-coding failure mode;
- human-review impact;
- bounded fix;
- validation path;
- confidence.

## 7. Produce a roadmap

Use three buckets:

- Now: small, high-leverage, verifiable moves;
- Next: changes that need planning;
- Later: monitoring, docs, governance, or larger structural evolution.

Also say what not to do. Avoid grand rewrites and fake compatibility work.
