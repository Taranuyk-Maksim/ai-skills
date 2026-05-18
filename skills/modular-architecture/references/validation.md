# Validation

## Table of Contents

1. Architecture checklist
2. API checklist
3. Impl checklist
4. Gradle checklist
5. Tool checklist
6. Searches
7. Build/test commands

## Architecture Checklist

- Module has one owner and one responsibility.
- Module name expresses product/domain/infrastructure ownership.
- Boundary creates real value, not just folder organization.
- Dependency direction is acyclic.
- Consumers depend on contracts, not implementations.
- Business logic is not placed in generic shared/core buckets.
- Public surface is minimal.

## API Checklist

- Contains contracts/public models only.
- No screen, ViewModel, state holder, resource, mapper, DTO, database entity, SDK client, or DI binding implementation.
- Public types are stable and domain/product language.
- API dependencies are minimal.
- Gradle `api(...)` is used only for public ABI exposure.

## Impl Checklist

- Depends on its own API when an API module exists.
- Hides implementation classes with `internal` where possible.
- Contains concrete data/UI/DI/navigation/resource code.
- Does not expose DTOs or implementation models across module boundaries.
- Does not depend on other feature impl modules.

## Gradle Checklist

- Module is included in settings/catalog according to repo convention.
- Plugins are the lightest required set.
- `implementation(...)` is default.
- `api(...)` dependencies are justified by public ABI.
- No dependency cycles.
- App/composition module depends on impl modules only for assembly.

## Tool Checklist

Navigation:

- Routes/contracts live in API.
- Entry providers/screens live in impl.
- Cross-feature navigation imports API only.

DI:

- Impl binds implementations to API contracts.
- Root/composition graph can reach impl bindings.
- API modules contain no implementation bindings.

MVI/UI:

- Screens render state and send intents.
- ViewModels/state holders own logic.
- UI state is primitive/display-ready.

## Searches

Public API leaks:

```bash
rg "Dto|Response|Request|Entity|Mapper|Screen|ViewModel|StateHolder" path/to/api
rg "compose|ui\\.|resources|generated|impl" path/to/api
```

Feature impl leaks:

```bash
rg "project\\(.*:impl" feature domain core
rg "import .*\\.impl\\." feature domain core
```

Gradle exposure:

```bash
rg "api\\(" path/to/module/build.gradle.kts
rg "implementation\\(project\\(.*:api" path/to/api/build.gradle.kts
```

Cycles and ownership:

```bash
rg "project\\(" .
rg "shared|common|misc|utils" settings.gradle.kts build.gradle.kts
```

## Build/Test Commands

Use the repository's build system and choose the smallest affected task first:

```bash
./gradlew :feature:x:api:compileKotlin
./gradlew :feature:x:impl:compileKotlin
./gradlew :app:compileDebugKotlin
```

If the project uses different targets/tasks, inspect existing Gradle tasks and use the closest compile/test task for the new modules.
