# Proof Demonstration

Structa Prime needs two different forms of proof:

1. **architecture proof** — the runtime works across heterogeneous sources;
2. **economic proof** — reuse actually removes measurable engineering work.

The second is more important for commercialization.

## Public Playground

The public playground explains the architecture.

The Northstar example shows:

```text
CRM
Billing
Support
Product Usage
    ↓
Reusable semantic meaning
    ↓
Revenue Risk
Collections
Operations Agent
```

It also demonstrates the distinction between:

- direct source values;
- derived semantic values;
- processor outputs.

## Sandbox

The sandbox should validate the cost thesis rather than merely reproduce the same UI with more detail.

### Experiment A — First Operation

Build Revenue Risk traditionally and through SP.

Measure:

- source-specific clients/adapters;
- DTOs;
- mappers;
- transformation code;
- source-specific tests;
- total implementation hours;
- SP semantic onboarding hours.

The SP version does not have to win here.

### Experiment B — Second Operation

Add Collections Priority.

Measure:

- semantic concepts reused;
- new mappings required;
- new source-specific integration code;
- incremental implementation hours.

This is the main reuse test.

### Experiment C — Agent

Add an Operations Agent that consumes the same governed meanings.

Measure whether agent/tool context can reuse existing semantic definitions rather than recreate source knowledge.

### Experiment D — Schema Change

Change a physical source path.

Example:

```text
tenant_usage_daily.active_users
```

to:

```text
workspace_activity_daily.unique_active_members
```

Then compare:

### Traditional

- files changed;
- consumers changed;
- tests changed;
- implementation hours.

### Structa Prime

- semantic mapping changed;
- operation definitions changed or unchanged;
- consumers changed or unchanged;
- mapping tests changed.

## Metrics

The sandbox should report:

- first-operation effort;
- second-operation incremental effort;
- semantic reuse ratio;
- source-specific components;
- consumer-to-source dependencies;
- source-change blast radius;
- affected tests;
- recurring maintenance surface.

## Domain Reference Proof

Northstar validates the horizontal runtime.

A separate lending reference implementation must validate the full product:

```text
multiple lenders
      ↓
shared lending semantics
      ↓
comparison
eligibility
validation
calculation
      ↓
same downstream experience
```

This is where domain intelligence is proven.

## Negative Evidence Is Valuable

The sandbox should be able to falsify the thesis.

Examples of negative evidence:

- semantic onboarding costs more than reuse saves;
- operation #2 still needs nearly the same source-specific work;
- source changes still propagate widely;
- domain processors require substantial bespoke code per provider/client.

If that happens, the architecture must change.

A convincing investor demo should show not only what SP can do, but what engineering work demonstrably disappears.
