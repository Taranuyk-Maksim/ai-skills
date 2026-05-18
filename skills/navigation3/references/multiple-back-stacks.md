# Multiple Back Stacks

## Table of Contents

1. When to use multiple stacks
2. State model
3. Navigator behavior
4. Decorated entries
5. Bottom navigation integration
6. Common bugs

## When To Use Multiple Stacks

Use multiple back stacks for bottom navigation, navigation rail, or top-level destinations where each top-level route should preserve its own nested state.

Google's recipe models this with:

- A `NavigationState` object containing top-level routes, selected index, and one back stack per top-level route.
- A `Navigator` that mutates the selected stack.
- `NavigationState.toDecoratedEntries(entryProvider)` that converts all stacks into decorated entries.
- `NavDisplay(entries = ..., onBack = ...)` rather than `NavDisplay(backStack = ...)`.

## State Model

Keep top-level routes stable and fixed-size across recompositions:

```kotlin
@Serializable
sealed interface MainRoute : NavKey {
    @Serializable data object Home : MainRoute
    @Serializable data object Search : MainRoute
    @Serializable data object Profile : MainRoute
    @Serializable data class Detail(val id: String) : MainRoute
}

class NavigationState(
    val startIndex: Int,
    val topLevelRoutes: List<MainRoute>,
    val selectedIndex: MutableIntState,
    val backStacks: Map<MainRoute, NavBackStack<NavKey>>,
) {
    val selectedTopLevelRoute: MainRoute
        get() = topLevelRoutes[selectedIndex.intValue]

    val currentBackStack: MutableList<NavKey>
        get() = backStacks.getValue(selectedTopLevelRoute)
}
```

Create each stack unconditionally:

```kotlin
@Composable
fun rememberNavigationState(
    startRoute: MainRoute,
    topLevelRoutes: List<MainRoute>,
): NavigationState {
    val startIndex = remember(topLevelRoutes, startRoute) {
        topLevelRoutes.indexOf(startRoute).also { require(it >= 0) }
    }
    val selectedIndex = rememberSaveable { mutableIntStateOf(startIndex) }

    val stacks = topLevelRoutes.associateWith { route ->
        rememberNavBackStack(route)
    }

    return remember(startIndex, topLevelRoutes, selectedIndex, stacks) {
        NavigationState(startIndex, topLevelRoutes, selectedIndex, stacks)
    }
}
```

Do not put `rememberNavBackStack` behind conditionals or loops whose size can change.

## Navigator Behavior

Implement route selection and back behavior explicitly:

```kotlin
class Navigator(private val state: NavigationState) {
    fun navigate(route: NavKey) {
        val tabIndex = state.topLevelRoutes.indexOf(route)
        if (tabIndex >= 0) {
            state.selectedIndex.intValue = tabIndex
        } else {
            state.currentBackStack.add(route)
        }
    }

    fun goBack(): Boolean {
        val stack = state.currentBackStack

        if (stack.size > 1) {
            stack.removeLastOrNull()
            return true
        }

        if (state.selectedIndex.intValue != state.startIndex) {
            state.selectedIndex.intValue = state.startIndex
            return true
        }

        return false
    }
}
```

This implements "exit through home": nested entries pop first, non-home top-level routes switch back to the starting route, and only the starting route root returns `false`.

## Decorated Entries

When displaying multiple stacks, use the `entries` overload:

```kotlin
@Composable
fun NavigationState.toDecoratedEntries(
    entryProvider: (NavKey) -> NavEntry<NavKey>,
): List<NavEntry<NavKey>> {
    val decoratedByTopLevel = topLevelRoutes.associateWith { route ->
        rememberDecoratedNavEntries(
            backStack = backStacks.getValue(route),
            entryDecorators = listOf(
                rememberSaveableStateHolderNavEntryDecorator(),
                rememberViewModelStoreNavEntryDecorator(),
            ),
            entryProvider = entryProvider,
        )
    }

    val startRoute = topLevelRoutes[startIndex]
    val startEntries = decoratedByTopLevel.getValue(startRoute)
    val currentEntries = decoratedByTopLevel.getValue(selectedTopLevelRoute)

    return if (selectedTopLevelRoute == startRoute) {
        startEntries
    } else {
        startEntries + currentEntries
    }
}
```

Every top-level stack needs its own saveable state holder. Decorate all stacks every recomposition so off-screen tab state and ViewModels remain valid.

## Bottom Navigation Integration

```kotlin
@Composable
fun MainNav() {
    val topLevelRoutes = remember {
        listOf(MainRoute.Home, MainRoute.Search, MainRoute.Profile)
    }
    val navigationState = rememberNavigationState(
        startRoute = MainRoute.Home,
        topLevelRoutes = topLevelRoutes,
    )
    val navigator = remember(navigationState) { Navigator(navigationState) }

    val entryProvider = entryProvider<NavKey> {
        entry<MainRoute.Home> { HomeScreen(onOpenDetail = { navigator.navigate(MainRoute.Detail(it)) }) }
        entry<MainRoute.Search> { SearchScreen() }
        entry<MainRoute.Profile> { ProfileScreen() }
        entry<MainRoute.Detail> { route -> DetailScreen(id = route.id) }
    }

    Scaffold(
        bottomBar = {
            NavigationBar {
                topLevelRoutes.forEach { route ->
                    NavigationBarItem(
                        selected = route == navigationState.selectedTopLevelRoute,
                        onClick = { navigator.navigate(route) },
                        icon = { /* icon */ },
                        label = { Text(route.toString()) },
                    )
                }
            }
        },
    ) { padding ->
        NavDisplay(
            modifier = Modifier.padding(padding),
            entries = navigationState.toDecoratedEntries(entryProvider),
            onBack = { navigator.goBack() },
        )
    }
}
```

Hide or change the bottom bar based on `navigationState.currentBackStack.size > 1` if nested screens should be full screen.

## Common Bugs

- State resets when switching tabs: each tab is not using its own decorated entries/saveable holder.
- ViewModels from hidden tabs are cleared: hidden stacks are not being decorated consistently.
- Back exits app from a non-home tab: `goBack()` does not switch to the start tab at top-level roots.
- Duplicate top-level entries: navigating to a selected tab pushes it instead of selecting it.
- Compose runtime error: `rememberNavBackStack` is called conditionally or with a changing number of top-level routes.
