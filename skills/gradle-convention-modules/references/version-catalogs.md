# Version Catalogs

## Table of Contents

1. Purpose
2. Standard file
3. Aliases
4. Plugins
5. Catalogs in build logic
6. Pitfalls

## Purpose

Use version catalogs to centralize dependency coordinates and versions.

Android's migration guide recommends the default `gradle/libs.versions.toml` name because Gradle picks it up automatically.

## Standard File

```text
gradle/libs.versions.toml
```

Example:

```toml
[versions]
agp = "9.0.1"
kotlin = "2.2.21"

[libraries]
android-gradlePlugin = { module = "com.android.tools.build:gradle", version.ref = "agp" }
kotlin-gradlePlugin = { module = "org.jetbrains.kotlin:kotlin-gradle-plugin", version.ref = "kotlin" }

[plugins]
android-library = { id = "com.android.library", version.ref = "agp" }
kotlin-android = { id = "org.jetbrains.kotlin.android", version.ref = "kotlin" }
```

Keep aliases readable and consistent. Do not encode module ownership in library aliases unless it clarifies usage.

## Aliases

In module builds:

```kotlin
plugins {
    alias(libs.plugins.android.library)
}

dependencies {
    implementation(libs.kotlinx.coroutines.core)
}
```

In convention-applied module builds, module files usually apply the convention plugin instead of raw external plugin aliases.

## Plugins

Declare external plugin versions once in the catalog or plugin management.

Do not repeat external plugin versions inside every module.

Convention plugin IDs are local project plugins and usually do not need version aliases.

## Catalogs In Build Logic

Included builds do not magically share every type-safe accessor from the root build in every context.

Practical options:

- Give `build-logic` its own catalog imported from the root TOML.
- Add plugin artifacts as build-logic dependencies using aliases in `build-logic` build scripts.
- In binary plugins, access catalogs through `VersionCatalogsExtension` when configuring project dependencies.
- Avoid relying on `libs` accessors inside precompiled script plugin `plugins {}` blocks.

Example helper:

```kotlin
val Project.libs
    get() = extensions.getByType<VersionCatalogsExtension>().named("libs")
```

Use this only in Kotlin plugin/helper code where the target project has the catalog.

## Pitfalls

- Do not hardcode dependency versions in convention plugins if the repo uses a catalog.
- Do not assume root `libs` type-safe accessors are available inside all build-logic source files.
- Do not put SDK numbers or arbitrary config in catalogs unless the project intentionally uses catalogs for versions-only configuration.
- Keep bundles focused; huge bundles hide dependency reasons.
