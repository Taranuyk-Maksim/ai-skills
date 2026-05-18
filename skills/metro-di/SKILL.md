---
name: metro-di
description: Metro dependency injection for Kotlin and Kotlin Multiplatform projects. Use when working with dev.zacsweers.metro setup, dependency graphs, graph extensions, scopes, @Inject, @Provides, @Binds, @ContributesTo, @ContributesBinding, @ContributesIntoMap/@ContributesIntoSet, assisted injection, MetroX ViewModel/Compose integration, createGraph/createGraphFactory/createDynamicGraph, or Metro compilation/runtime DI errors.
---

# Metro DI

Use this skill to add, review, or troubleshoot Metro dependency injection in Kotlin, Android, or Kotlin Multiplatform codebases.

Metro is a compile-time dependency injection framework implemented as a Kotlin compiler plugin. It has no KAPT/KSP source generation step, supports JVM/Android, JS, Wasm, and Native targets, and combines Dagger-style graphs, kotlin-inject-style Kotlin APIs, and Anvil-style aggregation.

Current public docs describe Metro `1.1.x`; check the repository's configured Metro version before using APIs introduced after its version.

## References

Read these when the task needs detail:

- `references/graphs-and-extensions.md` for graph creation, graph extensions, inputs, binding containers, and dynamic graphs.
- `references/viewmodel-and-compose.md` for MetroX ViewModel and Compose integration.
- `references/common-mistakes.md` for errors, warnings, and quick fixes.

Primary docs:

- https://zacsweers.github.io/metro/latest/
- https://zacsweers.github.io/metro/latest/dependency-graphs/
- https://zacsweers.github.io/metro/latest/metrox-viewmodel/

## Core Rules

- Prefer constructor injection for owned classes.
- Put `@Inject` on the class when it has exactly one primary constructor.
- Use constructor-level `@Inject` only when selecting one constructor among multiple constructors.
- Use `@Provides` for third-party types, platform types, runtime construction, or named/qualified values.
- Use `@Binds` as an abstract extension property, not a Dagger-style function.
- Prefer `@ContributesBinding`, `@ContributesIntoSet`, and `@ContributesIntoMap` for multi-module aggregation.
- Keep scopes aligned: scoped bindings must match a scoped graph that supports the same scope.
- Prefer Kotlin function providers `() -> T` over Metro's legacy `Provider<T>` in new code.
- Use `Lazy<T>` when a dependency should be computed once on first access by the injected object.

## Basic Setup

Apply the Gradle plugin:

```kotlin
plugins {
    id("dev.zacsweers.metro") version "x.y.z"
}
```

The plugin wires the runtime artifact by default. Add MetroX artifacts only when needed:

```kotlin
dependencies {
    implementation("dev.zacsweers.metro:metrox-viewmodel:x.y.z")
    implementation("dev.zacsweers.metro:metrox-viewmodel-compose:x.y.z")
}
```

## Dependency Graphs

Use `@DependencyGraph` for a root or standalone graph:

```kotlin
@DependencyGraph(scope = AppScope::class)
interface AppGraph {
    val userRepository: UserRepository

    @Provides
    fun provideApi(): Api = RealApi()
}

val graph = createGraph<AppGraph>()
```

For runtime inputs, add a graph factory. Factory parameters must be annotated with `@Provides` or `@Includes`.

```kotlin
@DependencyGraph(scope = AppScope::class)
interface AppGraph {
    val userRepository: UserRepository

    @DependencyGraph.Factory
    fun interface Factory {
        fun create(@Provides baseUrl: BaseUrl): AppGraph
    }
}

val graph = createGraphFactory<AppGraph.Factory>().create(BaseUrl("https://example.com"))
```

Use `@Includes` when a parameter is a source of bindings, such as another graph or binding container. The included object itself is not injectable unless separately provided.

## Binding Implementations

Use `@Inject` for owned implementations:

```kotlin
@Inject
class RealUserRepository(
    private val api: Api,
) : UserRepository
```

Use `@Binds` to expose an implementation as an interface:

```kotlin
@DependencyGraph(scope = AppScope::class)
interface AppGraph {
    val userRepository: UserRepository

    @Binds
    val RealUserRepository.bindUserRepository: UserRepository
}
```

For multi-module projects, prefer contribution annotations:

```kotlin
@ContributesBinding(AppScope::class)
class RealUserRepository(
    private val api: Api,
) : UserRepository
```

`@Contributes*` types are implicitly injected by default in Metro `1.x`, but keeping explicit `@Inject` is acceptable when the project uses that convention or disables `contributesAsInject`.

If a class has multiple supertypes, specify the bound type:

```kotlin
@ContributesBinding(
    scope = AppScope::class,
    binding = binding<UserRepository>(),
)
class RealUserRepository(...) : UserRepository, Closeable
```

## Scopes

Define a scope annotation and attach it to the graph:

```kotlin
annotation class AppScope

@DependencyGraph(scope = AppScope::class)
interface AppGraph
```

Scope a binding with `@SingleIn`:

```kotlin
@SingleIn(AppScope::class)
@Inject
class TokenStore(...)
```

Rules:

- Unscoped graphs cannot access scoped bindings.
- A scoped graph cannot access bindings scoped to a different scope.
- A graph's `scope` is also an implicit `@SingleIn` for aggregation.
- Use `additionalScopes` only when a graph intentionally aggregates more than one scope.

