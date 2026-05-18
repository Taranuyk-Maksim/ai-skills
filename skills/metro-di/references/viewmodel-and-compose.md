# MetroX ViewModel and Compose

## Table of Contents

1. Dependencies
2. ViewModelGraph
3. MetroViewModelFactory
4. Standard ViewModels
5. Assisted ViewModels
6. Compose integration

## Dependencies

Add MetroX artifacts only when using AndroidX ViewModels:

```kotlin
dependencies {
    implementation("dev.zacsweers.metro:metrox-viewmodel:x.y.z")
    implementation("dev.zacsweers.metro:metrox-viewmodel-compose:x.y.z")
}
```

`metrox-viewmodel-compose` depends on `metrox-viewmodel` transitively.

## ViewModelGraph

Extend `ViewModelGraph` from any graph that owns ViewModel bindings:

```kotlin
@DependencyGraph(scope = FeatureScope::class)
interface FeatureGraph : ViewModelGraph
```

`ViewModelGraph` provides:

- `viewModelProviders: Map<KClass<out ViewModel>, () -> ViewModel>`
- `assistedFactoryProviders: Map<KClass<out ViewModel>, () -> ViewModelAssistedFactory>`
- `manualAssistedFactoryProviders: Map<KClass<out ManualViewModelAssistedFactory>, () -> ManualViewModelAssistedFactory>`
- `metroViewModelFactory: MetroViewModelFactory`

## MetroViewModelFactory

Provide a scoped subclass in the same scope as the ViewModel graph:

```kotlin
@Inject
@ContributesBinding(FeatureScope::class)
@SingleIn(FeatureScope::class)
class FeatureViewModelFactory(
    override val viewModelProviders: Map<KClass<out ViewModel>, () -> ViewModel>,
    override val assistedFactoryProviders: Map<KClass<out ViewModel>, () -> ViewModelAssistedFactory>,
    override val manualAssistedFactoryProviders: Map<KClass<out ManualViewModelAssistedFactory>, () -> ManualViewModelAssistedFactory>,
) : MetroViewModelFactory()
```

Prefer `() -> T` provider maps in Metro `1.x`. `Provider<T>` remains supported as a legacy form, but may trigger diagnostics depending on project configuration.

## Standard ViewModels

Contribute standard ViewModels with `@ViewModelKey` and `@ContributesIntoMap`:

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

Do not add an explicit class value to `@ViewModelKey` when the key can be inferred from the annotated ViewModel class.

## Assisted ViewModels

Use `ViewModelAssistedFactory` when runtime data comes from `CreationExtras`:

```kotlin
@AssistedInject
class DetailsViewModel(
    @Assisted private val id: String,
    private val repository: Repository,
) : ViewModel() {
    @AssistedFactory
    @ViewModelAssistedFactoryKey(DetailsViewModel::class)
    @ContributesIntoMap(FeatureScope::class)
    fun interface Factory : ViewModelAssistedFactory {
        override fun create(extras: CreationExtras): DetailsViewModel {
            return create(extras.get<String>(KEY_ID))
        }

        fun create(id: String): DetailsViewModel
    }
}
```

Use `ManualViewModelAssistedFactory` for custom creation:

```kotlin
@AssistedInject
class DetailsViewModel(
    @Assisted private val id: String,
    private val repository: Repository,
) : ViewModel() {
    @AssistedFactory
    @ManualViewModelAssistedFactoryKey
    @ContributesIntoMap(FeatureScope::class)
    interface Factory : ManualViewModelAssistedFactory {
        fun create(id: String): DetailsViewModel
    }
}
```

Metro matches assisted parameters by name, so keep factory names aligned with constructor names.

## Compose Integration

Provide `LocalMetroViewModelFactory` above calls to `metroViewModel()` or `assistedMetroViewModel()`:

```kotlin
@Composable
fun FeatureContent(
    graph: FeatureGraph,
    content: @Composable () -> Unit,
) {
    CompositionLocalProvider(
        LocalMetroViewModelFactory provides graph.metroViewModelFactory,
        content = content,
    )
}
```

Then request ViewModels in composables:

```kotlin
@Composable
fun FeatureScreen(
    viewModel: FeatureViewModel = metroViewModel(),
) {
    // ...
}
```

For manual assisted factories:

```kotlin
@Composable
fun DetailsScreen(
    id: String,
    viewModel: DetailsViewModel = assistedMetroViewModel<DetailsViewModel, DetailsViewModel.Factory> {
        create(id)
    },
) {
    // ...
}
```

If `metroViewModel()` crashes because no factory is available, inspect the nearest `CompositionLocalProvider` and ensure it provides the graph's `metroViewModelFactory`.
