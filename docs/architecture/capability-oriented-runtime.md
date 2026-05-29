# Capability-Oriented Runtime

![Capability-Oriented Runtime](../../assets/diagrams/05-capability-oriented-runtime.png)

Structa's deeper architectural direction is capability-oriented runtime execution.

## Core Idea

Processors should not depend directly on one fixed object structure.

Instead, they should declare the semantic capabilities they require.

Example:

```text
A loan comparison processor may require:
- provider
- product
- borrowing cost
- loan amount
- term
- currency
```

If the schema and dataset expose compatible semantic capabilities, the processor can execute.

## Why This Matters

This is what allows one runtime to operate across multiple source structures without rebuilding the feature layer every time.

## Containment

User-defined semantics must still be bounded.

The platform should allow semantic extension inside contracts that define what a feature or processor needs to produce.

This keeps the system flexible without becoming arbitrary.
