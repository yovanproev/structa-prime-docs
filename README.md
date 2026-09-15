# Structa Prime

![Structa Prime](assets/diagrams/00-readme-hero.png)

Structa Prime is semantic execution infrastructure for turning heterogeneous source structures into reusable business meaning and domain operations.

The platform is designed for a recurring software problem: every new application, business operation, integration, or AI agent can end up rediscovering the same source systems, rebuilding the same mappings, and re-encoding the same domain assumptions.

Structa Prime externalizes that meaning so it can be reused.

The current commercial proving ground is **lending and mortgage intelligence**. The broader runtime is being validated through a cross-system sandbox that spans CRM, billing, support, and product-usage data.

---

## The Problem

Modern companies rarely lack APIs or databases.

The expensive part is often what happens after access exists:

- Which customer identifier is authoritative?
- Which field represents outstanding balance?
- Which status actually means active?
- How should two providers' rates or eligibility requirements be compared?
- What changes when a source schema moves or a provider changes terminology?
- How much of that interpretation is rebuilt for the next application?

Traditional software can solve all of this, but it often does so repeatedly through source-specific DTOs, mappers, adapters, queries, transformation logic, and tests.

In established domains, teams also rebuild standard operations such as comparison, validation, eligibility, scoring, and calculation.

Structa Prime targets both layers of repetition.

---

## Product Model

```mermaid
flowchart TB
    S[Source systems and provider structures]
    M[Structa Prime semantic runtime]
    D[Reusable business meaning]
    O[Business operations]
    DI[Domain intelligence where available]
    C[Applications / APIs / workflows / agents]

    S --> M
    M --> D
    D --> O
    DI --> O
    O --> C
```

### 1. Semantic Runtime

Structa Prime separates stable business meaning from changing physical representations.

Examples:

- `invoice.amount_due` → `outstanding-balance`
- `subscription.mrr` → `monthly-recurring-revenue`
- provider-specific rate fields → `interest-rate`
- source-specific identity fields → `customer-reference`

The runtime can then resolve, normalize, derive, reconcile, and trace those concepts for downstream operations.

### 2. Domain Intelligence

Structa Prime is not intended to stop at schema abstraction.

In domains it understands, SP can package reusable:

- semantic vocabularies
- derived metrics
- comparison behavior
- validation behavior
- eligibility infrastructure
- calculations
- scoring/reconciliation processor families
- region/product-specific presets

The first domain is **lending**, including mortgage, consumer, and auto use cases.

### 3. Client Logic and Experience

Clients retain:

- proprietary thresholds and policies
- differentiated scoring or underwriting logic
- workflow design
- user experience
- source-system ownership

The goal is to remove repeated plumbing and standard domain reconstruction without absorbing the client's differentiation.

---

## Operation-Centric Runtime

The deeper technical thesis is that a business operation should be able to declare the **meaning it requires**, rather than bind directly to one physical source shape.

Example:

```text
RevenueRisk requires:
  customer-reference
  monthly-recurring-revenue
  outstanding-balance
  usage-change-30d
  churn-intent
```

A lending operation may require:

```text
MortgageEligibility requires:
  requested-loan-amount
  debt-to-income
  loan-to-value
  credit-score
  occupancy-type
  program-type
```

Structa Prime resolves those semantic dependencies from the available mapped sources and then executes the appropriate processor/runtime logic.

This is the intended path toward operation portability across different client and provider schemas.

---

## Why This Is More Than DTO Abstraction

A generic abstraction layer can make source data easier to consume.

Structa Prime's stronger product thesis is:

```text
source variability
      ↓
reusable semantics
      ↓
reusable operation definitions
      ↓
reusable domain intelligence
      ↓
business capability
```

In a supported domain, mapping a new provider should unlock more than normalized JSON. It should make standard comparison, validation, eligibility, or calculation capabilities immediately reusable.

---

## Current Proof Strategy

Structa Prime uses two complementary proof environments.

### Lending reference implementation

