# Semantic Runtime Flow

![Semantic Runtime Flow](../../assets/diagrams/03-semantic-runtime-flow.png)

The Structa flow is:

```text
Define Context
    ↓
Create Contract
    ↓
Structure Data
    ↓
Normalize Meaning
    ↓
Activate Processors
    ↓
Generate Features
```

## Key Insight

The schema is not only a data shape.

It is a semantic contract that helps the runtime understand:

- what a value means
- how it should be rendered
- how it can be queried
- which processors can use it
- what features can be generated from it

## Practical Meaning

A classic application usually starts from fixed DTOs and fixed workflows.

Structa starts from semantic contracts and lets runtime components interpret available capabilities.
