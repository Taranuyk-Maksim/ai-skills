# Feature Navigation

## Table of Contents

1. Route design
2. Back-stack operations
3. Entry providers
4. Feature NavGraph shape
5. Navigation callbacks
6. Testing simple flows

## Route Design

Represent destinations as small keys:

```kotlin
@Serializable
sealed interface FeatureRoute : NavKey {
    @Serializable data object List : FeatureRoute
    @Serializable data class Detail(val id: String) : FeatureRoute
    @Serializable data object Create : FeatureRoute
}
```

Use:

- `data object` for destinations without arguments.
- `data class` for destinations with arguments.
- Stable primitive/string/value arguments, not mutable UI state or large domain objects.
- A route family per feature or flow when it improves type safety and module boundaries.

## Back-Stack Operations

Navigation 3 back-stack mutations are ordinary list mutations:

```kotlin
backStack.add(FeatureRoute.Detail(id))
backStack.removeLastOrNull()
backStack[backStack.lastIndex] = FeatureRoute.Create
while (backStack.size > 1) backStack.removeLast()
backStack.clear()
backStack.add(FeatureRoute.List)
```

At a nested graph root, decide whether back should pop locally or delegate to the parent:

```kotlin
onBack = {
    if (backStack.size > 1) {
        backStack.removeLastOrNull()
    } else {
        onNavigateBack()
    }
}
```

## Entry Providers

Prefer the `entryProvider` DSL for type-safe route-to-content mapping:

```kotlin
entryProvider = entryProvider {
    entry<FeatureRoute.List> {
        ListScreen(
            onOpenDetail = { id -> backStack.add(FeatureRoute.Detail(id)) },
            onCreate = { backStack.add(FeatureRoute.Create) },
        )
    }

    entry<FeatureRoute.Detail> { route ->
        DetailScreen(
            id = route.id,
            onBack = { backStack.removeLastOrNull() },
        )
    }
}
```

Use a direct lambda with `when` only when dynamic fallback behavior is needed.

## Feature NavGraph Shape

Expose one composable entry point for feature-internal navigation:

```kotlin
@Composable
fun FeatureNavGraph(
    onNavigateBack: () -> Unit,
    onOpenExternalFeature: (ExternalId) -> Unit,
) {
    val backStack = rememberNavBackStack(FeatureRoute.List)

    NavDisplay(
        backStack = backStack,
        onBack = {
            if (backStack.size > 1) backStack.removeLastOrNull()
            else onNavigateBack()
        },
        entryDecorators = listOf(
            rememberSaveableStateHolderNavEntryDecorator(),
            rememberViewModelStoreNavEntryDecorator(),
        ),
        entryProvider = entryProvider {
            entry<FeatureRoute.List> {
                ListScreen(
                    onOpenDetail = { id -> backStack.add(FeatureRoute.Detail(id)) },
                    onOpenExternalFeature = onOpenExternalFeature,
                )
            }
            entry<FeatureRoute.Detail> { route ->
                DetailScreen(
                    id = route.id,
                    onBack = { backStack.removeLastOrNull() },
                )
            }
        },
    )
}
```

This is a pattern, not a required filename or class structure. Match the repository's existing module/API style.

## Navigation Callbacks

Keep screens reusable:

- Screens receive callbacks such as `onOpenDetail(id)` and `onBack()`.
- Feature NavGraphs mutate feature-local back stacks.
- App-level navigation composes feature NavGraphs and maps cross-feature callbacks to app-level routes.
- Do not make leaf screens import app-level route types unless the project already deliberately uses a shared route API.

Use `dropUnlessResumed` for click handlers that may fire repeatedly during transitions:

```kotlin
Button(
    onClick = dropUnlessResumed {
        backStack.add(FeatureRoute.Detail(id))
    },
) {
    Text("Open")
}
```

## Testing Simple Flows

Unit-test navigator/state-holder logic as list mutations:

```kotlin
@Test
fun navigateToDetailPushesRoute() {
    val backStack = mutableStateListOf<FeatureRoute>(FeatureRoute.List)

    backStack.add(FeatureRoute.Detail("42"))

    assertEquals(FeatureRoute.Detail("42"), backStack.last())
}
```

Use Compose UI tests to verify that entry content appears after clicking navigation controls.
