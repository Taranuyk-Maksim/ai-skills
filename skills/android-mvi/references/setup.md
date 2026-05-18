# Setup

## Table of Contents

1. Choose the holder
2. File shape
3. State
4. Intent
5. Effect
6. SharedFlow lifecycle collection extension
7. Route and screen split
8. Dependencies

## Choose The Holder

Use a `ViewModel` when the screen:

- Needs data/domain layer access.
- Handles business logic.
- Must survive configuration changes.
- Owns screen-level UI state while the destination is on the back stack.

Use a plain class state holder when the logic is UI-lifetime-only and tied to UI element state, such as adaptive navigation chrome, drawer behavior, or complex reusable components. Do not make reusable UI widgets depend on screen ViewModels.

## File Shape

Match existing project naming, but keep these roles separate:

```text
LoginState.kt
LoginIntent.kt
LoginEffect.kt
LoginViewModel.kt
LoginRoute.kt
LoginScreen.kt
```

Small projects may colocate state/intent/effect in one file. Large features should keep them separate.

## State

`State` is the complete render model for the screen:

```kotlin
data class ProfileState(
    val title: String = "",
    val userName: String = "",
    val avatarUrl: String? = null,
    val isLoading: Boolean = false,
    val isSaveEnabled: Boolean = false,
    val items: List<ProfileItemState> = emptyList(),
)

data class ProfileItemState(
    val id: String,
    val title: String,
    val subtitle: String,
    val isSelected: Boolean,
)
```

Keep state immutable and display-ready.

## Intent

Intents are user or lifecycle inputs to the ViewModel:

```kotlin
sealed interface ProfileIntent {
    data object Started : ProfileIntent
    data object RefreshClicked : ProfileIntent
    data class NameChanged(val value: String) : ProfileIntent
    data class ItemClicked(val id: String) : ProfileIntent
    data object SaveClicked : ProfileIntent
}
```

Use intent names that describe what happened, not what implementation should run. Prefer `SaveClicked` over `ValidateAndSubmit`.

## Effect

Effects are one-off requests that should not be stored as durable UI state:

```kotlin
sealed interface ProfileEffect {
    data object NavigateBack : ProfileEffect
    data class ShowSnackbar(val message: String) : ProfileEffect
}
```

Use effects sparingly. If something must be visible after rotation/process restoration, it is state, not an effect.

Expose effects as `SharedFlow`:

```kotlin
private val _effects = MutableSharedFlow<ProfileEffect>()
val effects: SharedFlow<ProfileEffect> = _effects.asSharedFlow()
```

Emit from `viewModelScope`:

```kotlin
viewModelScope.launch {
    _effects.emit(ProfileEffect.NavigateBack)
}
```

## SharedFlow Lifecycle Collection Extension

During first MVI setup, add this extension to the shared UI/utils module so every Compose effect subscription is lifecycle-aware and consistent:

```kotlin
@SuppressLint("ComposableNaming")
@Composable
fun <T> SharedFlow<T>.collectWithLifecycle(
    minActiveState: Lifecycle.State = Lifecycle.State.STARTED,
    onCollect: (T) -> Unit,
) {
    val lifecycleOwner = LocalLifecycleOwner.current

    LaunchedEffect(this, lifecycleOwner) {
        this@collectWithLifecycle
            .flowWithLifecycle(
                lifecycle = lifecycleOwner.lifecycle,
                minActiveState = minActiveState,
            )
            .collectLatest(onCollect)
    }
}
```

Required imports:

```kotlin
import android.annotation.SuppressLint
import androidx.compose.runtime.Composable
import androidx.compose.runtime.LaunchedEffect
import androidx.lifecycle.Lifecycle
import androidx.lifecycle.compose.LocalLifecycleOwner
import androidx.lifecycle.flowWithLifecycle
import kotlinx.coroutines.flow.SharedFlow
import kotlinx.coroutines.flow.collectLatest
```

Use this extension for all ViewModel effect streams in route/container composables. Do not hand-roll `LaunchedEffect { effects.collect { ... } }` in each screen.

## Route And Screen Split

Use a route/container composable to connect ViewModel to stateless UI:

```kotlin
@Composable
fun ProfileRoute(
    viewModel: ProfileViewModel = viewModel(),
    onNavigateBack: () -> Unit,
) {
    val state by viewModel.state.collectAsStateWithLifecycle()

    viewModel.effects.collectWithLifecycle { effect ->
        when (effect) {
            ProfileEffect.NavigateBack -> onNavigateBack()
            is ProfileEffect.ShowSnackbar -> { /* UI-owned snackbar execution */ }
        }
    }

    ProfileScreen(
        state = state,
        onIntent = viewModel::onIntent,
    )
}
```

The stateless screen takes only state and event callbacks:

```kotlin
@Composable
fun ProfileScreen(
    state: ProfileState,
    onIntent: (ProfileIntent) -> Unit,
) {
    // Render only.
}
```

## Dependencies

For Android Compose, prefer lifecycle-aware Flow collection:

```kotlin
implementation("androidx.lifecycle:lifecycle-runtime-compose:<version>")
```

Use `collectAsStateWithLifecycle()` on Android. Use `collectAsState()` only for platform-agnostic Compose code where lifecycle-runtime-compose is unavailable.
