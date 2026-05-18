# Gradle Boundaries

## Table of Contents

1. Project dependencies
2. api vs implementation
3. Module plugin choice
4. Build logic
5. Dependency checks

## Project Dependencies

Use Gradle project dependencies to express ownership direction:

```kotlin
dependencies {
    implementation(project(":feature:payments:api"))
    implementation(project(":core:networking"))
}
```

Keep graphs acyclic. If two modules need each other, extract a small API/contract module or merge them.

## api vs implementation

Default to `implementation(...)`.

Use `api(...)` only when dependency types appear in public ABI:

- public function parameter/return types;
- public property types;
- public supertypes/interfaces;
- public annotations;
- generic type arguments in public signatures.

Example:

```kotlin
dependencies {
    api(project(":core:money"))          // Balance exposes Money
    implementation(libs.kotlinx.coroutines) // used in internals only
}
```

Do not confuse module path `:feature:x:api` with Gradle configuration `api(project(...))`.

An API module can still use mostly `implementation(...)` dependencies if they are internal.

## Module Plugin Choice

Use the lightest module type that supports required code:

- Kotlin/JVM or Java library for pure logic with no platform resources.
- Platform library only when resources, manifests, or platform-specific APIs are required.
- UI plugins only for modules containing UI.
- Serialization plugin only for serializable public models/routes.
- DI plugin only for modules containing DI annotations or generated graph participation.

Avoid applying heavyweight plugins to contract-only modules.

## Build Logic

When many modules share setup, prefer convention plugins or shared Gradle build logic instead of copy-pasting configuration.

Keep dependency versions centralized in a version catalog or platform.

## Dependency Checks

Search for bad dependencies:

```bash
rg "project\\(.*:impl" feature domain core
rg "api\\(" path/to/impl/build.gradle.kts
rg "implementation\\(project\\(.*:api" path/to/api/build.gradle.kts
```

Use the repository's existing Gradle style and exact module path syntax.
