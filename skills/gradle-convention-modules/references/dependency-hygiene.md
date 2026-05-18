# Dependency Hygiene

## Table of Contents

1. api vs implementation
2. Platform and BOMs
3. Module dependencies
4. Avoid dependency hiding
5. Searches

## api vs implementation

Default to `implementation`.

Use `api` only when dependency types appear in public ABI:

- public supertypes;
- public function parameter/return types;
- public property types;
- public annotations;
- generic arguments in public signatures.

This rule applies to external dependencies and project dependencies.

## Platform And BOMs

Use platforms/BOMs where the ecosystem recommends them.

Example shape:

```kotlin
dependencies {
    implementation(platform(libs.androidx.compose.bom))
    implementation(libs.androidx.compose.ui)
}
```

Keep BOM/platform declarations in conventions only if every module of that convention uses the aligned ecosystem.

## Module Dependencies

Good:

```kotlin
implementation(project(":feature:payments:api"))
implementation(project(":core:networking"))
```

Avoid feature implementation dependencies from other features:

```kotlin
implementation(project(":feature:payments:impl")) // usually wrong outside app/composition
```

Use `$modular-architecture` for ownership decisions.

## Avoid Dependency Hiding

Do not hide all feature dependencies inside conventions. Module files should still reveal module-specific dependencies.

Conventions should add dependencies that are universal for that module type, such as test libraries or Compose foundation dependencies used by every Compose module.

## Searches

Find possible leaks:

```bash
rg "api\\(" .
rg "project\\(.*:impl" .
rg "version = |version\\(\"" **/*.gradle.kts
rg "com.android.library|org.jetbrains.kotlin.android" **/build.gradle.kts
```

Review each hit in context; not every hit is wrong.
