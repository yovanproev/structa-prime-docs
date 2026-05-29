# Semantic Contracts

A semantic contract is a schema plus meaning.

It does not only say that a field exists. It defines what the field represents operationally.

## Example

A value may be stored as:

```json
{
  "value": 6.5,
  "x-meta": {
    "role": "apr"
  }
}
```

The important part is not the label `apr`.

The important part is that the runtime can treat the value as a borrowing-cost capability that can participate in comparison, display, filtering, calculation, and analysis.

## Why Contracts Matter

Contracts let the platform move from source-specific extraction to reusable runtime behavior.
