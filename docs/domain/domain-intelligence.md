# Domain Intelligence

Structa Prime's original product thesis included semi-automatic processors for well-understood domains.

That remains a core strategic asset.

The discovery of a broader semantic runtime should **strengthen** the domain model, not replace it.

## Why a Pure Abstraction Layer Is Not Enough

If Structa Prime only converts:

```text
provider_field_x → interest-rate
```

into normalized data, the customer still has to build the useful business capability.

The stronger product is:

```text
provider-specific structures
        ↓
shared domain semantics
        ↓
reusable comparison / eligibility / validation / calculation
        ↓
client application
```

## Domain Pack

A Structa Prime domain pack can contain:

- semantic vocabulary;
- role definitions;
- derived values;
- processor compatibility;
- tested formulas;
- validation behavior;
- operation templates;
- regional/product presets;
- diagnostics.

## Lending as the First Domain

Current/target lending concepts include:

- provider;
- product;
- program type;
- loan purpose;
- interest rate;
- APR;
- loan amount;
- term;
- rate structure;
- monthly payment;
- total interest;
- credit score minimum;
- down payment;
- LTV / CLTV / DTI;
- property type;
- occupancy type;
- currency.

## Reusable Operations

### Comparison

Normalize provider products and compare semantically equivalent attributes.

### Eligibility

Resolve requirements and applicant/request inputs, then execute versioned rules.

Possible output:

```json
{
  "eligible": true,
  "score": 82,
  "blockers": [],
  "warnings": [],
  "estimatedDti": 0.37,
  "estimatedMonthlyPayment": 1812,
  "ruleOutcomes": []
}
```

### Validation

Detect missing, inconsistent, invalid, or incompatible domain values.

### Calculation

Use semantic inputs in reusable calculation formulas.

### Scoring / Ranking

Apply domain or client configuration to normalized inputs.

## Ownership Boundary

A scalable split is:

### Structa Prime owns

- semantic definitions;
- processor mechanics;
- standard formulas;
- standard domain interpretation;
- versioning;
- provenance;
- diagnostics.

### Client/provider owns

- proprietary thresholds;
- risk policy;
- special exceptions;
- differentiated algorithms;
- workflow decisions;
- UX.

## Why This Can Become Defensible

Generic semantic infrastructure can be copied or matched by larger platforms.

Accumulated domain intelligence is harder to replicate because it contains:

- validated vocabulary;
- tested operation behavior;
- domain-specific edge cases;
- reusable formulas;
- region/product knowledge;
- compatibility metadata.

The intended company shape is therefore:

> **horizontal semantic runtime + vertical domain intelligence**
