# Convention Plugin Authoring

## Table of Contents

1. Precompiled script plugins
2. Binary plugins
3. Applying plugins
4. Configuring extensions
5. What belongs in conventions
6. What stays in module files

## Precompiled Script Plugins

A precompiled script plugin is a `.gradle.kts` file under a plugin source set such as `build-logic/.../src/main/kotlin`.

File name becomes plugin ID:

```text
src/main/kotlin/project.android.library.gradle.kts
```

Applied as:

```kotlin
plugins {
    id("project.android.library")
}
```

Use precompiled script plugins for straightforward shared configuration.

## Binary Plugins

Use a binary plugin when logic needs:

- reusable helper functions;
- conditionals across plugins;
- typed extension objects;
- unit tests;
- more structure than a script allows.

Shape:

```kotlin
class AndroidLibraryConventionPlugin : Plugin<Project> {
    override fun apply(target: Project) = with(target) {
        pluginManager.apply("com.android.library")
        pluginManager.apply("org.jetbrains.kotlin.android")

        extensions.configure<LibraryExtension>("android") {
            compileSdk = 36
        }
    }
}
```

Register in `gradlePlugin` block if using binary plugin declarations.

## Applying Plugins

In precompiled script plugins, do not use plugin versions in the `plugins` block.

Bad:

```kotlin
plugins {
    id("com.android.library") version "..."
}
```

Good:

```kotlin
plugins {
    id("com.android.library")
    id("org.jetbrains.kotlin.android")
}
```

Ensure plugin artifacts are on the build-logic classpath or available via plugin management.

## Configuring Extensions

Configure only what is universal for the target module type:

```kotlin
android {
    compileSdk = 36

    defaultConfig {
        minSdk = 23
    }
}

kotlin {
    jvmToolchain(17)
}
```

Leave module-specific values in the module:

- namespace;
- application id;
- feature-specific dependencies;
- build config fields;
- product/flavor-specific behavior unless convention owns that variant.

## What Belongs In Conventions

- common plugin application;
- compiler/toolchain versions;
- test defaults;
- lint/static analysis defaults;
- Compose compiler setup;
- common packaging/resource excludes;
- common dependencies used by every module of that type;
- generated source/task wiring common to that module type.

## What Stays In Module Files

- namespace/application ID;
- module-specific dependencies;
- feature-specific resources;
- generated API toggles specific to one module;
- unusual build types/flavors;
- exceptions that would make convention APIs too broad.
