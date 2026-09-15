# Architecture Overview

This is the public architecture view. It is intentionally abstracted for investor and public GitHub use.

## Product Architecture

```mermaid
flowchart TB
    subgraph DATA["Client / provider data plane"]
        A[CRM / ERP / billing / APIs / DBs / documents]
    end

    subgraph CORE["Structa Prime Core"]
        B[Source contracts & mappings]
        C[Semantic schema / behavioral metadata]
        D[Semantic value resolution]
        E[Operation runtime]
    end

    subgraph DOMAIN["Domain Intelligence"]
        F[Comparison]
        G[Eligibility]
        H[Validation]
        I[Calculation]
        J[Scoring / reconciliation]
    end

    subgraph CLIENT["Consumers"]
        K[Applications]
        L[APIs]
        M[Workflows]
        N[Agents]
    end

    A --> B
    B --> C
    C --> D
    D --> E
    F --> E
    G --> E
    H --> E
    I --> E
    J --> E
    E --> K
    E --> L
    E --> M
    E --> N
```

## Architectural Boundary

Structa Prime separates two planes.

### Control Plane

Structa Prime owns or governs:

- semantic schemas;
- semantic roles;
- mappings;
- provenance;
- operation definitions;
- processor compatibility;
- versioning;
- domain metadata;
- runtime diagnostics.

### Operational Data Plane

Operational values may remain in client/provider systems where required.

Structa Prime's strategic architecture supports multiple value-access patterns:

1. **Push** — structured values are supplied to SP.
2. **Pull** — SP resolves approved values from registered sources.
3. **Edge** — a customer/network-local component resolves values when residency or network boundaries require it.

Push is the most mature pattern today. Pull/edge represent the strategic direction and should not be presented as universally implemented.

## Semantic Runtime

The semantic runtime is the control layer between heterogeneous source structures and business operations.

It handles:

- context definition;
- schema contracts;
- semantic roles;
- behavioral metadata;
- mapping;
- source authority;
- provenance;
- missing/conflicting values;
- derived semantic values;
- processor compatibility;
- operation orchestration.

## Semantic Value Resolution

A processor should not know whether a value came from:

- MongoDB;
- PostgreSQL;
- a SaaS API;
- a provider feed;
- a parsed document;
- a registered remote source.

It should request a semantic concept.

Example:

```text
outstanding-balance
```

rather than:

```text
lago.invoice.amount_due
```

The intended runtime abstraction is therefore a semantic value provider rather than direct source coupling.

Conceptually:

```text
SemanticValueProvider
├── StoredSemanticValueProvider
├── RemoteSemanticValueProvider
└── EdgeSemanticValueProvider   (future/conditional)
```

## Operation Runtime

Business operations declare the meanings they require.

Example:

```text
RevenueRisk:
  requires:
    - customer-reference
    - monthly-recurring-revenue
    - outstanding-balance
    - usage-change-30d
    - churn-intent
```

The runtime resolves those dependencies and passes normalized values into the processor/operation.

This is the core portability thesis.

## Processor Families

Structa Prime should not scale by writing a bespoke Java processor for every client operation.

The target model is:

```text
semantic runtime
+
generic processor family
+
domain/client configuration
=
business operation
```

Reusable processor families may include:

- comparison;
- eligibility;
- validation;
- scoring;
- formula;
- reconciliation;
- aggregation;
- classification.

Custom code remains appropriate for genuinely specialized algorithms.

## Domain Intelligence

Domain intelligence sits above the generic runtime.

A domain pack can contain:

- semantic vocabulary;
- derived metrics;
- tested formulas;
- processor presets;
- standard validation behavior;
- standard comparison behavior;
- region/product-specific knowledge.

Lending is the first domain.

## Client-Owned Logic

Structa Prime should not absorb all business logic.

A useful boundary is:

| Logic | Primary owner |
|---|---|
| Value resolution / normalization | Structa Prime |
| Generic processor mechanics | Structa Prime |
| Standard domain knowledge | Structa Prime domain pack |
| Client thresholds / policy | Client configuration |
| Proprietary algorithms | Client |
| Workflow / UX | Client |

## AI Role

AI can assist with:

- mapping;
- extraction;
- semantic suggestions;
- diagnostics;
- schema interpretation;
- operation authoring.

Production execution should remain deterministic and auditable where the business operation requires it.

AI is an enabling capability, not the architectural identity of Structa Prime.
