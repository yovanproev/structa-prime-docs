# Capability-Oriented Runtime

Structa Prime's deeper architectural direction is **operation-centric semantic execution**.

The earlier concept of "capability-oriented runtime" remains valid, but the product implication is now clearer:

> A business operation should declare the semantic concepts it requires, and the runtime should resolve those concepts from the available client/provider environment.

## Core Idea

A processor should not depend directly on one fixed source object structure.

Instead:

```text
Operation
  ↓ declares
Required semantic concepts
  ↓ resolved by
Structa Prime semantic runtime
  ↓ executed through
Generic processor family + configuration
```

## Example — Revenue Risk

```text
requires:
  customer-reference
  monthly-recurring-revenue
  outstanding-balance
  usage-change-30d
  churn-intent
```

Northstar may map these concepts from CRM, billing, support, and product-usage systems.

A different customer can expose different physical structures while satisfying the same semantic requirements.

## Example — Mortgage Eligibility

```text
requires:
  requested-loan-amount
  debt-to-income
  loan-to-value
  credit-score
  occupancy-type
  property-type
  program-type
```

Different lenders can expose those meanings through different schemas.

The eligibility operation should not require a new fixed DTO simply because the provider's physical field names differ.

## Generic Processor Families

The scalable target is not one processor class per client.

Potential reusable families include:

- `ComparisonProcessor`
- `EligibilityProcessor`
- `ValidationProcessor`
- `ScoringProcessor`
- `FormulaProcessor`
- `ReconciliationProcessor`
- `AggregationProcessor`
- `ClassificationProcessor`

Each family consumes semantic inputs and a versioned operation definition.

## Domain Configuration

A domain pack can define:

- semantic vocabulary;
- standard derived values;
- known formulas;
- processor presets;
- compatibility rules;
- region/product patterns.

For lending, concepts may include:

- interest-rate;
- APR;
- loan amount;
- term;
- LTV / CLTV / DTI;
- minimum credit score;
- down payment;
- occupancy;
- property type;
- monthly payment;
- total interest.

## Client Configuration

Client-specific configuration may define:

- thresholds;
- weights;
- formulas;
- ranking rules;
- classification bands;
- provider policy;
- exception handling.

## Proprietary Logic

For genuinely proprietary algorithms, SP should support an external/custom execution boundary rather than force everything into a general-purpose DSL.

Possible patterns:

1. declarative operation definitions;
2. restricted plugin interface;
3. external client business-logic service receiving normalized semantic inputs.

## Why This Matters

If operation definitions are portable across schemas, Structa Prime can reduce the marginal cost of adding:

- a new source;
- a new provider;
- a new consumer;
- a new client;
- a new business operation that reuses existing semantics.

This portability is a hypothesis to validate, not a claim to assume.
