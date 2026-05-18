---
name: modular-architecture
description: "Clean modular architecture for creating new software modules from scratch. Use when designing or implementing new feature, domain, data, core/infrastructure, API, or implementation modules; defining api/impl boundaries; applying Clean Architecture dependency direction; choosing public contracts; wiring optional tools such as Navigation 3, Metro DI, or Android MVI; reviewing Gradle api vs implementation exposure; or validating that new modules have high cohesion, low coupling, and hidden implementation details."
---

# Modular Architecture

Use this skill to create new modules with clear ownership, clean internal architecture, and explicit public/private boundaries.

This is not a migration/refactoring skill. Do not plan large code moves from old modules unless the user explicitly asks for migration. The default task is: design and implement the new module correctly from zero.

## Load Only What The Task Needs

- Deciding whether a module should exist and what owns it: read `references/foundations.md`.
- Choosing module type, name, and directory structure: read `references/module-taxonomy.md`.
- Designing public API and hidden implementation modules: read `references/api-impl-boundaries.md`.
- Designing clean internal layers inside a module: read `references/internal-clean-architecture.md`.
- Writing Gradle dependencies and deciding `api` vs `implementation`: read `references/gradle-boundaries.md`.
- Adding optional tool integration: read `references/tool-integrations.md`.
- Reviewing or validating a new module design: read `references/validation.md`.

Related skills:

- Use `$navigation3` for concrete Jetpack Navigation 3 route, back stack, and entry-provider implementation details.
- Use `$metro-di` for concrete Metro graph, binding, scope, and multibinding implementation details.
- Use `$android-mvi` for concrete Compose/ViewModel state, intent, and effect implementation details.

## Core Principles

- Create modules by ownership and responsibility, not by folder size.
- Prefer high cohesion and low coupling.
- Keep source dependencies pointing inward toward policies/contracts and away from concrete mechanisms.
- Use `api` modules for stable contracts and `impl` modules for concrete behavior.
- Never let API modules depend on implementation modules.
- Avoid feature implementation to feature implementation dependencies.
- Keep implementation details `internal` or hidden in an `impl` module.
- Expose only the smallest contract consumers need.
- Prefer `implementation(...)` Gradle dependencies; use `api(...)` only when public ABI requires it.
- Add modules only when they create real boundaries: independent ownership, hidden implementation, alternate implementations, smaller compile surface, safer cross-feature integration, or focused tests.

## New Module Workflow

1. Identify the requested capability, owner, consumers, and whether consumers need only a contract or the full implementation.
2. Choose the smallest module shape that preserves the boundary.
3. Define public contracts first: routes, interfaces, public models, errors/results, and extension points.
4. Define implementation internals separately: UI, state holders/ViewModels, use cases, repositories, data sources, DTOs, mappers, DI, resources.
5. Decide dependency direction and Gradle exposure before writing files.
6. Add optional tool integration only where needed: navigation in route/entry modules, DI in impl/composition modules, MVI in UI modules.
7. Validate imports, public API leaks, dependency cycles, and targeted compile/test tasks.

## Role-Based Execution

When a task is large, think in these roles and execute only the relevant ones:

- Boundary Architect: define ownership, module names, public consumers, and dependency direction.
- API Author: write contracts, route keys, public models, and interface boundaries.
- Implementation Author: write concrete screens/state holders/use cases/repositories/data sources/mappers.
- Tool Integrator: wire Navigation 3, Metro DI, Android MVI, resources, or platform integrations only if the module needs them.
- Validation Reviewer: check public leaks, Gradle exposure, imports, cycles, and compile/test commands.

Do not create separate agent processes unless the user explicitly asks for parallel agents.

## Standard Module Shapes

Single self-contained module:

```text
:feature:checkout
  public feature entry point if needed
  internal UI/state/use cases/data
```

Use this when no other module needs a stable contract yet.

API/impl split:

```text
:feature:checkout:api
  CheckoutRoute
  CheckoutNavigator or CheckoutEntry contract
  CheckoutRepository interface only if consumed externally
  public CheckoutResult / CheckoutError / ID value types

:feature:checkout:impl
  screens
  state holders / ViewModels
  use cases
  repository implementations
  data sources / DTOs / mappers
  DI bindings
  navigation entry providers
  resources
```

Use this when another module needs to navigate to the feature, depend on behavior, or compile against a stable contract without implementation.

Core/infrastructure module:

```text
:core:networking
  HTTP client abstraction or configured infrastructure
  interceptors
  serialization adapters
```

Use this only for domain-neutral technical capabilities. Product/business rules belong to product/domain-owned modules.

## Output Requirements

When giving a design or implementing a module, always state:

- module paths;
- owner and responsibility;
- public API contents;
- private implementation contents;
- dependency direction;
- required Gradle `api` and `implementation` dependencies;
- optional tool skills to use next, if relevant;
- validation commands/searches.

If a requested module would be over-split, cyclic, or leak implementation details, state the issue and choose the smallest clean alternative.

## Sources

- Android modularization guide: https://developer.android.com/topic/modularization
- Android common modularization patterns: https://developer.android.com/topic/modularization/patterns
- Android app architecture UI/domain/data guidance: https://developer.android.com/topic/architecture
- Gradle Java Library plugin API/implementation separation: https://docs.gradle.org/current/userguide/java_library_plugin.html
- Clean Architecture dependency rule: https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html
