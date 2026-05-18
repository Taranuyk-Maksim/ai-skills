# Common Metro Mistakes

## @Inject on Constructor When Class Annotation Is Enough

Prefer class-level `@Inject` for one primary constructor:

```kotlin
@Inject
class UserRepository(private val api: Api)
```

Use constructor-level `@Inject` only when a class has multiple constructors and one must be selected.

## Dagger-Style @Binds Function

Metro `@Binds` declarations are abstract extension properties:

```kotlin
@Binds
val RealRepository.bindRepository: Repository
```

Avoid Dagger-style declarations:

```kotlin
@Binds
abstract fun bindRepository(impl: RealRepository): Repository
```

## Provider<T> in New Metro Code

Metro `1.x` prefers Kotlin function providers:

```kotlin
@Inject
class CacheUser(private val cacheProvider: () -> Cache)
```

`Provider<T>` remains supported for legacy code and interop, but projects may warn or fail on it depending on `desugaredProviderSeverity`.

## Scope Mismatch

A binding scoped with `@SingleIn(UserScope::class)` cannot be read from a graph scoped with `AppScope`.

```kotlin
@SingleIn(AppScope::class)
@Inject
class TokenStore
```

The graph must support the same scope:

```kotlin
@DependencyGraph(scope = AppScope::class)
interface AppGraph
```

## Unscoped Graph Reads Scoped Binding

An unscoped graph cannot access a scoped binding. Add a graph scope or remove the binding scope.

## Missing @Provides or @Includes on Factory Parameters

Every `@DependencyGraph.Factory` and `@GraphExtension.Factory` input parameter must be annotated:

```kotlin
fun create(@Provides userId: UserIdParam): FeatureGraph
fun create(@Includes parentGraph: ParentGraph): FeatureGraph
```

## Primitive Type Collisions

Two unqualified `String` inputs are duplicate bindings:

```kotlin
fun create(@Provides userId: String, @Provides userName: String): FeatureGraph
```

Use value classes or qualifiers:

```kotlin
@JvmInline value class UserIdParam(val value: String)
@JvmInline value class UserNameParam(val value: String)
```

## Duplicate Bindings

Duplicate bindings often come from:

- `@Provides` and constructor injection for the same type.
- `@ContributesBinding` plus explicit `@Binds` for the same implementation/type.
- Multiple unqualified providers returning the same type.

Fix by removing the duplicate, adding a qualifier, or using `replaces`/`excludes` in test graphs.

## Empty Multibinding

Metro errors on empty multibindings by default. Use `@Multibinds(allowEmpty = true)` when an empty collection is valid.

## ViewModel Map Type Is Wrong

If a ViewModel extends an intermediate base class, specify the binding value type:

```kotlin
@Inject
@ViewModelKey
@ContributesIntoMap(FeatureScope::class, binding<ViewModel>())
class FeatureViewModel(...) : BaseViewModel()
```

For direct `ViewModel` subclasses, `binding<ViewModel>()` is usually unnecessary.

## Missing ViewModelGraph

Graphs that own MetroX ViewModels must extend `ViewModelGraph`:

```kotlin
@GraphExtension(scope = FeatureScope::class)
interface FeatureGraph : ViewModelGraph
```

Without it, ViewModel maps and `metroViewModelFactory` are unavailable.

## Missing MetroViewModelFactory Binding

Provide a scoped `MetroViewModelFactory` subclass:

```kotlin
@Inject
@ContributesBinding(FeatureScope::class)
@SingleIn(FeatureScope::class)
class FeatureViewModelFactory(...) : MetroViewModelFactory()
```

Without `@SingleIn`, a new factory may be created repeatedly instead of being graph-scoped.

## Missing LocalMetroViewModelFactory in Compose

Provide `LocalMetroViewModelFactory` before calling `metroViewModel()`:

```kotlin
CompositionLocalProvider(
    LocalMetroViewModelFactory provides graph.metroViewModelFactory,
) {
    FeatureScreen()
}
```

## Assisted Parameter Name Mismatch

Metro matches assisted parameters by name. Keep constructor and factory parameter names identical:

```kotlin
@AssistedInject
class DetailsPresenter(@Assisted private val itemId: String) {
    @AssistedFactory
    fun interface Factory {
        fun create(itemId: String): DetailsPresenter
    }
}
```

## GraphExtension Created Independently

Do not create graph extensions with `createGraph()` or `createGraphFactory()`. Expose their factory from the parent graph or contribute the factory with `@ContributesTo`.

## Includes Parameter Expected to Be Injectable

`@Includes` makes an object's accessors or binding-container declarations available. The included object itself is not injectable unless separately provided.

## Circular Dependencies

Metro reports dependency cycles at compile time. Break cycles with a provider function or `Lazy`:

```kotlin
@Inject
class A(private val b: () -> B)

@Inject
class B(private val a: A)
```
