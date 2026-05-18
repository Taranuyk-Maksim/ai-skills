# Animations and Transitions

## Table of Contents

1. Global transitions
2. Pop transitions
3. Per-entry transition metadata
4. Predictive back
5. Shared elements
6. Transition review

## Global Transitions

Set default transitions on `NavDisplay`:

```kotlin
NavDisplay(
    backStack = backStack,
    transitionSpec = {
        slideInHorizontally(initialOffsetX = { it }) togetherWith
            slideOutHorizontally(targetOffsetX = { -it })
    },
    popTransitionSpec = {
        slideInHorizontally(initialOffsetX = { -it }) togetherWith
            slideOutHorizontally(targetOffsetX = { it })
    },
    entryProvider = entryProvider { /* entries */ },
)
```

Use simple, consistent transitions first. Add per-entry overrides only when a destination genuinely needs a different motion model.

## Pop Transitions

Use `popTransitionSpec` for back navigation. Keep it directionally inverse to `transitionSpec` unless the design requires a different behavior.

For modal-style screens:

```kotlin
transitionSpec = {
    slideInVertically(initialOffsetY = { it }) togetherWith
        ExitTransition.KeepUntilTransitionsFinished
}
popTransitionSpec = {
    EnterTransition.None togetherWith
        slideOutVertically(targetOffsetY = { it })
}
```

## Per-Entry Transition Metadata

Use `NavDisplay` transition metadata keys for screen-specific overrides:

```kotlin
entry<Route.Modal>(
    metadata = metadata {
        put(NavDisplay.TransitionKey) {
            slideInVertically(initialOffsetY = { it }) togetherWith
                ExitTransition.KeepUntilTransitionsFinished
        }
        put(NavDisplay.PopTransitionKey) {
            EnterTransition.None togetherWith
                slideOutVertically(targetOffsetY = { it })
        }
    },
) {
    ModalScreen()
}
```

Use per-entry metadata instead of branching inside a global transition for one-off destinations.

## Predictive Back

Use `predictivePopTransitionSpec` when the app needs custom predictive back motion:

```kotlin
NavDisplay(
    backStack = backStack,
    predictivePopTransitionSpec = { swipeEdge ->
        when (swipeEdge) {
            NavigationEvent.SwipeEdge.LEFT ->
                slideInHorizontally(initialOffsetX = { -it }) togetherWith
                    slideOutHorizontally(targetOffsetX = { it })
            else ->
                slideInHorizontally(initialOffsetX = { it }) togetherWith
                    slideOutHorizontally(targetOffsetX = { -it })
        }
    },
    entryProvider = entryProvider { /* entries */ },
)
```

If the default predictive back behavior is already correct, avoid custom code.

## Shared Elements

Use shared elements only when the project is on a Navigation 3 version that supports them and the UI is wrapped in `SharedTransitionLayout`:

```kotlin
SharedTransitionLayout {
    NavDisplay(
        backStack = backStack,
        sharedTransitionScope = this,
        entryProvider = entryProvider {
            entry<Route.List> {
                ListScreen(
                    sharedTransitionScope = this@SharedTransitionLayout,
                    onOpenDetail = { id -> backStack.add(Route.Detail(id)) },
                )
            }
            entry<Route.Detail> { route ->
                DetailScreen(
                    id = route.id,
                    sharedTransitionScope = this@SharedTransitionLayout,
                )
            }
        },
    )
}
```

Inside entry content, use `LocalNavAnimatedContentScope.current` as the animated visibility scope for shared elements.

## Transition Review

Before finishing transition work:

- Confirm imports come from the project's Compose animation and Navigation 3 versions.
- Confirm per-entry metadata keys match the installed Navigation 3 API.
- Confirm overlays/dialogs/sheets still render previous content correctly.
- Test forward, back, and predictive-back paths.
- Avoid adding animation code to leaf screens when the behavior belongs in `NavDisplay` or metadata.
