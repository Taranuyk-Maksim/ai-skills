# Module Taxonomy

## Table of Contents

1. Naming
2. App/composition modules
3. Feature modules
4. API modules
5. Implementation modules
6. Domain/data modules
7. Core/infrastructure modules
8. UI/design modules
9. Test modules

## Naming

Name modules by ownership and responsibility:

```text
:feature:payments:api
:feature:payments:impl
:feature:checkout
:domain:identity
:data:payments
:core:networking
:design-system
```

Avoid names like `:shared:user`, `:common:business`, `:utils:domain`, or `:misc`.

Reuse is not ownership. If code is reused, identify the product/domain or infrastructure owner.

## App/Composition Modules

App/composition modules assemble the final product: select implementations, configure root navigation, create root DI graph, connect features, and own product flavor/build entry points.

They may depend on implementation modules because they compose the app. They should not contain feature business logic.

## Feature Modules

A feature module owns a user-facing capability or workflow: UI/delivery, state holders, feature use cases, feature domain models, feature-owned data, navigation entries, and feature DI wiring.

Start with a single feature module when no external contract is required. Split into `api`/`impl` when other modules need stable contracts.

## API Modules

API modules are contract boundaries.

Allowed:

- route/key types;
- public interfaces;
- public domain/value models required by contracts;
- result/error types;
- callback/navigator contracts;
- qualifier annotations or extension-point interfaces when consumers need them.

Forbidden:

- UI screens/components;
- ViewModels/state holders;
- concrete repositories/data sources;
- DTOs, database entities, request/response models;
- mappers;
- DI graph/binding implementations;
- resources and generated UI assets;
- implementation-only use cases.

## Implementation Modules

Implementation modules fulfill API contracts and hide concrete behavior.

Typical contents: screens, state holders, use cases, repository implementations, data sources, DTOs/database entities, mappers, resources, DI bindings/graphs, navigation entry providers, platform/SDK adapters.

An implementation module depends on its own API and on other modules' APIs. It should not depend on another feature's implementation.

## Domain/Data Modules

Use separate domain/data modules when complexity justifies it.

Domain modules contain entities, value objects, domain services/use cases, repository interfaces when they are domain contracts, and business rules independent from UI/frameworks.

Data modules contain repository implementations, data sources, DTOs/entities, mappers, caching/sync logic, and SDK/database/network adapters.

If a domain/data concept belongs to one feature only, keep it inside that feature's implementation until a real boundary appears.

## Core/Infrastructure Modules

Core modules are domain-neutral technical capabilities: networking, storage, logging, analytics plumbing, crypto, date/time, permissions/platform adapters, and test utilities.

Do not put product domain logic in core.

## UI/Design Modules

UI/design modules contain reusable visual components, theme, tokens, and UI primitives.

They must not import feature routes, ViewModels, repositories, or product business logic.

## Test Modules

Create test fixture modules only when shared testing support is used by many modules. Otherwise keep tests next to the module they verify.
