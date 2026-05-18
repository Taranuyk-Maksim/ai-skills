# Intents and Effects

## Table of Contents

1. Intent design
2. ViewModel event handling
3. Navigation
4. Snackbars and messages
5. Dialogs
6. Effects versus state

## Intent Design

Model every meaningful input as an intent:

```kotlin
sealed interface CheckoutIntent {
    data object Started : CheckoutIntent
    data class AmountChanged(val value: String) : CheckoutIntent
    data class RecipientSelected(val id: String) : CheckoutIntent
    data object SubmitClicked : CheckoutIntent
    data object ErrorMessageShown : CheckoutIntent
}
```

Use one `onIntent(intent)` entry point when the project wants strict MVI. If the local convention uses named ViewModel methods, keep the same underlying separation: UI calls ViewModel, ViewModel updates state/effects.

## ViewModel Event Handling

Handle intents synchronously when possible:

```kotlin
fun onIntent(intent: CheckoutIntent) {
    when (intent) {
        is CheckoutIntent.AmountChanged -> updateAmount(intent.value)
        is CheckoutIntent.RecipientSelected -> selectRecipient(intent.id)
        CheckoutIntent.SubmitClicked -> submit()
        CheckoutIntent.Started -> load()
        CheckoutIntent.ErrorMessageShown -> clearError()
    }
}
```

Launch work from the ViewModel for business/data operations:

```kotlin
private fun submit() {
    val current = state.value
    if (!current.isSubmitEnabled || current.isLoading) return

    viewModelScope.launch {
        _state.update { it.copy(isLoading = true, errorMessage = null) }
        runCatching { submitPayment(current.amountText, current.recipientId) }
            .onSuccess { _effects.emit(CheckoutEffect.NavigateSuccess) }
            .onFailure { error ->
                _state.update {
                    it.copy(isLoading = false, errorMessage = error.message ?: "Something went wrong")
                }
            }
    }
}
```

## Navigation

Official Android guidance treats navigation execution as UI behavior logic. In MVI, let ViewModel decide that navigation should happen, but let UI execute it:

```kotlin
sealed interface CheckoutEffect {
    data object NavigateSuccess : CheckoutEffect
}
```

```kotlin
viewModel.effects.collectWithLifecycle { effect ->
    when (effect) {
        CheckoutEffect.NavigateSuccess -> onNavigateSuccess()
    }
}
```

Use the shared `SharedFlow<T>.collectWithLifecycle(...)` extension from setup for every effect subscription. Do not repeat raw `LaunchedEffect + collect` blocks per screen.

Do not store `NavController` in ViewModel or `State`.

## Snackbars And Messages

If a message must survive configuration changes or be visible as part of the screen, store it in state:

```kotlin
data class State(val errorMessage: String? = null)
```

If it is a one-time transient message, use an effect:

```kotlin
sealed interface Effect {
    data class ShowSnackbar(val message: String) : Effect
}
```

The UI owns `SnackbarHostState.showSnackbar(...)` because it is a UI object and may require composition-scoped coroutine behavior.

## Dialogs

Use state for durable dialog visibility:

```kotlin
data class DeleteState(
    val showConfirmDelete: Boolean = false,
)
```

Use intents for dialog actions:

```kotlin
sealed interface DeleteIntent {
    data object DeleteClicked : DeleteIntent
    data object DeleteConfirmed : DeleteIntent
    data object DeleteDismissed : DeleteIntent
}
```

If the project models dialogs as navigation destinations, let navigation state own dialog presence and keep ViewModel intents focused on decisions/data changes.

## Effects Versus State

Use state when:

- It describes what the screen should render now.
- It must survive recomposition/configuration changes.
- It can be re-rendered safely.

Use effects when:

- It is a one-off command to the UI environment.
- Replaying it after rotation would be wrong.
- It requires UI-only objects, such as navigation controller or snackbar host.

Avoid event wrappers in `State` unless the existing project has that convention. Prefer explicit state or a dedicated `SharedFlow` effect stream collected with `collectWithLifecycle`.
