# UI Patterns

## Table of Contents

1. Layout
2. Modifiers
3. Animation
4. Text and images
5. Gestures
6. Theming

## Layout

Use standard layout primitives first: `Box`, `Column`, `Row`, `LazyColumn`, `LazyVerticalGrid`, `ConstraintLayout` only when needed.

For custom layout:

```kotlin
@Composable
fun VerticalStack(
    modifier: Modifier = Modifier,
    content: @Composable () -> Unit,
) {
    Layout(modifier = modifier, content = content) { measurables, constraints ->
        val placeables = measurables.map { it.measure(constraints) }
        var y = 0
        layout(constraints.maxWidth, placeables.sumOf { it.height }) {
            placeables.forEach {
                it.placeRelative(0, y)
                y += it.height
            }
        }
    }
}
```

Use `placeRelative` for RTL support.

## Modifiers

Modifier order matters:

```kotlin
Modifier.padding(16.dp).background(Color.Red)
Modifier.background(Color.Red).padding(16.dp)
```

Use `Modifier.Node` for reusable custom modifiers rather than `composed {}`.

Use lambda overloads for animated layout/draw properties where available:

```kotlin
Modifier.graphicsLayer { alpha = animatedAlpha }
```

## Animation

Choose the smallest animation API:

- `animate*AsState` for one value.
- `AnimatedVisibility` for show/hide.
- `AnimatedContent` for swapping content.
- `updateTransition` for coordinated values.
- `rememberInfiniteTransition` for looping decorative animation.
- `animateContentSize` for automatic size changes.

Always provide animation labels for tooling.

In `AnimatedContent`, use the target parameter inside the content lambda.

## Text And Images

Use `AnnotatedString` and `LinkAnnotation` for styled/clickable text.

Decorative images use `contentDescription = null`. Informative images need a useful content description.

Give lazy-list images explicit size to avoid excessive measurement.

Prefer project image-loading utilities/components from ui-kit if they exist.

## Gestures

Use higher-level clickable/selectable/toggleable modifiers when possible because they include semantics and interaction behavior.

Use `pointerInput` for custom gestures only when higher-level APIs do not fit.

For draggable state, ensure the visual offset is applied; drag state alone does not move UI.

## Theming

Keep colors, typography, shapes, spacing, and component defaults in ui-kit/design system.

Feature code should not create one-off visual constants if a design token exists.

Use `staticCompositionLocalOf` for rarely changing design tokens and annotate immutable token containers truthfully.
