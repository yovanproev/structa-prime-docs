# Semantic Runtime Flow

The latest Structa Prime flow is:

```mermaid
flowchart TB
    A[Physical source representations]
    B[Source contracts / mappings]
    C[Stable semantic roles]
    D[Operation declares required concepts]
    E[Resolve / derive / reconcile values]
    F[Generic processor + domain/client configuration]
    G[Result + semantic trace]
    H[Application / workflow / API / agent]

    A --> B --> C --> D --> E --> F --> G --> H
```

## 1. Physical Representations

A source may expose:

```text
invoice.amount_due
subscription.mrr
tenant_usage_daily.active_users
provider.ratePct
```

Structa Prime does not treat those physical names as the business contract.

## 2. Semantic Mapping

Physical representations are mapped to stable meanings:

```text
invoice.amount_due                  → outstanding-balance
subscription.mrr                   → monthly-recurring-revenue
tenant_usage_daily.active_users    → active-users
provider.ratePct                   → interest-rate
```

## 3. Behavioral Semantics

A semantic role can include more than a business-friendly label.

Metadata can describe:

- purpose;
- processor compatibility;
- eligibility participation;
- actual metric/source;
- severity;
- missing-value behavior;
- ranking direction;
- hard-block behavior;
- derivation inputs.

This allows runtime components to reason about how a concept participates in an operation.

## 4. Operation Dependencies

Operations request semantic concepts.

Example:

```text
CollectionsPriority requires:
  customer-reference
  outstanding-balance
  subscription-status
  monthly-recurring-revenue
```

The operation does not need to know the physical path for each client/source.

## 5. Value Resolution

The runtime resolves required values through available mapped sources.

Resolution can include:

- direct source values;
- derived semantic values;
- source authority;
- reconciliation;
- missing-value handling;
- provenance.

## 6. Processor Execution

The processor operates on semantic inputs.

Examples:

- comparison;
- eligibility;
- validation;
- scoring;
- calculation;
- reconciliation.

The target architecture separates generic processor mechanics from client-specific policy.

## 7. Result and Trace

The runtime returns:

- operation output;
- resolved semantic inputs;
- provenance;
- warnings/blockers;
- rule outcomes where relevant.

This makes the result explainable without exposing every source-specific implementation detail to the consumer.

## Direct vs. Derived vs. Processor Output

These are distinct.

### Direct source value

```text
invoice.amount_due → outstanding-balance = 9600
```

### Derived semantic value

```text
active-users-current = 11
active-users-previous = 29
        ↓
usage-change-30d ≈ -62%
```

### Processor output

```text
RevenueRisk(...)
        ↓
revenue-risk-score = 100
classification = HIGH
```

## Why the Separation Matters

A physical source can change:

```text
tenant_usage_daily.active_users
```

to:

```text
workspace_activity_daily.unique_active_members
```

while the operation still requests:

```text
active-users
```

If only the semantic mapping must change, downstream consumers remain stable.

That behavior is one of the key sandbox tests.
