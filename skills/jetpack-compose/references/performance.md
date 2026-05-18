# Performance

## Table of Contents

1. Rendering phases
2. Defer state reads
3. Stability
4. Lazy lists
5. derivedStateOf and snapshotFlow
6. Profiling

## Rendering Phases

Compose works in phases: composition, layout, drawing.

Read frequently changing state in the latest phase possible:

```kotlin
// Layout read
Modifier.offset { IntOffset(xProvider(), 0) }

// Draw read
Modifier.graphicsLayer { alpha = alphaProvider() }
```

Avoid reading scroll/animation state high in the tree if only a child needs it.

## Defer State Reads

```kotlin
@Composable
fun Header(offsetProvider: () -> Int) {
    Box(Modifier.offset { IntOffset(0, offsetProvider()) })
}
```

Passing a lambda can defer the state read to layout/draw and reduce recomposition scope.

## Stability

Stable parameters enable skipping. Prefer immutable UI state with stable fields.

Watch for:

- standard `List`, `Set`, `Map` parameters;
- mutable `var` properties;
- third-party types not known to Compose compiler;
- unstable classes in hot list items.

Use immutable collections or stable UI wrappers when needed. Do not annotate with `@Immutable` unless the contract is true.

Strong skipping helps but does not remove the need for clear state contracts and stable hot-path APIs.

## Lazy Lists

Always provide keys:

```kotlin
LazyColumn {
    items(
        items = rows,
        key = { it.id },
        contentType = { it.type },
    ) { row ->
        RowItem(row)
    }
}
```

Use `contentType` for heterogeneous rows.

Avoid:

- nesting same-direction scrollables;
- image/list items without explicit size;
- sorting/filtering inside `items(...)` on every recomposition;
- passing unstable heavy models into hot row composables.

## derivedStateOf And snapshotFlow

Use `derivedStateOf` only when input changes more often than the derived result:

```kotlin
val showTopButton by remember {
    derivedStateOf { listState.firstVisibleItemIndex > 0 }
}
```

Use `snapshotFlow` to bridge Compose state to Flow/coroutines:

```kotlin
LaunchedEffect(listState) {
    snapshotFlow { listState.firstVisibleItemIndex }
        .distinctUntilChanged()
        .collect { index -> analytics.logScroll(index) }
}
```

## Profiling

Optimize after identifying a problem.

Useful tools:

- Layout Inspector recomposition/skip counts.
- Compose compiler reports for skippability/stability.
- System tracing/Perfetto.
- Macrobenchmark for scroll/startup/frame timing.
- Baseline Profiles for startup and hot paths.

Profile release builds when possible; debug builds add overhead.
