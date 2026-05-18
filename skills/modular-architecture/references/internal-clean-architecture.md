# Internal Clean Architecture

## Table of Contents

1. Layer direction
2. Feature internals
3. Domain rules
4. Data rules
5. UI rules
6. Mapping

## Layer Direction

Inside a module, source dependencies should point toward policies/contracts:

```text
ui / delivery
  -> application / use cases
  -> domain contracts and models

data / infrastructure
  -> domain contracts and models
```

Composition/DI wires concrete data implementations to domain/application contracts.

Do not make domain/application code depend on UI, database rows, network DTOs, DI frameworks, navigation controllers, or platform SDK clients.

## Feature Internals

For a feature implementation module:

```text
impl/
  presentation/
    Screen
    Route/container
    State/Intent/Effect
    ViewModel or state holder
  domain/
    use cases
    feature entities/value objects
    repository interfaces when only feature-owned
  data/
    repository implementations
    data sources
    DTOs/entities
    mappers
  di/
    bindings/graph/factories
  navigation/
    entry providers
```

Adapt package names to the repository's convention. Keep responsibilities separate even if files live in a flatter package structure.

## Domain Rules

Domain/application code should express business language, be independent from UI/framework details, contain reusable or complex business logic, have small use cases with one responsibility, and be unit-testable without app composition.

Do not create use cases mechanically for trivial one-line repository calls unless the project enforces strict use-case access.

## Data Rules

Data code should implement repository/source contracts, own DTOs/database entities, map external data formats into domain/public models, hide SDK clients and persistence details, and handle caching/sync where appropriate.

Do not expose data source classes, DTOs, database rows, or network response models through API modules or domain contracts.

## UI Rules

UI code should render state, send user events/intents, call public feature contracts or ViewModel/state holder APIs, and avoid business logic/data source calls.

If the module uses Compose/ViewModel MVI, use `$android-mvi` for concrete rules.

## Mapping

Map at boundaries:

- DTO/database entity -> domain/public model in data.
- Domain/public model -> UI state in presentation/state holder.
- Route ID -> loaded domain model through repository/use case in destination.

Boundary data should be simple and stable.
