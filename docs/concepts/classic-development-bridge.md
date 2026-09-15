# Bridge to Classic Development

Structa Prime should not be positioned as a replacement for classic software engineering.

DTOs, REST APIs, databases, queues, domain services, and typed application code remain appropriate.

The question is **where repeated source interpretation should live**.

## Traditional Pattern

A cross-system application often looks like:

```text
CRM client
   ↓
CRM DTO
   ↓
mapping
   ┐
Billing client
   ↓
Billing DTO
   ↓
mapping
   ├→ Application-specific domain model → business operation
Support client
   ↓
Support DTO
   ↓
mapping
   ┘
```

This is perfectly valid architecture.

The cost appears when the same source understanding is reconstructed for multiple consumers.

## Structa Prime Pattern

```text
CRM ────────┐
Billing ────┼→ reusable semantic meaning → Operation A
Support ────┤                            → Operation B
Product DB ─┘                            → Operation C
```

The application can still use normal DTOs and typed APIs at its own boundary.

Structa Prime attempts to remove repeated source-specific interpretation behind that boundary.

## Integration Surface

With `N` source systems and `M` consumers, direct point-to-point integration can trend toward repeated `N × M` relationships.

A shared semantic layer does not literally eliminate every integration, but it can move the architecture closer to:

```text
sources → shared semantic foundation → consumers
```

This is closer to an `N + M` relationship structure when mappings are reusable.

The exact reduction must be measured in real implementations.

## Schema Change

Traditional:

```text
source change
  ↓
consumer A mapping
consumer B mapping
consumer C mapping
tests / fixtures / DTOs
```

Structa Prime target:

```text
source change
  ↓
semantic mapping update
  ↓
existing semantic contract
  ↓
consumers remain unchanged where the change is absorbable
```

Not every source change can be hidden by a mapping layer. Semantic meaning itself can change, and consumers may still need updates.

## What SP Does Not Remove

Structa Prime does not remove:

- UI development;
- proprietary business logic;
- workflow design;
- all integration code;
- source authentication/authorization;
- infrastructure unrelated to semantic resolution.

The economic proposition should therefore be measured only against the engineering surface SP is designed to reduce.
