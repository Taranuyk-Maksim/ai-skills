# Build Logic Setup

## Table of Contents

1. Choose build-logic or buildSrc
2. Included build structure
3. Settings wiring
4. Build-logic dependencies
5. Naming

## Choose build-logic or buildSrc

Prefer `build-logic` as a dedicated included build for serious multi-module projects.

Use `build-logic` when:

- conventions are shared by many modules;
- build logic should be isolated from the main build;
- convention plugins need tests or reusable Kotlin helpers;
- configuration changes in build logic should be easier to reason about;
- the repo may later share/publish build logic.

Use `buildSrc` only when:

- the project is small;
- build logic is simple;
- the repo already intentionally uses `buildSrc`;
- migration cost is not justified.

Gradle docs note that `buildSrc` is convenient but changes to it can invalidate configuration broadly. A dedicated included build is the preferred scalable shape.

## Included Build Structure

Typical shape:

```text
build-logic/
  settings.gradle.kts
  convention/
    build.gradle.kts
    src/main/kotlin/
      project.android.library.gradle.kts
      project.android.feature.impl.gradle.kts
      project.kotlin.library.gradle.kts
```

Use one included build and one or more build-logic projects if the repo needs separation.

## Settings Wiring

In root `settings.gradle.kts`, include build logic through `pluginManagement` so plugin IDs are available early:

```kotlin
pluginManagement {
    includeBuild("build-logic")
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}

dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
    }
}
```

Match existing repository settings if they differ.

## Build-Logic Dependencies

For precompiled Kotlin DSL plugins:

```kotlin
plugins {
    `kotlin-dsl`
}

repositories {
    google()
    mavenCentral()
    gradlePluginPortal()
}
```

If convention plugins apply external plugins and configure their typed extensions, add those plugin artifacts to build-logic dependencies.

Example:

```kotlin
dependencies {
    implementation(libs.android.gradlePlugin)
    implementation(libs.kotlin.gradlePlugin)
}
```

Use the exact artifacts expected by the repository's plugin versions.

## Naming

Use stable project-scoped IDs:

```text
project.android.application
project.android.library
project.android.feature.api
project.android.feature.impl
project.kotlin.library
project.compose.library
project.metro
```

Avoid vague IDs:

```text
common
base
shared
stuff
```
