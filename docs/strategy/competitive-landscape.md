# Competitive Landscape

> **Purpose:** investor-facing architectural comparison based on public product mechanics, not marketing category labels.

The market already contains mature products using terms such as:

- semantic layer;
- ontology;
- context layer;
- supergraph;
- logical data layer;
- data product.

These terms are not interchangeable.

The relevant comparison is:

1. What does the customer create?
2. What becomes the first-class artifact?
3. What does the consumer request?
4. What happens at runtime?
5. Where does business meaning live?
6. What engineering work is removed?

## Summary

| Product | Primary artifact | Main runtime/consumer pattern | Relationship to SP |
|---|---|---|---|
| **Structa Prime** | Semantic roles + behavioral metadata + operation definitions + domain packs | Operation requests meanings; runtime resolves values and executes processor/domain behavior | Reference |
| **Palantir Ontology** | Object types, properties, links, actions, functions | Operational apps and workflows run directly on ontology objects and behavior | Closest broad semantic/operational philosophy |
| **Microsoft Fabric Ontology** | Entity types, properties, relationships, data bindings | Fabric tools/agents query enterprise concepts bound to OneLake data | Strong conceptual overlap; Fabric ecosystem and ontology model |
| **Hasura DDN** | Models, commands, relationships, supergraph metadata | Applications query a unified GraphQL/REST API over connected sources | Strong developer/data-access overlap; API/domain model is primary abstraction |
| **Denodo** | Base/derived virtual views and governed data products | Consumers query logical views/data products across distributed sources | Strong source-independence/data-virtualization overlap |
| **Cube** | Cubes, measures, dimensions, joins, access rules | Analytics/apps/agents query governed analytical semantics | Analytics/query-centric |
| **Atlan CES** | Context repository + semantic model + governed asset references | AI/analytics engines consume use-case context | AI context/governance-centric |
| **Snowflake Semantic Views** | Logical tables, relationships, facts, dimensions, metrics | SQL/AI query over Snowflake semantic models | Analytical semantic model |
| **Databricks UC Semantics** | Metric views, business terms/pages, domains | Humans/AI query governed KPIs and business context | Analytics/catalog semantics |

## Palantir Ontology

Palantir's Ontology models real-world concepts through:

- object types;
- properties;
- link types;
- action types;
- functions;
- interfaces.

Palantir explicitly describes the Ontology as an operational layer that combines semantic elements with action/function behavior.

This is the clearest counterexample to any claim that SP uniquely connects semantics with operational software.

### Key distinction for SP

Structa Prime is attempting a much lighter, bounded adoption surface and is exploring independent semantic dependencies plus portable operations without requiring adoption of a full enterprise operating platform.

Official references:

- https://www.palantir.com/docs/foundry/ontology/core-concepts
- https://www.palantir.com/docs/foundry/object-backend/overview
- https://www.palantir.com/docs/foundry/functions/overview

## Microsoft Fabric Ontology

Fabric Ontology defines:

- entity types;
- properties;
- relationships;
- data bindings.

Microsoft explicitly supports conceptual modeling before data binding, including untyped properties that become operational after binding.

This is close to the idea of defining business meaning independently from one physical table.

### Key distinction for SP

Fabric Ontology is built inside the Fabric/OneLake architecture and models enterprise entities/relationships. SP is testing a smaller operation-centric runtime and domain intelligence layer across client/provider systems.

Official references:

- https://learn.microsoft.com/en-us/fabric/iq/ontology/overview
- https://learn.microsoft.com/en-us/fabric/iq/ontology/how-to-create-entity-types

## Hasura DDN

Hasura DDN uses:

- connectors;
- source introspection;
- models;
- commands;
- relationships;
- supergraph metadata;
- GraphQL/REST interfaces.

Its strength is developer productivity and unified data/API access across heterogeneous sources.

### Key distinction for SP

Hasura's primary abstraction is the developer-facing model/supergraph/API. SP's intended primitive is a reusable semantic role that can become a dependency of a business operation independently of one canonical API entity.

This is a difference in architecture, not a claim that Hasura cannot implement similar behavior through models/functions.

Official reference:

