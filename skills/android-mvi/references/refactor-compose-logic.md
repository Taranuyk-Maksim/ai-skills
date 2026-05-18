# Refactor Compose Logic

## Table of Contents

1. Find logic
2. Classify logic
3. Move to ViewModel
4. Keep UI-only logic in UI
5. Before and after
6. Refactor checklist

## Find Logic

Scan composables for:

- `remember { mutableStateOf(...) }` that affects screen behavior.
- `derivedStateOf` with business or cross-field rules.
- Validation checks.
- Formatting based on domain data.
- Repository/use-case calls.
- Filtering, sorting, grouping, or pagination decisions.
- Navigation/snackbar/dialog decisions.
- Coroutine launches that perform business work.
- Branching that decides whether a submit/action is allowed.

## Classify Logic

Move to ViewModel:

- Business rules.
- Data/domain calls.
- Validation.
- Mapping domain data to visible text/flags.
- Screen-level loading/error/empty decisions.
- Cross-field derived state.
- Analytics decisions triggered by user intents, if the project puts analytics in ViewModel/state holders.

Keep in Compose or a plain UI state holder:

- Focus state.
- Scroll state.
- Text field cursor/selection internals.
- Animation state and calls needing a composition `CoroutineScope`.
- Direct snackbar host execution.
- Direct navigation controller/back-stack execution.
- Layout/window-size branching when it is purely visual.

## Move To ViewModel

Replace local state mutation with intents:

```kotlin
// Before
var email by rememberSaveable { mutableStateOf("") }
val isValid = email.contains("@")
Button(onClick = { if (isValid) submit(email) }) { ... }
```

```kotlin
// After
TextField(
    value = state.email,
    onValueChange = { onIntent(LoginIntent.EmailChanged(it)) },
)
Button(
    enabled = state.isSubmitEnabled,
    onClick = { onIntent(LoginIntent.SubmitClicked) },
) { ... }
```

ViewModel:

```kotlin
private fun updateEmail(value: String) {
    _state.update { current ->
        val email = value.trim()
        current.copy(
            email = email,
            isSubmitEnabled = email.contains("@") && current.password.length >= 8,
        )
    }
}
```

## Keep UI-Only Logic In UI

Some Compose state should remain near the composable:

```kotlin
val listState = rememberLazyListState()
val coroutineScope = rememberCoroutineScope()

FloatingActionButton(
    onClick = {
        coroutineScope.launch {
            listState.animateScrollToItem(0)
        }
    },
)
```

Do not call animation suspend functions such as `LazyListState.animateScrollToItem()` from `viewModelScope`; they may need a composition frame clock.

## Before And After

Before:

```kotlin
@Composable
fun SearchScreen(repository: Repository) {
    var query by rememberSaveable { mutableStateOf("") }
    var results by remember { mutableStateOf(emptyList<Item>()) }

    LaunchedEffect(query) {
        results = repository.search(query)
            .filter { it.enabled }
            .sortedBy { it.name }
    }

    SearchContent(
        query = query,
        results = results,
        onQueryChange = { query = it },
    )
}
```

After:

```kotlin
@Composable
fun SearchRoute(viewModel: SearchViewModel = viewModel()) {
    val state by viewModel.state.collectAsStateWithLifecycle()

    SearchScreen(
        state = state,
        onIntent = viewModel::onIntent,
    )
}
```

```kotlin
class SearchViewModel(
    private val repository: Repository,
) : ViewModel() {
    private val _state = MutableStateFlow(SearchState())
    val state = _state.asStateFlow()

    fun onIntent(intent: SearchIntent) {
        when (intent) {
            is SearchIntent.QueryChanged -> search(intent.value)
        }
    }
}
```

## Refactor Checklist

- Stateless composables no longer call repositories/use cases.
- Stateless composables no longer derive enablement/error/business flags.
- ViewModel exposes immutable `StateFlow<State>`.
- UI events call `onIntent`.
- UI-only visual state remains in Compose.
- Previews can render `Screen(state, onIntent = {})` without ViewModel.
- ViewModel tests cover moved logic.
