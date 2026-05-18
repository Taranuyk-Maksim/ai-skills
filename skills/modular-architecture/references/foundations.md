# Foundations

## Table of Contents

1. Purpose
2. Boundary tests
3. Clean Architecture rule
4. Coupling and cohesion
5. Granularity
6. Anti-patterns

## Purpose

Use modularization to enforce architecture, not to decorate the project tree.

A good module has one clear owner, one reason to change, a small public surface, hidden implementation details, testable boundaries, acyclic dependencies, and a contract that consumers can understand without reading implementation.

## Boundary Tests

Create a module when at least one is true:

- It is a user-facing feature or cohesive workflow.
- It is a product/domain capability reused by multiple consumers.
- It hides a technology behind an interface.
- It is a domain-neutral infrastructure capability.
- It needs alternate implementations for product flavors, environments, tests, or platforms.
- It has independent build/test/release ownership.
- It exposes route/entry/API contracts that other modules need.

Avoid a module when most are true:

- It has one consumer and no stable contract.
- It exists only because a package/folder became large.
- It forces many public types only to cross the boundary.
- It creates cyclic dependencies or mediator modules with unclear ownership.
- It is named `shared`, `common`, `misc`, or `utils` but contains product logic.
- Every change to the feature would touch all created modules.

## Clean Architecture Rule

Apply the dependency rule: source dependencies point toward policies/contracts and away from concrete mechanisms.

Practical direction:

```text
UI / delivery / framework code
  -> application/use-case policies
  -> domain contracts/entities

implementation modules
  -> api modules

composition/root modules
  -> implementations
  -> APIs
```

Inner layers must not mention outer-layer classes, framework DTOs, database rows, UI state, navigation controllers, DI graph types, or concrete SDK clients.

Boundary data should be simple and convenient for the receiving inner policy. Do not pass database/network rows inward as domain objects.

## Coupling And Cohesion

High cohesion means a module's contents act as one system and share domain/responsibility.

Low coupling means consumers know the module's contract, not internals.

When two modules know too much about each other, either merge them if they are one cohesive system, or extract a small contract/API module owned by the relevant domain.

Do not solve cycles by adding a generic shared bucket.

## Granularity

Start coarse and split under pressure.

Good reasons to split:

- external consumers need a stable API;
- implementation churn should not recompile consumers;
- alternative implementations are needed;
- testing or ownership is clearer;
- navigation/DI composition needs a boundary.

Bad reasons:

- one file grew long;
- every screen must have identical module count;
- "clean architecture" is applied mechanically without complexity;
- `api` and `impl` are created before there is a consumer or hidden implementation.

## Anti-Patterns

- Feature A imports Feature B implementation classes.
- API modules expose DTOs, UI state, ViewModels, screens, resources, or DI bindings.
- Impl modules expose everything as `public`.
- Core modules contain product rules because several features need them.
- Modules are named by reuse relationship (`shared`) rather than ownership.
- Route/API objects carry full domain objects instead of stable IDs.
- Gradle `api(...)` is used everywhere, leaking compile classpaths.