- https://hasura.io/blog/a-guide-to-building-a-unified-data-access-layer-on-domain-rest-apis

## Denodo

Denodo's logical layer builds:

- base views;
- derived views;
- global/logical models;
- governed data products.

Consumers access virtual views/data products without requiring physical replication of all source data.

### Key distinction for SP

Denodo's stable artifact is the logical view/data product. SP is testing business concepts and operations as the reusable runtime boundary, with domain processors above it.

Official references:

- https://community.denodo.com/docs/html/accessible/9.1/vdp/administration/general_architecture/logical_layer/logical_layer.html
- https://community.denodo.com/
- https://www.denodo.com/en/denodo-platform/subscriptions

## Cube

Cube maps data sources into analytical models containing:

- measures;
- dimensions;
- joins;
- access rules;
- pre-aggregations.

Its semantic layer is optimized for governed analytics and query generation.

### Key distinction for SP

Cube primarily answers analytical query consistency/performance. SP targets operational business operations and domain processors, although both share the idea of defining meaning once for multiple consumers.

Official references:

- https://docs.cube.dev/docs/data-modeling/cubes
- https://docs.cube.dev/docs/data-modeling/joins

## Atlan Context Engineering Studio

Atlan CES builds a use-case-scoped context repository containing:

- linked governed assets;
- dimensions;
- facts;
- relationships;
- derived metrics;
- filters;
- verified queries;
- custom instructions.

It deploys this context to AI/analytics engines.

### Key distinction for SP

Atlan's current use case is primarily governed context for AI/analytics. SP targets deterministic application/business-operation execution as a first-class use case.

Official references:

- https://docs.atlan.com/product/capabilities/governance/context-engineering-studio
- https://docs.atlan.com/product/capabilities/governance/context-engineering-studio/concepts/whats-in-a-context-repository

## Snowflake Semantic Views

Snowflake Semantic Views define:

- logical tables;
- relationships;
- facts;
- dimensions;
- metrics;
- verified queries.

### Key distinction for SP

Snowflake is primarily a warehouse-native analytical semantic model. SP is designed around heterogeneous operational/source environments and processor execution.

Official reference:

- https://docs.snowflake.com/en/user-guide/views-semantic/overview

## Databricks Unity Catalog Semantics

Unity Catalog semantics currently includes:

- metric views;
- domains;
- business concept pages;
- certification/deprecation.

Metric views define reusable business KPIs once for runtime querying.

### Key distinction for SP

Databricks centers governed analytical meaning within the lakehouse/catalog ecosystem. SP's target is semantic dependency resolution for software operations plus vertical domain intelligence.

Official references:

- https://docs.databricks.com/gcp/en/uc-semantics
- https://docs.databricks.com/aws/en/uc-semantics/metric-views

## What SP Should Not Claim as Unique

Do not claim uniqueness in:

- keeping data in source systems;
- semantic abstraction;
- schema decoupling;
- shared business vocabulary;
- serving AI agents;
- logical data modeling;
- business logic above an abstraction layer.

All exist in established products in different forms.

## Current Differentiation Hypothesis

The combination that remains strategically interesting is:

### 1. Independent semantic concepts

Operations can request concepts without first requiring one universal canonical entity model.

### 2. Behavioral semantics

Meaning includes how values participate in runtime behavior.

### 3. Operation-centric dependencies

Operations declare the concepts they require.

### 4. Runtime resolution

The runtime resolves/derives/reconciles required concepts from the mapped environment.

### 5. Portable operations

The same operation definition should be reusable across heterogeneous schemas once equivalent meaning is mapped.

### 6. Domain intelligence

Supported domains provide real business capability above the semantic layer.

### 7. Lightweight adoption

A customer can start with one bounded operation rather than a company-wide ontology/data-platform program.

### 8. Measurable economics

The proposition is lower repeated engineering cost, not semantic terminology.

## Competitive Standard

If Hasura, Denodo, Palantir, Fabric, or another platform can deliver the same target operation with equal or lower adoption and engineering cost, then SP does not have an advantage for that use case.

The sandbox should therefore compare implementation mechanics and cost—not marketing labels.
