---
name: android-mvi
description: "Android MVI and unidirectional data flow for Jetpack Compose. Use when creating, refactoring, reviewing, or debugging Compose screens so UI logic and business logic move out of composables into a ViewModel/state holder; UI state is immutable, display-ready, and primitive-focused; user actions become intents/events; side effects are explicit; StateFlow is collected lifecycle-aware; and ViewModels are unit-testable."
---

# Android MVI

Use this skill to implement an opinionated MVI-style screen architecture on top of Google's Android UI layer, ViewModel, Compose state, and unidirectional data flow guidance.

The core rule: Compose renders state and sends user intents. ViewModel/state holder owns screen logic, transforms data into UI state, and emits one-off effects when needed.

## Load Only What The Task Needs

- First-time screen setup or choosing file structure: read `references/setup.md`.
- Refactoring logic out of Compose into ViewModel: read `references/refactor-compose-logic.md`.
- Designing `State`, primitives, loading/error/empty states, or mapping domain models: read `references/state-contract.md`.
- Handling user actions, navigation requests, snackbars, dialogs, and one-off work: read `references/intents-and-effects.md`.
- Reviewing or testing a screen/ViewModel: read `references/testing-and-review.md`.
- Fixing common MVI bugs: read `references/troubleshooting.md`.

Primary official docs:

- https://developer.android.com/topic/architecture/ui-layer
- https://developer.android.com/topic/architecture/ui-layer/stateholders
- https://developer.android.com/topic/architecture/ui-layer/state-production
- https://developer.android.com/topic/architecture/ui-layer/events
- https://developer.android.com/develop/ui/compose/architecture
- https://developer.android.com/develop/ui/compose/state
- https://developer.android.com/develop/ui/compose/state-hoisting

## Contract

Follow this screen contract unless the existing codebase has a stricter local convention:

```kotlin
data class LoginState(
    val email: String = "",
    val password: String = "",
    val isSubmitEnabled: Boolean = false,
    val isLoading: Boolean = false,
    val errorMessage: String? = null,
)

sealed interface LoginIntent {
    data class EmailChanged(val value: String) : LoginIntent
    data class PasswordChanged(val value: String) : LoginIntent
    data object SubmitClicked : LoginIntent
    data object ErrorShown : LoginIntent
}

sealed interface LoginEffect {
    data object NavigateHome : LoginEffect
    data class ShowSnackbar(val message: String) : LoginEffect
}
```

```kotlin
class LoginViewModel(
    private val login: LoginUseCase,
) : ViewModel() {
    private val _state = MutableStateFlow(LoginState())
    val state: StateFlow<LoginState> = _state.asStateFlow()

    private val _effects = MutableSharedFlow<LoginEffect>()
    val effects: SharedFlow<LoginEffect> = _effects.asSharedFlow()

    fun onIntent(intent: LoginIntent) {
        when (intent) {
            is LoginIntent.EmailChanged -> updateEmail(intent.value)
            is LoginIntent.PasswordChanged -> updatePassword(intent.value)
            LoginIntent.SubmitClicked -> submit()
            LoginIntent.ErrorShown -> clearError()
        }
    }
}
```

```kotlin
@Composable
fun LoginRoute(
    viewModel: LoginViewModel = viewModel(),
    onNavigateHome: () -> Unit,
) {
    val state by viewModel.state.collectAsStateWithLifecycle()

    viewModel.effects.collectWithLifecycle { effect ->
        when (effect) {
            LoginEffect.NavigateHome -> onNavigateHome()
            is LoginEffect.ShowSnackbar -> { /* show snackbar in UI scope */ }
        }
    }

    LoginScreen(
        state = state,
        onIntent = viewModel::onIntent,
    )
}

@Composable
fun LoginScreen(
    state: LoginState,
    onIntent: (LoginIntent) -> Unit,
) {
    // Stateless rendering only.
}
```

## Non-Negotiables

- Do not put business logic, validation rules, repository calls, filtering, sorting, formatting decisions, or cross-field derived state in composables.
- Do not expose mutable state from ViewModel.
- Do not pass ViewModel into reusable UI composables; keep it in a route/container composable.
- Do not put domain models, repositories, callbacks, Compose state types, Android `Context`, `Resources`, `SnackbarHostState`, `NavController`, or `CoroutineScope` in `State`.
- Keep `State` primitive-focused: strings, booleans, numbers, simple enums, and lists of UI item models whose fields are also display-ready primitive values.
- Let Compose own pure UI element state only when it is truly visual and local, such as focus, pressed/expanded state, scroll state, animation state, or text field cursor internals.
- Use `collectAsStateWithLifecycle()` on Android when collecting `StateFlow` in Compose.
- Use the project's `SharedFlow<T>.collectWithLifecycle(...)` extension for ViewModel effect subscriptions in Compose. Add it to a shared UI/utils module during first setup if it does not exist.
- Keep navigation and snackbar execution in UI, but make the decision/request explicit through state or effects from the ViewModel.

## Workflow

1. Locate the screen route/container, stateless screen composable, ViewModel, state, intent/action, and effect/event types.
2. Identify all logic in Compose: validation, branching, formatting, derived flags, data loading, domain calls, list transforms, and side-effect decisions.
3. Move screen/business logic to the ViewModel or a plain state holder when it is UI-lifetime-only.
4. Map domain/data models into primitive-focused UI state before exposing them.
5. Replace direct composable mutations with `onIntent(...)`.
6. Keep composables previewable by passing sample `State` and no-op intent handlers.
7. Add or update ViewModel tests for intent-to-state/effect behavior.
