---
name: navigation3
description: "Jetpack Navigation 3 for Compose apps. Use when adding, migrating, maintaining, or debugging AndroidX Navigation 3 navigation: NavKey routes, NavBackStack/rememberNavBackStack, NavDisplay, entryProvider/NavEntry, entry decorators, ViewModel scoping, multiple back stacks, bottom navigation, scenes, dialogs, bottom sheets, adaptive layouts, metadata, transitions, predictive back, Navigation 2 migration, deep links, results, or navigation tests."
---

# Navigation 3

Use this skill to work with Jetpack Navigation 3 in Compose codebases according to Android Developers guidance.

Navigation 3 is a Compose-first navigation library where application code owns navigation state. The back stack is a snapshot-state-backed list of keys; `NavDisplay` observes that list and renders matching `NavEntry` content.

Current AndroidX stable docs use `androidx.navigation3:navigation3-*:1.1.1`; check the target repository's version catalog before using newer alpha APIs.

## Load Only What The Task Needs

- First-time project setup or adding Nav3 dependencies: read `references/setup.md`.
- Adding screens, routes, entry providers, or simple back-stack operations: read `references/feature-navigation.md`.
- Maintaining existing Nav3 code, modularizing routes, or changing feature boundaries: read `references/maintenance-and-modularization.md`.
- Bottom navigation, tabs, rail navigation, or preserving independent stacks: read `references/multiple-back-stacks.md`.
- Dialogs, bottom sheets, custom layouts, list-detail, adaptive panes, or metadata-driven UI: read `references/scenes-overlays-adaptive.md`.
- Animations, per-screen transitions, predictive back, or shared elements: read `references/animations-and-transitions.md`.
- Migration from Navigation 2, deep links, returning results, double navigation, state loss, or broken back behavior: read `references/migration-and-troubleshooting.md`.

Primary docs:

- https://developer.android.com/guide/navigation/navigation-3
- https://developer.android.com/guide/navigation/navigation-3/get-started
- https://developer.android.com/guide/navigation/navigation-3/basics
- https://developer.android.com/guide/navigation/navigation-3/save-state
- https://developer.android.com/jetpack/androidx/releases/navigation3

## Core Model

- Model destinations as keys, not strings. Prefer strongly typed route objects/classes.
- Keep keys small and serializable. Store IDs and stable arguments, not repositories, large payloads, callbacks, or UI state.
- Use `rememberNavBackStack` when back-stack state should survive configuration changes and process death.
- Make saveable keys implement `NavKey` and annotate each key with `@Serializable`.
- Mutate the back stack directly: push with `add`, pop with `removeLastOrNull`, replace by assigning the last item, and clear by mutating the list.
- Use `NavDisplay` to render the stack and `entryProvider` to map each key type to content.
- Add `rememberSaveableStateHolderNavEntryDecorator()` when entry-local saveable UI state matters.
- Add `rememberViewModelStoreNavEntryDecorator()` when ViewModels should be scoped to back-stack entries.
- Put navigation decisions at UI/state-holder boundaries. Screens should expose callbacks instead of importing unrelated feature routes.

## First Implementation Checklist

1. Inspect the project: Compose version, Navigation 3 version, Kotlin serialization plugin, version catalog, module boundaries, and existing navigation style.
2. Add only required dependencies: runtime + ui first, ViewModel decorator and adaptive artifacts only when needed.
3. Define route keys as `@Serializable` `data object` or `data class` types implementing `NavKey`.
4. Create the back stack with `rememberNavBackStack(startKey)` for persisted navigation state.
5. Render it with `NavDisplay(backStack, onBack, entryProvider)`.
6. Add entry decorators for saveable state and ViewModel scoping when screens use `rememberSaveable` or `viewModel()`.
7. Write navigation callbacks that mutate the back stack and guard root back behavior.
8. Compile and run focused navigation tests or UI smoke tests.

## Standard Pattern

```kotlin
@Serializable
sealed interface AppRoute : NavKey {
    @Serializable
    data object Home : AppRoute

    @Serializable
    data class Detail(val id: String) : AppRoute
}

@Composable
fun AppNav() {
    val backStack = rememberNavBackStack(AppRoute.Home)

    NavDisplay(
        backStack = backStack,
        onBack = { backStack.removeLastOrNull() },
        entryDecorators = listOf(
            rememberSaveableStateHolderNavEntryDecorator(),
            rememberViewModelStoreNavEntryDecorator(),
        ),
        entryProvider = entryProvider {
            entry<AppRoute.Home> {
                HomeScreen(
                    onOpenDetail = { id -> backStack.add(AppRoute.Detail(id)) },
                )
            }
            entry<AppRoute.Detail> { route ->
                DetailScreen(
                    id = route.id,
                    onBack = { backStack.removeLastOrNull() },
                )
            }
        },
    )
}
```

## Maintenance Checklist

Before changing existing Navigation 3 code:

1. Identify whether the task changes dependencies, route keys, state saving, rendering, module boundaries, scene behavior, transitions, or migration logic.
2. Load the matching reference file rather than all references.
3. Preserve existing public route APIs unless the task explicitly asks for a migration.
4. Avoid introducing Navigation 2 `NavController`, string-route, or `NavHost` patterns into Navigation 3 code.
5. Keep cross-feature navigation as callbacks or app-level orchestration.
6. Confirm state retention behavior after changes: back stack, saveable state, and ViewModel lifetime.
7. Verify back behavior at stack root and nested-stack root.

## Quick Operations

```kotlin
backStack.add(Route.Detail(id))                     // navigate forward
backStack.removeLastOrNull()                        // navigate back
backStack[backStack.lastIndex] = Route.Settings     // replace current
while (backStack.size > 1) backStack.removeLast()   // pop to root
backStack.clear(); backStack.add(Route.Home)        // reset flow
```

For click handlers that can fire repeatedly during lifecycle transitions, wrap navigation with lifecycle-aware guards such as `dropUnlessResumed` when the project has the lifecycle compose dependency.
