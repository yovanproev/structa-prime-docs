# Investor Overview

## One-Line Description

**Structa Prime externalizes business meaning from changing source systems and combines it with reusable domain intelligence, so teams can build and maintain cross-system business operations with less repeated engineering.**

## The Problem

Enterprise data is technically accessible, but its business meaning is repeatedly reconstructed.

A new application may need to understand:

- where the customer identity lives;
- which billing field represents an outstanding balance;
- how one provider's rate structure corresponds to another's;
- how eligibility requirements should be interpreted;
- how a source change propagates through downstream consumers.

This work usually appears as source-specific adapters, DTOs, mapping code, transformation logic, queries, tests, and application-specific domain models.

The problem compounds as more consumers are added.

In established domains, companies also rebuild standard business capabilities such as:

- comparison;
- validation;
- eligibility;
- scoring;
- calculation;
- reconciliation.

Structa Prime targets both forms of duplication.

## Product Thesis

Structa Prime has three product layers.

### 1. Semantic Runtime

Physical source representations are mapped to stable business concepts.

The runtime is responsible for:

- semantic mapping;
- value resolution;
- normalization;
- provenance;
- derivation;
- conflict handling;
- missing-value behavior;
- versioning.

Business operations can then depend on concepts rather than one fixed source representation.

### 2. Domain Intelligence

Where Structa Prime understands a domain, it can provide reusable:

- domain vocabulary;
- standard calculations;
- derived metrics;
- processor families;
- operation templates;
- product/region presets.

The first commercial domain is lending.

### 3. Client Logic and Experience

Clients retain proprietary rules, risk appetite, workflows, user experience, and operational source ownership.

Structa Prime is not intended to become the client's system of record or universal owner of proprietary business logic.

## Why Now

Several established platforms are normalizing the idea that business meaning can become infrastructure:

- Palantir uses an operational Ontology of objects, links, functions, and actions.
- Microsoft Fabric Ontology separates enterprise concepts from data bindings.
- Snowflake, Databricks, and Cube expose governed semantic models for analytics and AI.
- Atlan packages governed context for AI use cases.
- Hasura and Denodo reduce different forms of source and integration coupling.

This reduces category-education risk.

The remaining opportunity is not to prove that semantic abstraction is a valid idea. It is to prove that Structa Prime's implementation can remove a meaningful amount of engineering work for ordinary software operations and supported domains.

## Current Commercial Wedge

The first commercial wedge is **lending and mortgage intelligence**.

This domain has:

- fragmented provider data;
- inconsistent terminology;
- frequently changing product conditions;
- repeated calculations;
- comparison requirements;
- eligibility logic;
- provider-specific structures.

Structa Prime already contains domain-oriented processor concepts for mortgage, consumer, and auto scenarios.

The strategic direction is to turn those processors into reusable processor families plus domain configuration, rather than one bespoke implementation per client.

## Horizontal Validation

The Northstar Revenue Risk sandbox tests whether the same semantic runtime is useful outside finance.

Northstar models one customer across:

- CRM;
- billing;
- support;
- product usage.

It then reuses the same semantic meanings across:

1. Revenue Risk;
2. Collections Priority;
3. an Operations Agent.

The sandbox also simulates a physical schema change while preserving the semantic concept used by downstream operations.

## Economic Thesis

Structa Prime should win on measurable economics, not category language.

Key metrics include:

- engineering hours to first operation;
- incremental hours for operation #2 and #3;
- semantic reuse ratio;
- source-specific code avoided;
- consumer-to-source dependency count;
- schema-change blast radius;
- tests/fixtures affected by source changes;
- standard domain logic reused.

The first SP implementation may be neutral or even more expensive because semantic onboarding is real work.

The thesis is that the cost curve improves as meaning is reused.

## Buying Motion

Customers are unlikely to search for "semantic runtime."

The natural entry points are funded projects such as:

- new cross-system applications;
- provider onboarding;
- CRM / ERP / billing modernization;
- customer 360;
- collections;
- risk;
- eligibility;
- partner integration;
- system consolidation;
- AI-agent enterprise access.

The initial sale should be attached to one concrete operation, not a company-wide ontology program.

Expansion follows if subsequent operations reuse the same semantic foundation at materially lower marginal cost.

## Competitive Position

Structa Prime does not claim uniqueness in:

- semantic abstraction;
- logical data models;
- keeping data in source systems;
- serving applications or AI from a shared layer;
- source-change decoupling;
- running business logic above an abstraction layer.

The stronger differentiation hypothesis is the combination of:

- independent semantic roles;
- behavioral metadata;
- operation-declared semantic dependencies;
- runtime resolution from meaning to physical representation;
- packaged domain intelligence;
- light/bounded adoption;
- measurable engineering economics.

## What Must Be Proven

The key risks are empirical:

1. Semantic onboarding may cost too much.
2. Second and third operations may not become materially cheaper.
3. Processors may remain too bespoke.
4. Remote/live source resolution may recreate integration complexity.
5. Larger platforms may converge on similar operation patterns.
6. Horizontal infrastructure may be difficult to sell without a concrete project wedge.

The sandbox and lending reference implementation are intended to produce evidence against these risks.

## Long-Term Direction

If the runtime and reuse economics are validated, Structa Prime can become:

> **a lightweight semantic execution layer that allows business operations to depend on reusable meaning rather than repeatedly binding to heterogeneous source structures.**

The long-term defensibility is likely to come from the combination of runtime mechanics, accumulated domain intelligence, automated semantic onboarding, and validated cost advantage—not from the word "semantic."
