# State Contract

## Table of Contents

1. Primitive-focused state
2. Display-ready values
3. Domain-to-UI mapping
4. Loading, error, and empty states
5. Collections
6. What not to store

## Primitive-Focused State

Use primitives and simple UI models:

- `String`
- `Boolean`
- `Int`, `Long`, `Float`, `Double`
- Simple enums for UI modes
- Nullable primitive values when absence matters
- Lists of UI item models whose fields are also primitive/display-ready

Avoid exposing domain models directly. The UI state is a rendering contract, not a domain object transport.

## Display-Ready Values

The ViewModel should prepare values so Compose does not decide business presentation:

```kotlin
data class TransferState(
    val amountText: String,
    val feeText: String,
    val recipientName: String,
    val isSubmitEnabled: Boolean,
    val submitButtonText: String,
    val errorText: String?,
)
```

Compose should not calculate `isSubmitEnabled`, choose error copy, or format amounts from domain entities unless it is purely visual and local.

## Domain-To-UI Mapping

Map domain/data models in ViewModel or mapper classes:

```kotlin
private fun User.toUiState(): UserState {
    return UserState(
        id = id.value,
        fullName = "$firstName $lastName",
        initials = "${firstName.first()}${lastName.first()}",
        isVerified = verificationStatus == VerificationStatus.Verified,
    )
}
```

Use mapper functions or classes when mapping becomes large. Keep mappers deterministic and unit-testable.

## Loading, Error, And Empty States

Prefer explicit render fields over implicit inference:

```kotlin
data class ContactsState(
    val isLoading: Boolean = false,
    val isRefreshing: Boolean = false,
    val items: List<ContactItemState> = emptyList(),
    val emptyTitle: String? = null,
    val emptyMessage: String? = null,
    val errorMessage: String? = null,
)
```

Use sealed screen states only when the UI truly has mutually exclusive full-screen modes:

```kotlin
sealed interface PaymentState {
    data object Loading : PaymentState
    data class Content(/* primitive fields */) : PaymentState
    data class Error(val message: String) : PaymentState
}
```

Do not force sealed states for ordinary forms where multiple flags can legitimately coexist.

## Collections

Use stable UI item IDs:

```kotlin
data class TransactionItemState(
    val id: String,
    val title: String,
    val subtitle: String,
    val amountText: String,
    val isPending: Boolean,
)
```

Do not expose `List<Transaction>` and make Compose decide title, subtitle, amount formatting, pending status text, or visibility.

## What Not To Store

Do not put these in screen `State`:

- Domain entities such as `User`, `Account`, `Transaction`, `Money`, or network DTOs.
- Repositories, use cases, services, or data sources.
- `Context`, `Resources`, `NavController`, `SnackbarHostState`, `FocusRequester`, `LazyListState`, `CoroutineScope`.
- Lambdas/callbacks.
- Mutable collections.
- `MutableState`, `State`, `Flow`, `LiveData`, or `Channel`.
- `Painter`, `ImageVector`, or other UI toolkit instances unless the existing design system explicitly uses them as static UI tokens.

If a state field is not directly renderable, map it before exposing it.
