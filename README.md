# Agent Skills

This repository contains a curated set of agent skills for building Android/Kotlin applications with clean architecture, modular boundaries, Compose UI, Navigation 3, Metro DI, and maintainable Gradle build logic.

Each skill is a focused guide for an AI coding agent. The goal is to make the agent behave like a project-aware senior engineer: inspect existing patterns first, choose the right boundary, reuse shared components, and implement changes consistently.

## Skills

### `modular-architecture`

Clean modular architecture for creating new modules from scratch.

Use it when designing feature, domain, data, core/infrastructure, API, or implementation modules. It defines ownership rules, `api`/`impl` boundaries, dependency direction, Clean Architecture layering, Gradle exposure, and validation checks.

Best for:

- deciding whether a module should exist;
- designing `:feature:x:api` and `:feature:x:impl`;
- keeping implementation details out of public contracts;
- preventing feature-to-feature implementation dependencies.

### `gradle-convention-modules`

Gradle build-logic and convention plugin guidance for multi-module projects.

Use it when creating or reviewing convention plugins, `build-logic` included builds, precompiled script plugins, version catalogs, plugin aliases, and shared module configuration.

Best for:

- replacing copy-pasted `build.gradle.kts` files with conventions;
- creating module-type plugins like `project.android.feature.impl`;
- managing `libs.versions.toml`;
- deciding `api(...)` vs `implementation(...)`;
- validating Gradle dependency hygiene.

### `jetpack-compose`

Jetpack Compose UI engineering for reusable, performant, accessible UI.

Use it when creating or reviewing composables, screens, ui-kit/design-system components, modifiers, side effects, lazy lists, animations, previews, UI tests, and Compose performance.

Important rule: reuse first. The agent should search existing `ui-kit` or design-system components before generating new ones. Shared UI belongs in `ui-kit`, with previews or samples so future work can discover it.

Best for:

- designing reusable composable APIs;
- avoiding duplicate buttons/cards/dialogs/empty states;
- documenting shared components;
- fixing recomposition and lazy list issues;
- checking accessibility and testability.

### `android-mvi`

Opinionated MVI and unidirectional data flow for Compose screens.

Use it when creating, refactoring, reviewing, or debugging screens where UI logic must live in a ViewModel or state holder. Compose renders immutable state and sends intents; ViewModel owns business logic, validation, state production, and effects.

Best for:

- moving logic out of composables;
- designing primitive-focused UI state;
- defining intents and one-off effects;
- collecting `StateFlow` and `SharedFlow` safely;
- writing ViewModel tests.

### `navigation3`

Jetpack Navigation 3 guidance for Compose apps.

Use it when working with `NavKey`, `NavBackStack`, `rememberNavBackStack`, `NavDisplay`, entry providers, multiple back stacks, bottom navigation, dialogs, bottom sheets, adaptive scenes, transitions, deep links, and Navigation 2 migration.

Best for:

- adding new typed routes;
- designing feature-owned navigation APIs;
- preserving independent tab back stacks;
- modeling dialogs and sheets as navigation state;
- debugging back behavior or state restoration.

### `metro-di`

Metro dependency injection patterns for Kotlin and Kotlin Multiplatform projects.

Use it when setting up or debugging Metro graphs, scopes, bindings, aggregation, multibindings, assisted injection, and MetroX ViewModel integration.

Best for:

- creating root and feature dependency graphs;
- choosing `@DependencyGraph` vs `@GraphExtension`;
- binding interfaces to implementations;
- contributing implementations into scopes;
- fixing Metro missing binding or scope errors.

## How The Skills Fit Together

These skills are designed to compose:

- Start with `modular-architecture` to decide module ownership and boundaries.
- Use `gradle-convention-modules` to create the right module build setup.
- Use `jetpack-compose` for UI components and ui-kit reuse.
- Use `android-mvi` for screen state, intents, effects, and ViewModel logic.
- Use `navigation3` for typed navigation and back-stack behavior.
- Use `metro-di` for dependency graph wiring and implementation binding.

The skills intentionally avoid one giant rulebook. Each one has a short entry point and focused reference files so an agent can load only the guidance needed for the current task.

## Repository Structure

```text
skills/
  android-mvi/
  gradle-convention-modules/
  jetpack-compose/
  metro-di/
  modular-architecture/
  navigation3/
```

Each skill contains a required `SKILL.md` and optional `references/` files for deeper topic-specific guidance.
