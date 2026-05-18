# Validation

## Table of Contents

1. Structure checks
2. Plugin checks
3. Catalog checks
4. Module checks
5. Commands
6. Common failures

## Structure Checks

- `build-logic` is included from root `settings.gradle.kts` through `pluginManagement` when local plugins are applied in `plugins {}`.
- Convention plugin IDs match source filenames or binary plugin registrations.
- Build logic has required repositories and plugin artifact dependencies.
- Module build files apply convention plugins, not copied raw config.

## Plugin Checks

- Precompiled script plugins do not declare plugin versions in their `plugins` blocks.
- External plugin artifacts are available to build logic.
- Heavy plugins are only applied by conventions that need them.
- Module-specific values remain in module build files.

## Catalog Checks

- External dependencies and plugin versions live in `gradle/libs.versions.toml` or existing central version source.
- No repeated hardcoded versions appear in module build files.
- `build-logic` can resolve any aliases it uses.
- Catalog aliases are readable and consistent.

## Module Checks

- Module build files are short and role-focused.
- `api(...)` dependencies are justified by public ABI.
- `implementation(...)` is the default.
- App/composition modules are the only modules depending on feature impl modules unless explicitly justified.

## Commands

List tasks for build logic:

```bash
./gradlew :build-logic:convention:tasks
```

Compile build logic:

```bash
./gradlew :build-logic:convention:compileKotlin
```

Validate target module:

```bash
./gradlew :feature:x:compileDebugKotlin
./gradlew :feature:x:testDebugUnitTest
```

Check configuration cache if the project supports it:

```bash
./gradlew help --configuration-cache
```

Use actual task paths from the repository.

## Common Failures

Plugin not found:

- `includeBuild("build-logic")` missing or in wrong settings block.
- Plugin ID does not match precompiled script filename.
- Binary plugin registration missing.

External plugin class not found:

- Build logic missing plugin artifact dependency.
- Plugin version not available through plugin management/catalog setup.

`libs` unavailable in build logic:

- Included build has no catalog import.
- Code expects root type-safe accessors in a context where Gradle does not generate them.

Configuration cache problems:

- Convention plugin reads mutable project state at execution time.
- Custom task uses non-cacheable inputs/outputs.
- Build logic uses `afterEvaluate` unnecessarily.