The vertical reference case demonstrates the full stack:

```text
Different lender/provider structures
        ↓
Shared lending semantics
        ↓
Comparison / eligibility / validation / calculation
        ↓
Same downstream application/API layer
```

This validates the original domain-intelligence thesis.

### Northstar sandbox

The Northstar Revenue Risk sandbox validates the horizontal runtime outside finance.

It models a fictional SaaS company using:

- CRM
- billing
- support
- product-usage data

The same semantic foundation is reused across:

- Revenue Risk
- Collections Priority
- Operations Agent

A schema-change scenario tests whether a physical field/path can change while downstream operations remain bound to stable business meaning.

---

## Economic Thesis

Structa Prime should not be judged by whether the architecture is elegant.

It should be judged by whether it reduces measurable engineering work.

The sandbox is being used to compare:

- first-use semantic onboarding cost
- incremental cost of the second and third operations
- source-specific adapters / DTOs / mappers
- integration surface
- schema-change blast radius
- affected tests and fixtures
- reuse of standard domain logic

An important constraint is explicit:

> The first implementation may not be cheaper. The economic advantage must emerge through reuse, domain capability, and reduced change propagation.

See [Engineering Economics & Validation](docs/strategy/economics-and-validation.md).

---

## Competitive Context

The semantic/data abstraction market is not empty.

Relevant adjacent architectures include:

- Palantir Ontology
- Microsoft Fabric Ontology
- Hasura DDN
- Denodo
- Cube
- Atlan
- Snowflake Semantic Views
- Databricks Unity Catalog semantics

Structa Prime does **not** claim that semantic abstraction, source independence, or shared business meaning are unique ideas.

The current differentiation hypothesis is the combination of:

1. **independent business concepts as runtime dependencies**
2. **behavioral semantics attached to those concepts**
3. **operation-centric resolution**
4. **portable operation definitions**
5. **packaged domain intelligence**
6. **a lighter adoption surface**
7. **measurable engineering economics**

See [Competitive Landscape](docs/strategy/competitive-landscape.md).

---

## Go-To-Market

The market does not need to wake up wanting "a semantic runtime."

Structa Prime should enter through funded projects where the underlying pain already exists:

- cross-system applications
- CRM / ERP / billing modernization
- provider/lender onboarding
- customer 360
- collections
- risk
- eligibility
- partner integration
- schema/API migration
- AI-agent access to enterprise business context

The initial commercial wedge remains lending because SP already contains real domain semantics and processor behavior there.

The broader platform opportunity is companies repeatedly building operations across heterogeneous systems.

See [GTM Wedge](docs/gtm/gtm-wedge.md).

---

## Documentation

### Investor
- [Investor Overview](docs/investor-overview.md)
- [Engineering Economics & Validation](docs/strategy/economics-and-validation.md)
- [Competitive Landscape](docs/strategy/competitive-landscape.md)

### Architecture
- [Architecture Overview](docs/architecture/architecture-overview.md)
- [Semantic Runtime Flow](docs/architecture/semantic-runtime-flow.md)
- [Capability-Oriented Runtime](docs/architecture/capability-oriented-runtime.md)

### Concepts
- [Semantic Contracts](docs/concepts/semantic-contracts.md)
- [Bridge to Classic Development](docs/concepts/classic-development-bridge.md)
- [Domain Intelligence](docs/domain/domain-intelligence.md)

### Go-To-Market & Proof
- [GTM Wedge](docs/gtm/gtm-wedge.md)
- [Proof Demonstration](docs/gtm/proof-demonstration.md)

---

## Public Product Surfaces

- Website: https://structaprime.com
- Playground: https://structaprime.com/playground

---

## Repository Status

This repository is a public investor-facing documentation package.

It intentionally does **not** contain:

- proprietary implementation code
- production processor code
- extraction prompts
- private infrastructure topology
- customer credentials
- customer operational data

Where future architecture is described, the documentation distinguishes it from currently implemented behavior.
