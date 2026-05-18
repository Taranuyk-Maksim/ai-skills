# Maintenance and Modularization

## Table of Contents

1. Change triage
2. Module boundaries
3. Public feature APIs
4. Entry builder extension pattern
5. State-holder and navigator classes
6. Review checklist

## Change Triage

Before editing existing Navigation 3 code, identify the behavior being changed:

- New screen in an existing stack: update route keys and entry provider.
- New feature boundary: expose a feature NavGraph or entry-builder function.
- Cross-feature navigation: add callbacks at the owning boundary.
- Saved-state bug: inspect `rememberNavBackStack`, `NavKey`, `@Serializable`, and decorators.
- ViewModel lifetime bug: inspect `rememberViewModelStoreNavEntryDecorator`.
- Back behavior bug: inspect root-stack and nested-stack `onBack` handling.
- Tab/bottom-nav bug: read `multiple-back-stacks.md`.
- Dialog/sheet/adaptive UI: read `scenes-overlays-adaptive.md`.

## Module Boundaries

Treat routes as API. In a multi-module app:

- A feature owns its internal route types.
- A feature exposes a composable entry point or an entry-provider extension.
- A feature should not import unrelated feature route types for ordinary navigation.
- The app/root module maps cross-feature callbacks to app-level navigation decisions.

Feature entry point pattern:

```kotlin
@Composable
fun ProfileNavGraph(
    onNavigateBack: () -> Unit,
    onOpenSettings: () -> Unit,
)
```

App-level integration:

```kotlin
entry<AppRoute.Profile> {
    ProfileNavGraph(
        onNavigateBack = { backStack.removeLastOrNull() },
        onOpenSettings = { backStack.add(AppRoute.Settings) },
    )
}
```

## Public Feature APIs

Keep feature APIs stable:

- Prefer adding optional callbacks over exposing internal route keys.
- Keep route argument types stable and serializable.
- Do not pass lambdas, repositories, ViewModels, or platform objects in route keys.
- Rename route keys carefully because saved back stacks may deserialize old names poorly.

## Entry Builder Extension Pattern

Use entry-provider extension functions when the app has a single shared back stack and wants entries contributed from features:

```kotlin
fun EntryProviderScope<NavKey>.profileEntries(
    onOpenSettings: () -> Unit,
) {
    entry<ProfileRoute.Home> {
        ProfileScreen(onOpenSettings = onOpenSettings)
    }
    entry<ProfileRoute.Edit> {
        EditProfileScreen()
    }
}
```

App-level usage:

```kotlin
NavDisplay(
    backStack = backStack,
    entryProvider = entryProvider {
        profileEntries(onOpenSettings = { backStack.add(AppRoute.Settings) })
        settingsEntries(onBack = { backStack.removeLastOrNull() })
    },
)
```

Use this when one global stack is desired. Use nested feature NavGraphs when a feature owns an independent internal stack.

## State-Holder and Navigator Classes

For complex flows, move list mutation logic into a state holder:

```kotlin
class FeatureNavigator(
    private val backStack: MutableList<FeatureRoute>,
) {
    fun openDetail(id: String) {
        backStack.add(FeatureRoute.Detail(id))
    }

    fun goBack(): Boolean {
        if (backStack.size <= 1) return false
        backStack.removeLastOrNull()
        return true
    }
}
```

Keep the state holder UI-framework-light enough to unit test. Compose code should create and remember it near the back stack it controls.

## Review Checklist

When maintaining Nav3 code:

- Does every new saveable route implement `NavKey` and `@Serializable`?
- Did the entry provider cover every reachable key?
- Does root back delegate to the parent or app exit behavior instead of emptying the stack accidentally?
- Are ViewModels scoped to entries only where needed?
- Are cross-feature calls still callbacks?
- Does the change preserve existing deep links, saved-state restoration, and tests?
- Was the smallest relevant reference file used instead of applying unrelated patterns?
