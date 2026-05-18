# State and Effects

## Table of Contents

1. State hoisting
2. ViewModel boundaries
3. remember and rememberSaveable
4. Side effects
5. One-off effects
6. Navigation

## State Hoisting

Hoist state to the lowest common owner that reads or writes it.

- Element state can stay in Compose: focus, scroll, expanded, pressed, animation state.
- Screen/business state belongs in ViewModel or screen state holder.
- Shared UI components receive values and callbacks.

```kotlin
@Composable
fun SearchScreen(
    state: SearchState,
    onIntent: (SearchIntent) -> Unit,
) {
    SearchField(
        value = state.query,
        onValueChange = { onIntent(SearchIntent.QueryChanged(it)) },
    )
}
```

## ViewModel Boundaries

ViewModels belong in route/container composables, not reusable child components.

```kotlin
@Composable
fun SearchRoute(viewModel: SearchViewModel = viewModel()) {
    val state by viewModel.state.collectAsStateWithLifecycle()
    SearchScreen(state = state, onIntent = viewModel::onIntent)
}
```

Use `$android-mvi` when refactoring business logic out of composables.

## remember And rememberSaveable

Use `remember` for values cached across recomposition:

```kotlin
val sorted = remember(items, comparator) { items.sortedWith(comparator) }
```

Use `rememberSaveable` for UI state that must survive recreation and can be saved:

```kotlin
var query by rememberSaveable { mutableStateOf("") }
```

Always include keys when cached values depend on inputs.

## Side Effects

Use effect APIs deliberately:

- `LaunchedEffect(key)`: run suspend work on enter/key change.
- `DisposableEffect(key)`: register and clean up listeners.
- `SideEffect`: publish Compose state to non-Compose code after successful recomposition.
- `rememberUpdatedState`: capture latest callback/value inside long-lived effects.
- `produceState`: convert external async data into Compose state.
- `rememberCoroutineScope`: launch work from event callbacks.

Do not write state during composition.

## One-Off Effects

Navigation/snackbar/toast/dialog commands should not be hidden inside reusable UI.

If the project uses the `android-mvi` effect pattern, collect ViewModel `SharedFlow` effects with the lifecycle-aware helper defined by that skill.

If an event must survive configuration changes, represent it as state and clear it with an explicit consumed intent.

## Navigation

Do not pass navigation controllers/back stacks into child UI components.

Use callbacks:

```kotlin
@Composable
fun UserRow(
    name: String,
    onOpenProfile: () -> Unit,
)
```

Use `$navigation3` for concrete Navigation 3 route and back-stack implementation.
