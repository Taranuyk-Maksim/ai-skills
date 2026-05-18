---
name: jetpack-compose
description: "Jetpack Compose UI engineering for creating, reviewing, and optimizing Compose screens and reusable components. Use when working with @Composable APIs, component reuse, ui-kit/design-system components, state hoisting, modifiers, side effects, recomposition, stability, LazyColumn/LazyGrid, animations, accessibility, previews, UI tests, or Compose performance. Prefer reusing existing ui-kit components before generating new UI components, and document new shared components for later reuse."
---

# Jetpack Compose

Use this skill to build correct, reusable, performant Jetpack Compose UI.

Default posture: reuse first. Before creating a new component, search the project for existing ui-kit/design-system components and feature-local components. Add reusable components to the `ui-kit` module, not to random feature modules, and document them so future work can discover them.

## Load Only What The Task Needs

- Creating or updating reusable components and ui-kit docs: read `references/reuse-and-ui-kit.md`.
- Designing composable APIs, parameters, modifiers, slots, and naming: read `references/component-api.md`.
- Working with state, ViewModels, side effects, and UDF: read `references/state-and-effects.md`.
- Fixing recomposition, lazy list, stability, or performance issues: read `references/performance.md`.
- Working with layout, modifiers, animation, gestures, text, images, or theming: read `references/ui-patterns.md`.
- Adding semantics, previews, UI tests, screenshot tests, or review checks: read `references/accessibility-testing-review.md`.
- Fixing common mistakes: read `references/anti-patterns.md`.

Related skills:

- Use `$android-mvi` when screen logic must move from Compose into ViewModel/state holder.
- Use `$navigation3` when Compose work involves navigation routes, back stacks, scenes, or entry providers.
- Use `$modular-architecture` when adding shared components requires module/API boundary decisions.

## Reuse-First Workflow

1. Search before creating:
   - component names: `rg "fun .*Button|fun .*Card|fun .*Sheet|@Composable" ui-kit feature`
   - existing design-system wrappers: `rg "Button|TextField|Scaffold|Dialog|Sheet|Card|Chip" ui-kit`
   - previews/docs: `rg "Preview|Component|Catalog|Showcase|README|docs" ui-kit`
2. If an existing component fits, reuse it.
3. If an existing component almost fits, prefer adding a safe variant or slot to the ui-kit component instead of duplicating it.
4. If the component is feature-specific, keep it local and private.
5. If the component is reusable across features, place it in `ui-kit` or the repository's design-system module.
6. Document any new shared component: purpose, variants, parameters, preview/sample, and when not to use it.

## Core Rules

- Public composables accept `modifier: Modifier = Modifier` and apply it to the root element.
- Required parameters come before `modifier`; optional parameters come after; trailing composable lambdas come last.
- Never pass a ViewModel into reusable composables. Pass state and callbacks.
- Hoist state to the lowest common owner. Business/screen state belongs in ViewModel/state holder; element state can stay in Compose.
- Avoid business logic, repository calls, filtering/sorting, formatting decisions, and navigation decisions inside stateless UI.
- Do not write to state during composition.
- Use `remember` with keys whenever cached values depend on inputs.
- Use `rememberSaveable` only for UI state that must survive activity/process recreation and can be saved.
- Use official side-effect APIs deliberately: `LaunchedEffect`, `DisposableEffect`, `SideEffect`, `produceState`, `rememberUpdatedState`, and `rememberCoroutineScope`.
- For lazy lists/grids, provide stable `key`; add `contentType` for heterogeneous content.
- Keep accessibility semantics and testability in component APIs.

## Standard Screen Shape

```kotlin
@Composable
fun ProfileRoute(
    viewModel: ProfileViewModel = viewModel(),
    onNavigateBack: () -> Unit,
) {
    val state by viewModel.state.collectAsStateWithLifecycle()

    ProfileScreen(
        state = state,
        onIntent = viewModel::onIntent,
        onNavigateBack = onNavigateBack,
    )
}

@Composable
fun ProfileScreen(
    state: ProfileState,
    onIntent: (ProfileIntent) -> Unit,
    onNavigateBack: () -> Unit,
    modifier: Modifier = Modifier,
) {
    // Render only. No business logic.
}
```

## Standard Component Shape

```kotlin
@Composable
fun AppPrimaryButton(
    text: String,
    onClick: () -> Unit,
    modifier: Modifier = Modifier,
    enabled: Boolean = true,
) {
    Button(
        onClick = onClick,
        enabled = enabled,
        modifier = modifier,
    ) {
        Text(text)
    }
}
```

For ui-kit components, prefer semantic, design-system names over raw wrappers. Example: `PrimaryActionButton`, `AmountTextField`, `EmptyState`, `ConfirmationDialog`.

## Sources

- Compose state and state hoisting: https://developer.android.com/develop/ui/compose/state
- Where to hoist state: https://developer.android.com/develop/ui/compose/state-hoisting
- Side effects: https://developer.android.com/develop/ui/compose/side-effects
- Performance best practices: https://developer.android.com/develop/ui/compose/performance/bestpractices
- Stability and strong skipping: https://developer.android.com/develop/ui/compose/performance/stability
- Component API guidelines: https://android.googlesource.com/platform/frameworks/support/+/androidx-main/compose/docs/compose-component-api-guidelines.md
- Accessibility: https://developer.android.com/develop/ui/compose/accessibility
- Testing: https://developer.android.com/develop/ui/compose/testing
