# Setup

## Table of Contents

1. Dependencies
2. Kotlin serialization
3. Minimal Nav3 app
4. Saveable back stack
5. ViewModel scoping
6. Setup review

## Dependencies

Use the repository's version catalog and existing dependency style. For AndroidX Navigation 3 stable docs, the core artifacts are:

```toml
[versions]
nav3Core = "1.1.1"
lifecycleViewmodelNav3 = "2.11.0-beta01"
kotlinSerialization = "2.2.21"
kotlinxSerializationCore = "1.9.0"
material3AdaptiveNav3 = "1.3.0-beta01"

[libraries]
androidx-navigation3-runtime = { module = "androidx.navigation3:navigation3-runtime", version.ref = "nav3Core" }
androidx-navigation3-ui = { module = "androidx.navigation3:navigation3-ui", version.ref = "nav3Core" }
androidx-lifecycle-viewmodel-navigation3 = { module = "androidx.lifecycle:lifecycle-viewmodel-navigation3", version.ref = "lifecycleViewmodelNav3" }
kotlinx-serialization-core = { module = "org.jetbrains.kotlinx:kotlinx-serialization-core", version.ref = "kotlinxSerializationCore" }
androidx-material3-adaptive-navigation3 = { group = "androidx.compose.material3.adaptive", name = "adaptive-navigation3", version.ref = "material3AdaptiveNav3" }
```

Add only what the task needs:

- `navigation3-runtime`: `NavKey`, `NavEntry`, `entryProvider`, back-stack APIs.
- `navigation3-ui`: `NavDisplay`, scenes, transitions.
- `lifecycle-viewmodel-navigation3`: ViewModel scoping per `NavEntry`.
- `adaptive-navigation3`: Material 3 adaptive scene strategies.
- `kotlinx-serialization-core` + Kotlin serialization plugin: saveable keys.

Navigation 3 migration docs require `compileSdk` 36 or later.

## Kotlin Serialization

Apply the Kotlin serialization plugin when using `rememberNavBackStack` with saveable `NavKey` routes:

```kotlin
plugins {
    id("org.jetbrains.kotlin.plugin.serialization")
}
```

Each saveable key must implement `NavKey` and be `@Serializable`:

```kotlin
@Serializable
data object Home : NavKey

@Serializable
data class Detail(val id: String) : NavKey
```

## Minimal Nav3 App

Use a snapshot-state-backed list for the back stack and a `NavDisplay` to render it:

```kotlin
data object Home
data class Detail(val id: String)

@Composable
fun AppNav() {
    val backStack = remember { mutableStateListOf<Any>(Home) }

    NavDisplay(
        backStack = backStack,
        onBack = { backStack.removeLastOrNull() },
        entryProvider = entryProvider {
            entry<Home> {
                HomeScreen(onOpenDetail = { id -> backStack.add(Detail(id)) })
            }
            entry<Detail> { route ->
                DetailScreen(id = route.id)
            }
        },
    )
}
```

This works for transient navigation state. Prefer the saveable pattern below for production app navigation.

## Saveable Back Stack

Use `rememberNavBackStack` for state that should survive configuration changes and process death:

```kotlin
@Serializable
sealed interface AppRoute : NavKey {
    @Serializable data object Home : AppRoute
    @Serializable data class Detail(val id: String) : AppRoute
}

@Composable
fun AppNav() {
    val backStack = rememberNavBackStack(AppRoute.Home)

    NavDisplay(
        backStack = backStack,
        onBack = { backStack.removeLastOrNull() },
        entryProvider = entryProvider {
            entry<AppRoute.Home> { HomeScreen(...) }
            entry<AppRoute.Detail> { route -> DetailScreen(id = route.id) }
        },
    )
}
```

If the app needs a strongly typed subtype of `NavKey`, use a custom remember function around `rememberSerializable(serializer = serializer()) { NavBackStack(...) }`.

## ViewModel Scoping

Add entry decorators when using `rememberSaveable` state or `viewModel()` inside entries:

```kotlin
NavDisplay(
    backStack = backStack,
    onBack = { backStack.removeLastOrNull() },
    entryDecorators = listOf(
        rememberSaveableStateHolderNavEntryDecorator(),
        rememberViewModelStoreNavEntryDecorator(),
    ),
    entryProvider = entryProvider { /* entries */ },
)
```

Use `rememberSaveableStateHolderNavEntryDecorator()` first. Add `rememberViewModelStoreNavEntryDecorator()` after it so ViewModels are scoped to entries and cleared when their entry leaves the back stack.

## Setup Review

Before finishing setup:

- Confirm the project uses Compose destinations. Navigation 3 is not for Fragment/View destination graphs.
- Confirm the version catalog uses the latest stable acceptable for the project, not blindly the newest alpha.
- Confirm Kotlin serialization is available if using `rememberNavBackStack`.
- Confirm all routes placed in a saveable back stack implement `NavKey` and are `@Serializable`.
- Compile the module that owns navigation.
