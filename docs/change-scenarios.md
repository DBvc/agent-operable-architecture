# Change scenarios

Architecture only matters through change.

Before judging a repository, ask what changes it is expected to absorb. A finding without a credible future change is usually a smell report, not an architecture diagnosis.

## Common scenarios

- Add a new entity state.
- Change a permission rule.
- Add a new product workflow.
- Change an API or schema.
- Migrate stored data.
- Update pricing, billing, or payment behavior.
- Upgrade a dependency.
- Split or merge a module.
- Generate a new client or type surface.
- Turn a prototype into a product feature.

## What to record

For each likely change, record:

```yaml
change_scenario:
  name: "add suspended user state"
  expected_owner: "domain/user"
  touched_surfaces:
    - domain model
    - API DTO mapping
    - billing behavior
    - UI labels
    - tests
  risk_if_missed: "billing may treat suspended users as active"
  proof_needed: "status mapping exhaustiveness test"
```

## Why scenarios matter

The same structure can be healthy or unhealthy depending on expected change.

A flat folder can be fine for a tiny prototype. The same flatness can become dangerous if the system must absorb frequent changes to auth, billing, data lifecycle, and external APIs.

A broad compatibility layer can be essential for a public SDK. The same layer can be dead weight in an internal tool with no external consumers.
