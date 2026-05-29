# Architecture Overview

![Public Platform Architecture](../../assets/diagrams/01-public-platform-architecture.png)

This is the public architecture view. It is intentionally abstracted for investor and public GitHub use.

## Main Layers

### Dynamic Runtime Frontend

The frontend is schema-driven. It does not need to know every domain object statically in advance.

It renders and configures live features based on resolved semantic metadata.

### Semantic Runtime Platform

The semantic runtime platform is the control layer.

It handles:

- context definition
- schema contracts
- semantic resolution
- runtime metadata
- orchestration
- publication boundaries

### AI Structuring Layer

The AI structuring layer turns fragmented sources into structured semantic data.

It may use scraping, parsing, document extraction, and AI-assisted normalization.

### Structured Semantic Data

Structured data is stored in a runtime-ready form so that processors and features can consume meaning instead of brittle source-specific shapes.

### Domain Runtime Services

Domain services execute vertical-specific logic such as comparison, eligibility, scoring, calculation, recommendation, and analytics.

The important design principle is that processors consume semantic capabilities rather than fixed DTO shapes.
