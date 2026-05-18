# Component API

## Table of Contents

1. Naming
2. Parameter order
3. Modifiers
4. State and callbacks
5. Slots
6. CompositionLocal

## Naming

Follow official Compose naming:

- Unit-returning composables use PascalCase: `ProfileCard()`.
- Value-returning composables use camelCase: `rememberProfileState()`.
- CompositionLocals start with `Local`.
- Event callbacks describe the event: `onClick`, `onValueChange`, `onDismissRequest`.

Use design intent for ui-kit components: `PrimaryActionButton`, `AmountInput`, `ErrorBanner`, `EmptyState`.

## Parameter Order

Preferred order:

1. Required data.
2. Required event callbacks.
3. `modifier: Modifier = Modifier`.
4. Optional configuration.
5. Optional/trailing content slots.

```kotlin
@Composable
fun UserCard(
    userName: String,
    onClick: () -> Unit,
    modifier: Modifier = Modifier,
    enabled: Boolean = true,
    trailingContent: @Composable RowScope.() -> Unit = {},
)
```

Do not make event lambdas the trailing lambda; reserve trailing lambdas for UI content.

## Modifiers

- Every public UI composable accepts `modifier: Modifier = Modifier`.
- Apply the passed modifier to the root element exactly once.
- Do not reuse one modifier parameter on multiple children.
- Modifier order is part of behavior; preserve caller modifiers outside component internals.

Good:

```kotlin
Card(modifier = modifier) {
    Content(Modifier.padding(16.dp))
}
```

## State And Callbacks

Reusable components should be stateless where practical:

```kotlin
@Composable
fun SearchField(
    value: String,
    onValueChange: (String) -> Unit,
    modifier: Modifier = Modifier,
)
```

Do not pass `MutableState<T>` or ViewModels to reusable components.

For stateful convenience wrappers, also provide stateless core when reuse matters.

## Slots

Use slots when caller content varies structurally:

```kotlin
@Composable
fun SettingsRow(
    title: String,
    modifier: Modifier = Modifier,
    leading: (@Composable RowScope.() -> Unit)? = null,
    trailing: (@Composable RowScope.() -> Unit)? = null,
)
```

Avoid slots when a simple typed parameter communicates the design better.

## CompositionLocal

Use CompositionLocal only for tree-scoped, cross-cutting values where passing a parameter through every layer is worse.

Good candidates: theme/tokens, content color, typography, density-like environment values.

Bad candidates: ViewModels, navigation controllers, repositories, feature state, event handlers.
