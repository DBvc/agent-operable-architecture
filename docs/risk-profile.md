# Risk profile

Architecture review should match the repository's actual risk.

A prototype, an internal admin page, a payment service, and a public SDK should not receive the same recommendations.

## Profile dimensions

```yaml
risk_profile:
  lifecycle: prototype | internal_tool | product | platform | public_library | regulated_or_security_sensitive | unknown
  expected_lifetime: days | weeks | months | years | unknown
  users: none | internal | customers | external_developers | unknown
  persisted_state: none | local | database | external_system | unknown
  public_surface: none | internal_api | public_api | sdk_or_package | unknown
  high_stakes_paths:
    - auth
    - permissions
    - billing
    - payments
    - privacy
    - compliance
  compatibility_relevance: high | medium | low | not_applicable | unknown
  rollback_relevance: high | medium | low | not_applicable | unknown
```

## Commitments

A commitment is something future changes must not casually break.

Examples:

- public API behavior;
- persisted data shape;
- external clients;
- released package contract;
- migration window;
- long-lived user workflow;
- security or privacy boundary;
- payment or billing invariant;
- explicit product promise.

Compatibility is a response to commitments. It is not an aesthetic requirement.

## Two bad mistakes

The first mistake is under-protecting a committed surface: changing a public API without consumer scan, or migrating data without proof.

The second mistake is over-protecting an uncommitted surface: adding versioning, adapters, feature flags, and rollout code to a throwaway internal prototype.

Both are architecture debt. One hides risk. The other manufactures complexity.
