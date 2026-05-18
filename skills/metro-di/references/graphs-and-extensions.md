# Graphs and Extensions

## Table of Contents

1. Graph selection
2. Inputs and factories
3. Graph extensions
4. Contributed graph extensions
5. Binding containers
6. Graph-private bindings
7. Dynamic graphs

## Graph Selection

Use `@DependencyGraph` for root graphs and standalone graphs:

```kotlin
@DependencyGraph(scope = AppScope::class)
interface AppGraph {
    val api: Api

    @Provides
    fun provideApi(): Api = RealApi()
}

val graph = createGraph<AppGraph>()
```

Use `@GraphExtension` for child graphs that need parent bindings:

```kotlin
@GraphExtension(scope = LoggedInScope::class)
interface LoggedInGraph {
    val userRepository: UserRepository
}
```

Graph extensions can only be created through their parent graph.

## Inputs and Factories

Use `@Provides` for runtime values:

```kotlin
@DependencyGraph(scope = AppScope::class)
interface AppGraph {
    @DependencyGraph.Factory
    fun interface Factory {
        fun create(@Provides baseUrl: BaseUrl): AppGraph
    }
}
```

Use `@Includes` for an object whose public accessors or binding-container declarations should be visible as bindings:

```kotlin
@DependencyGraph
interface FeatureGraph {
    @DependencyGraph.Factory
    fun interface Factory {
        fun create(@Includes parentGraph: ParentGraph): FeatureGraph
    }
}
```

`@Includes` parameters themselves are not injectable unless also exposed as a binding.

## Graph Extensions

Declare a factory inside the child graph and expose it from the parent:

```kotlin
@GraphExtension(scope = FeatureScope::class)
interface FeatureGraph {
    @GraphExtension.Factory
    fun interface Factory {
        fun createFeatureGraph(): FeatureGraph
    }
}

@DependencyGraph(scope = AppScope::class)
interface AppGraph : FeatureGraph.Factory
```

Factory parameters become child graph inputs:

```kotlin
@GraphExtension.Factory
fun interface Factory {
    fun createFeatureGraph(@Provides userId: UserIdParam): FeatureGraph
}
```

Use value classes or qualifiers for repeated primitive types:

```kotlin
@JvmInline value class UserIdParam(val value: String)
@JvmInline value class SessionIdParam(val value: String)
```

## Contributed Graph Extensions

Use contributed graph extensions when a feature module should not require the app/root graph module to explicitly know its factory.

```kotlin
@GraphExtension(scope = LoggedInScope::class)
interface LoggedInGraph {
    @ContributesTo(AppScope::class)
    @GraphExtension.Factory
    fun interface Factory {
        fun createLoggedInGraph(): LoggedInGraph
    }
}

@DependencyGraph(scope = AppScope::class)
interface AppGraph
```

Create the extension through the generated contribution:

```kotlin
val loggedInGraph = appGraph
    .asContribution<LoggedInGraph.Factory>()
    .createLoggedInGraph()
```

Do not use abstract factory classes as graph contributions.

## Binding Containers

Use binding containers for reusable binding groups:

```kotlin
@BindingContainer
object NetworkBindings {
    @Provides
    fun provideApi(): Api = RealApi()
}

@DependencyGraph(bindingContainers = [NetworkBindings::class])
interface AppGraph
```

Use `@Includes` when the container has constructor parameters:

```kotlin
@BindingContainer
class NetworkBindings(private val baseUrl: String) {
    @Provides
    fun provideApi(): Api = RealApi(baseUrl)
}

@DependencyGraph
interface AppGraph {
    @DependencyGraph.Factory
    fun interface Factory {
        fun create(@Includes networkBindings: NetworkBindings): AppGraph
    }
}
```

Binding containers can include other binding containers:

```kotlin
@BindingContainer(includes = [CacheBindings::class])
object NetworkBindings
```

They can also be contributed:

```kotlin
@ContributesTo(AppScope::class)
@BindingContainer
object NetworkBindings
```

## Graph-Private Bindings

Use `@GraphPrivate` to prevent parent graph internals from leaking to child graph extensions:

```kotlin
@DependencyGraph(scope = AppScope::class)
interface AppGraph {
    @GraphPrivate
    @Provides
    @SingleIn(AppScope::class)
    fun provideCoroutineScope(): CoroutineScope = CoroutineScope(SupervisorJob())
}
```

Graph-private bindings cannot be exposed directly as accessors and are not visible to graph extensions.

## Dynamic Graphs

Use dynamic graphs in tests to replace bindings without declaring separate replacement graphs:

```kotlin
@DependencyGraph
interface AppGraph {
    val repo: UserRepository

    @Provides
    fun provideRepo(): UserRepository = RealUserRepository()
}

@BindingContainer
object FakeBindings {
    @Provides
    fun provideRepo(): UserRepository = FakeUserRepository()
}

val testGraph = createDynamicGraph<AppGraph>(FakeBindings)
```

All dynamic graph containers must be binding containers, must be non-local named classes or objects, and at least one container is required.
