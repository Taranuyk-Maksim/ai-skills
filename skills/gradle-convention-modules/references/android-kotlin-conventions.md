# Android and Kotlin Conventions

## Table of Contents

1. Common module types
2. Android library convention
3. Compose convention
4. Kotlin library convention
5. Feature api/impl conventions
6. Tool-specific conventions

## Common Module Types

Typical conventions:

```text
project.android.application
project.android.library
project.android.compose
project.android.feature.api
project.android.feature.impl
project.kotlin.library
project.kotlin.test
```

Create conventions by module role, not by one-off feature names.

## Android Library Convention

Common responsibilities:

- apply Android library plugin;
- apply Kotlin Android plugin;
- set compile/min SDK from shared config;
- set JVM/toolchain options;
- configure test options;
- configure lint defaults;
- configure packaging defaults.

Leave `namespace` to each module unless the repo has a safe convention for deriving it.

## Compose Convention

Apply Compose only to modules that contain Compose UI.

Common responsibilities:

- apply Compose plugin if required by the project's Kotlin/Compose setup;
- enable Compose build features when needed by AGP version;
- configure Compose compiler metrics/reports only when project expects them;
- add common Compose UI dependencies if every Compose module needs them;
- configure preview/testing dependencies if standard.

Use `$jetpack-compose` for UI-level rules.

## Kotlin Library Convention

Use for pure Kotlin/domain modules:

- apply Kotlin JVM or relevant Kotlin plugin;
- configure toolchain;
- add test framework defaults;
- avoid Android plugin if not needed.

Prefer pure Kotlin modules for domain/business logic when platform APIs are unnecessary.

## Feature api/impl Conventions

API convention:

- lightest plugin set;
- serialization/navigation dependencies only if route/API contracts need them;
- no Compose/UI implementation dependencies;
- no DI implementation plugins unless API truly declares DI annotations needed by consumers.

Impl convention:

- depends on own API in module file, not hidden in convention unless every impl follows same path pattern safely;
- applies UI/DI/serialization plugins only if needed;
- includes common test dependencies for implementation modules.

Use `$modular-architecture` for deciding whether `api`/`impl` is needed.

## Tool-Specific Conventions

Only add tool-specific convention plugins when repeated across many modules:

- `project.metro` for Metro-enabled modules.
- `project.navigation3.api` for route API modules.
- `project.compose.library` for Compose UI modules.

Avoid one mega-convention that applies every tool to every module.
