# Troubleshooting

## Logic Still Lives In Compose

Symptoms:

- Composable calculates `isSubmitEnabled`.
- Composable filters/sorts domain lists.
- Composable calls repositories or use cases.
- Composable launches business coroutines.

Fix:

- Add/extend intent.
- Move logic to ViewModel.
- Expose the result as primitive/display-ready state.
- Add a ViewModel test for the moved behavior.

## State Contains Domain Models

Symptoms:

- `State` has `User`, `Account`, `Transaction`, DTOs, or use-case result types.
- Composable formats domain data.
- UI tests need domain fixtures to render a screen.

Fix:

- Create UI item state models.
- Map domain to UI state in ViewModel/mapper.
- Keep only stable IDs and display-ready primitive fields.

## ViewModel In Stateless Screen

Symptoms:

- `@Composable fun Screen(viewModel: XViewModel)`.
- Preview requires DI or fake ViewModel.
- Reusable components call `viewModel.on...`.

Fix:

- Split `Route` and `Screen`.
- Keep ViewModel access in `Route`.
- Pass `state` and `onIntent` to `Screen`.

## Navigation In ViewModel

Symptoms:

- ViewModel stores `NavController`.
- ViewModel imports navigation UI/runtime objects unnecessarily.
- Tests need navigation framework objects.

Fix:

- Emit `Effect.Navigate...` or update explicit state.
- Execute navigation in route/container UI.
- Keep route keys/back-stack changes at the navigation owner.

## Snackbar Or Animation Crashes

Symptoms:

- ViewModel stores `SnackbarHostState`, `DrawerState`, `LazyListState`, or `CoroutineScope`.
- Animation suspend functions fail from `viewModelScope`.

Fix:

- Keep UI state holder objects in Compose/plain UI state holders.
- Let ViewModel emit state/effect requests.
- Execute snackbar/animation using composition-scoped objects and coroutine scope.

## StateFlow Collected Without Lifecycle

Symptoms:

- Android Compose uses `collectAsState()` for ViewModel `StateFlow`.
- Screen keeps collecting while not lifecycle-started.

Fix:

- Add lifecycle runtime compose dependency if missing.
- Use `collectAsStateWithLifecycle()` in Android UI.
- Use `collectAsState()` only in platform-agnostic Compose code.

## Effects Replay Unexpectedly

Symptoms:

- Navigation repeats after rotation.
- Snackbar shows again after returning to screen.

Fix:

- Do not store one-off effects in durable state.
- Prefer a dedicated `SharedFlow` effect stream for transient effects.
- Collect effect streams in Compose with the shared `SharedFlow<T>.collectWithLifecycle(...)` extension.
- If the information must survive rotation, model it as state and require an explicit consumed/dismissed intent.

## Effects Collected Without Lifecycle

Symptoms:

- Route composable contains repeated `LaunchedEffect(viewModel) { viewModel.effects.collect { ... } }`.
- Effects keep collecting below the desired lifecycle state.
- Every screen implements effect collection differently.

Fix:

- Add the shared `SharedFlow<T>.collectWithLifecycle(...)` extension to the UI/utils module.
- Replace raw collection with `viewModel.effects.collectWithLifecycle { effect -> ... }`.
- Keep navigation/snackbar execution inside the route/container composable.

## Too Much In ViewModel

Symptoms:

- ViewModel manipulates `LazyListState`, focus, animations, or raw UI toolkit state.
- ViewModel knows layout/window details that are purely visual.

Fix:

- Keep business/screen state in ViewModel.
- Keep UI element state in Compose or a plain UI state holder.
- Pass only necessary primitive information from ViewModel to UI state holders.
