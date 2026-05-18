# Scenes, Overlays, and Adaptive Layouts

## Table of Contents

1. Scene strategy model
2. Dialogs
3. Bottom sheets
4. Adaptive list-detail layouts
5. Custom scenes
6. Metadata

## Scene Strategy Model

`NavDisplay` turns decorated entries into a scene. A `SceneStrategy` decides how one or more `NavEntry` objects should be displayed.

Use scene strategies when:

- More than one destination should be visible at once.
- A destination should be rendered as an overlay.
- The layout adapts to window size or platform.
- Entry metadata should influence container behavior.

In Navigation 3 `1.1.x`, release notes describe `NavDisplay` receiving scene strategies as a list. Some guide pages and older project versions may still use the singular `sceneStrategy` parameter or chained `then` syntax. Match the installed Navigation 3 API before editing code.

```kotlin
NavDisplay(
    backStack = backStack,
    sceneStrategies = listOf(
        dialogStrategy,
        listDetailStrategy,
    ),
    entryProvider = entryProvider { /* entries */ },
)
```

`SinglePaneSceneStrategy` is the normal fallback for rendering the top entry.

## Dialogs

Represent dialogs as navigation keys when they are part of navigation/back behavior:

```kotlin
@Serializable
sealed interface SettingsRoute : NavKey {
    @Serializable data object Main : SettingsRoute
    @Serializable data object ConfirmDeleteDialog : SettingsRoute
}
```

Use dialog metadata on the dialog entry:

```kotlin
val dialogStrategy = remember { DialogSceneStrategy<SettingsRoute>() }

NavDisplay(
    backStack = backStack,
    sceneStrategies = listOf(dialogStrategy),
    onBack = { backStack.removeLastOrNull() },
    entryProvider = entryProvider {
        entry<SettingsRoute.Main> {
            SettingsScreen(
                onDeleteClick = { backStack.add(SettingsRoute.ConfirmDeleteDialog) },
            )
        }
        entry<SettingsRoute.ConfirmDeleteDialog>(
            metadata = DialogSceneStrategy.dialog(),
        ) {
            ConfirmDeleteDialog(
                onDismiss = { backStack.removeLastOrNull() },
                onConfirm = {
                    backStack.removeLastOrNull()
                    // perform delete
                },
            )
        }
    },
)
```

Keep the dialog content composable focused on dialog content. The scene strategy owns how it is displayed.

## Bottom Sheets

Navigation 3 official recipes include bottom sheets as an advanced recipe. If the project already has a bottom-sheet `SceneStrategy`, use its metadata helper and route keys.

Generic shape:

```kotlin
@Serializable
sealed interface FilterRoute : NavKey {
    @Serializable data object List : FilterRoute
    @Serializable data object FilterSheet : FilterRoute
}

entry<FilterRoute.FilterSheet>(
    metadata = BottomSheetSceneStrategy.bottomSheet(),
) {
    FilterSheetContent(
        onDismiss = { backStack.removeLastOrNull() },
        onApply = { filters ->
            backStack.removeLastOrNull()
        },
    )
}
```

If no bottom-sheet strategy exists, implement one as a local reusable UI-layer utility rather than mounting sheet windows directly from many feature screens.

## Adaptive List-Detail Layouts

Use `androidx.compose.material3.adaptive:adaptive-navigation3` when a list/detail flow should display multiple panes on larger screens.

Generic shape:

```kotlin
val listDetailStrategy = rememberListDetailSceneStrategy<NavKey>()

NavDisplay(
    backStack = backStack,
    sceneStrategies = listOf(listDetailStrategy),
    entryProvider = entryProvider {
        entry<ProductRoute.List>(
            metadata = ListDetailSceneStrategy.listPane()
        ) {
            ProductListScreen(
                onProductClick = { id -> backStack.add(ProductRoute.Detail(id)) },
            )
        }

        entry<ProductRoute.Detail>(
            metadata = ListDetailSceneStrategy.detailPane()
        ) { route ->
            ProductDetailScreen(id = route.id)
        }
    },
)
```

Use list-detail only when both panes represent navigation destinations. For simple responsive rearrangement within one screen, use normal adaptive Compose layout instead.

## Custom Scenes

Implement a custom `SceneStrategy` when built-in strategies do not match the required layout:

```kotlin
class OverlayStrategy<T : Any> : SceneStrategy<T> {
    companion object {
        const val OverlayKey = "Overlay"
        fun overlay() = mapOf(OverlayKey to true)
    }

    @Composable
    override fun calculateScene(
        entries: List<NavEntry<T>>,
        onBack: (Int) -> Unit,
    ): Scene<T>? {
        val top = entries.lastOrNull() ?: return null
        if (!top.metadata.containsKey(OverlayKey)) return null

        return object : Scene<T> {
            override val key: Any = top.key
            override val entries: List<NavEntry<T>> = entries
            override val previousEntries: List<NavEntry<T>> = entries.dropLast(1)
            override val content: @Composable () -> Unit = {
                Box {
                    previousEntries.forEach { it.content.invoke(it.key) }
                    top.content.invoke(top.key)
                }
            }
        }
    }
}
```

The exact override receiver/signature can differ by Navigation 3 version. Check the installed `SceneStrategy` API before copying a custom strategy; the core rule is stable: inspect entries and metadata, return a `Scene` when the strategy applies, otherwise return `null`.

Keep custom strategies small and reusable. Test `calculateScene` behavior where possible.

## Metadata

Use metadata to let entries communicate display requirements to scenes and `NavDisplay`.

Prefer typed `NavMetadataKey` APIs available in current Navigation 3 versions:

```kotlin
object ScreenTitleKey : NavMetadataKey<String>

entry<ProductRoute.Detail>(
    metadata = { route ->
        metadata {
            put(ScreenTitleKey, "Product ${route.id}")
        }
    },
) {
    ProductDetailScreen()
}
```

Use metadata for display concerns such as pane role, transition override, dialog/sheet marker, title, or auth requirement. Do not use metadata as a hidden data channel for business objects.
