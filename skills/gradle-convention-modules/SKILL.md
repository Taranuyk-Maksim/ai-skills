---
name: gradle-convention-modules
description: "Gradle convention modules and build-logic for multi-module projects. Use when creating or reviewing Gradle convention plugins, build-logic included builds, precompiled script plugins, version catalogs, plugin aliases, Android/Kotlin module build files, api vs implementation dependency exposure, module templates, shared compiler/toolchain settings, or Gradle dependency hygiene."
---

# Gradle Convention Modules

Use this skill to create maintainable Gradle build logic for multi-module projects.

Default posture: keep module `build.gradle.kts` files boring. Put repeated build configuration in convention plugins, keep dependency versions in version catalogs, and validate that conventions do not leak dependencies or apply heavyweight plugins unnecessarily.

## Load Only What The Task Needs

- Creating or restructuring `build-logic`: read `references/build-logic-setup.md`.
- Writing precompiled script plugins or binary convention plugins: read `references/convention-plugin-authoring.md`.
- Working with `libs.versions.toml`, plugin aliases, or catalog access from build logic: read `references/version-catalogs.md`.
- Creating Android/Kotlin module conventions: read `references/android-kotlin-conventions.md`.
- Deciding Gradle `api` vs `implementation` or module dependency hygiene: read `references/dependency-hygiene.md`.
- Validating build logic, configuration cache, plugin application, or new module setup: read `references/validation.md`.

Related skills:

- Use `$modular-architecture` to decide module boundaries and api/impl module shapes.
- Use `$jetpack-compose` for Compose UI module requirements.
- Use `$metro-di` when convention plugins need to apply/configure Metro.
- Use `$navigation3` when conventions include serialization/navigation dependencies for route API modules.

## Core Rules

- Prefer a dedicated `build-logic` included build for shared build logic in non-trivial multi-module projects.
- Use `buildSrc` only for small/simple builds or when the repository already intentionally uses it.
- Prefer precompiled script plugins for straightforward conventions.
- Use binary plugins (`Plugin<Project>`) when logic needs conditionals, reusable Kotlin code, testing, or typed extensions.
- Do not copy-paste module build files.
- Do not put versions directly in module build files when a version catalog exists.
- Do not apply Android/Compose/serialization/DI plugins to modules that do not need them.
- Prefer `implementation(...)`; use `api(...)` only when public ABI exposes that dependency.
- Keep convention plugin IDs stable, descriptive, and project-scoped.
- Match the repository's existing build style before adding new conventions.

## Standard Workflow

1. Inspect existing build structure:
   - `settings.gradle.kts`
   - root `build.gradle.kts`
   - `gradle/libs.versions.toml`
   - `build-logic/`, `buildSrc/`, `convention-plugins/`, or similar
   - representative module `build.gradle.kts` files
2. Identify the module type being standardized: app, library, feature API, feature implementation, pure Kotlin, Compose UI, test fixtures, DI-enabled module.
3. Decide whether an existing convention plugin should be reused or extended.
4. If no convention exists, create the smallest convention plugin that expresses one module role.
5. Move repeated plugin/config/dependencies into convention plugins; keep module files focused on identity and module-specific dependencies.
6. Use version catalog aliases for external dependencies and plugins where appropriate.
7. Validate with Gradle tasks and dependency searches.

## Typical Output

For a requested convention, state:

- convention plugin ID;
- owning build logic location;
- target module type;
- plugins applied by convention;
- default configuration set by convention;
- dependencies added by convention;
- dependencies intentionally left to module build files;
- required version catalog entries;
- validation commands.

## Example Module Build File

After conventions, a feature implementation module should be small:

```kotlin
plugins {
    id("project.android.feature.impl")
}

android {
    namespace = "com.example.feature.checkout.impl"
}

dependencies {
    implementation(project(":feature:checkout:api"))
    implementation(project(":core:networking"))
}
```

The convention owns common Android/Kotlin/Compose/test configuration. The module file owns namespace and module-specific dependencies.

## Official Sources

- Gradle sharing build logic: https://docs.gradle.org/current/userguide/sharing_build_logic_between_subprojects.html
- Gradle best practices for structuring builds: https://docs.gradle.org/current/userguide/best_practices_structuring_builds.html
- Gradle precompiled script plugins: https://docs.gradle.org/current/userguide/implementing_gradle_plugins_precompiled.html
- Gradle version catalogs: https://docs.gradle.org/current/userguide/version_catalogs.html
- Gradle Java Library plugin api/implementation separation: https://docs.gradle.org/current/userguide/java_library_plugin.html
- Android build configuration: https://developer.android.com/build
- Android version catalog migration guide: https://developer.android.com/build/migrate-to-catalogs