## Graph Extensions

Use `@GraphExtension` for child graphs that inherit parent bindings. Graph extensions are created from their parent graph, not independently.

```kotlin
annotation class FeatureScope

@GraphExtension(scope = FeatureScope::class)
interface FeatureGraph {
    val presenter: FeaturePresenter

    @GraphExtension.Factory
    fun interface Factory {
        fun createFeatureGraph(): FeatureGraph
    }
}

@DependencyGraph(scope = AppScope::class)
interface AppGraph : FeatureGraph.Factory
```

For runtime arguments, pass strongly typed values through the factory:

```kotlin
@JvmInline
value class UserIdParam(val value: String)

@GraphExtension(scope = FeatureScope::class)
interface FeatureGraph {
    @GraphExtension.Factory
    fun interface Factory {
        fun createFeatureGraph(@Provides userId: UserIdParam): FeatureGraph
    }
}
```

Prefer small value classes or qualifiers for repeated primitive types to avoid binding collisions.

## Binding Containers

Use `@BindingContainer` for reusable groups of `@Provides`/`@Binds` declarations:

```kotlin
@BindingContainer
object NetworkBindings {
    @Provides
    fun provideApi(): Api = RealApi()
}

@DependencyGraph(
    scope = AppScope::class,
    bindingContainers = [NetworkBindings::class],
)
interface AppGraph
```

Use `@ContributesTo(scope)` to merge providers into a scoped graph:

```kotlin
@ContributesTo(AppScope::class)
@BindingContainer
object AnalyticsBindings {
    @Provides
    fun provideAnalytics(): Analytics = RealAnalytics()
}
```

## Multibindings

Use `@ContributesIntoSet` and `@ContributesIntoMap` for contributed collections:

```kotlin
@ContributesIntoSet(AppScope::class)
class LoggingPlugin : Plugin

@ContributesIntoMap(AppScope::class)
@StringKey("analytics")
class AnalyticsPlugin : Plugin
```

Inject immutable collection types:

```kotlin
@Inject
class PluginManager(
    private val plugins: Set<Plugin>,
    private val keyedPlugins: Map<String, () -> Plugin>,
)
```

Empty multibindings are errors by default. Declare `@Multibinds(allowEmpty = true)` when an empty map or set is valid.

## Assisted Injection

Use assisted injection when some constructor parameters are runtime values:

```kotlin
@AssistedInject
class DetailsPresenter(
    @Assisted private val itemId: String,
    private val repository: Repository,
) {
    @AssistedFactory
    fun interface Factory {
        fun create(itemId: String): DetailsPresenter
    }
}
```

Metro matches assisted parameters by name. Keep factory parameter names aligned with constructor parameter names.

## MetroX ViewModel

Use MetroX only when the project uses AndroidX ViewModels directly. For other UI architectures, follow that architecture's integration pattern.

Create a graph that extends `ViewModelGraph` and provide a scoped `MetroViewModelFactory` subclass:

```kotlin
@DependencyGraph(scope = FeatureScope::class)
interface FeatureGraph : ViewModelGraph

@Inject
@ContributesBinding(FeatureScope::class)
@SingleIn(FeatureScope::class)
class FeatureViewModelFactory(
    override val viewModelProviders: Map<KClass<out ViewModel>, () -> ViewModel>,
    override val assistedFactoryProviders: Map<KClass<out ViewModel>, () -> ViewModelAssistedFactory>,
    override val manualAssistedFactoryProviders: Map<KClass<out ManualViewModelAssistedFactory>, () -> ManualViewModelAssistedFactory>,
) : MetroViewModelFactory()
```

Contribute standard ViewModels:

```kotlin
@Inject
@ViewModelKey
@ContributesIntoMap(FeatureScope::class)
class FeatureViewModel(
    private val repository: Repository,
) : ViewModel()
```

If the ViewModel extends an intermediate base class, specify the map value type:

```kotlin
@Inject
@ViewModelKey
@ContributesIntoMap(FeatureScope::class, binding<ViewModel>())
class FeatureViewModel(...) : BaseViewModel()
```

For Compose, provide `LocalMetroViewModelFactory` before calling `metroViewModel()`:

```kotlin
@Composable
fun FeatureGraphProvider(
    graph: FeatureGraph,
    content: @Composable () -> Unit,
) {
    CompositionLocalProvider(
        LocalMetroViewModelFactory provides graph.metroViewModelFactory,
        content = content,
    )
}
```

## Review Checklist

When changing Metro DI:

1. Identify the graph scope and ensure every scoped binding matches it.
2. Prefer `@GraphExtension` when the feature needs parent graph bindings.
3. Prefer `@DependencyGraph` when the graph is standalone or receives dependencies explicitly.
4. Use `@Provides` or `@Includes` on every graph factory parameter.
5. Use value classes or qualifiers for duplicate primitive/runtime types.
6. Use `@Binds val Impl.bind: Interface`, not Dagger-style abstract binding functions.
7. Use `() -> T` in new code instead of `Provider<T>`.
8. For ViewModels, extend `ViewModelGraph`, provide a scoped `MetroViewModelFactory`, contribute ViewModels into the correct scope, and provide `LocalMetroViewModelFactory` in Compose.
9. Run the relevant Gradle compilation/test task after DI changes because Metro validation happens at compile time.
