# Semantic Contracts

A semantic contract is **structure plus business meaning plus runtime behavior**.

It does not only say that a field exists.

It describes what the field represents and how runtime components may use it.

## Simple Example

A source value may be:

```json
{
  "value": 6.5,
  "x-meta": {
    "role": "apr"
  }
}
```

The useful part is not the literal label `apr`.

The useful part is that the runtime understands this value as a borrowing-cost concept that may participate in:

- comparison;
- display;
- filtering;
- validation;
- calculation;
- ranking;
- explanation.

## Behavioral Semantics

As the runtime evolves, metadata can describe additional behavior.

Illustrative metadata:

```json
{
  "x-meta": {
    "role": "credit-score-min",
    "purpose": "ELIGIBILITY_REQUIREMENT",
    "eligibilityParticipation": true,
    "severity": "BLOCKER",
    "missingBehavior": "UNKNOWN",
    "processorCompatibility": [
      "ELIGIBILITY",
      "COMPARISON"
    ]
  }
}
```

The exact metadata model can evolve.

The important distinction is that meaning is intended to become machine-readable enough to participate in deterministic runtime behavior.

## Source Independence

Two sources can represent the same meaning differently.

```text
lenderA.minimum_fico        → credit-score-min
lenderB.eligibility.score   → credit-score-min
```

A downstream eligibility operation should be able to request:

```text
credit-score-min
```

rather than both physical paths.

## Semantic Roles vs. Canonical Entity Models

Structa Prime may use schemas and logical structures, but the strategic primitive is the reusable business concept.

The runtime should not require every operation to first create one universal canonical entity such as a global `Customer` or `MortgageProduct` model.

This does not mean canonical models are bad. It means they should not be mandatory when an operation only needs a bounded set of stable meanings.

## Contracts Are Bounded

User-defined semantics cannot be arbitrary.

A business operation must define what it can consume and what constitutes a valid semantic input.

This keeps the runtime flexible without making processor behavior unpredictable.

## Why Contracts Matter

Semantic contracts are the bridge between:

```text
source-specific representation
        ↓
stable business meaning
        ↓
portable runtime behavior
```

That bridge is what makes reuse possible.
