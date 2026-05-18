# Anti-Patterns

## Duplicate Components

Problem:

- Multiple features define similar buttons/cards/dialogs/empty states.
- Feature code wraps Material components with local styling.

Fix:

- Search ui-kit first.
- Move reusable visual patterns to ui-kit.
- Add variants or slots to existing ui-kit components when appropriate.
- Document new shared components with previews/samples.

## ViewModel In Child Components

Bad:

```kotlin
@Composable
fun UserCard(viewModel: UserViewModel) {}
```

Good:

```kotlin
@Composable
fun UserCard(
    name: String,
    onClick: () -> Unit,
    modifier: Modifier = Modifier,
) {}
```

## Business Logic In Compose

Bad:

```kotlin
val enabled = amount.toDoubleOrNull()?.let { it > balance } == true
```

Fix: calculate business flags in ViewModel/state holder and expose display-ready state.

## State Writes During Composition

Bad:

```kotlin
@Composable
fun Counter() {
    var count by remember { mutableIntStateOf(0) }
    Text("$count")
    count++
}
```

Fix: write state in callbacks/effects, not while composing.

## remember Without Keys

Bad:

```kotlin
val sorted = remember { items.sortedBy { it.name } }
```

Good:

```kotlin
val sorted = remember(items) { items.sortedBy { it.name } }
```

## Misused derivedStateOf

Use `derivedStateOf` only when input changes more often than output. Do not wrap simple string concatenation or cheap calculations that change at the same rate.

## Raw Style Escape Hatches

Problem: shared component exposes arbitrary `colors`, `shape`, `elevation`, and `textStyle` parameters everywhere.

Fix: prefer named design-system variants. Keep raw styling parameters only for low-level primitives that intentionally expose styling.

## Missing Lazy Keys

Bad:

```kotlin
LazyColumn { items(items) { ItemRow(it) } }
```

Good:

```kotlin
LazyColumn { items(items, key = { it.id }) { ItemRow(it) } }
```

## Passing Navigation Objects Down

Bad: child composable takes `NavController` or back stack.

Good: child composable takes `onOpenDetails`.

## CompositionLocal Abuse

Do not use CompositionLocal for ViewModels, repositories, navigation controllers, feature state, or event handlers.

Use it for tree-scoped design/system values with good defaults.
