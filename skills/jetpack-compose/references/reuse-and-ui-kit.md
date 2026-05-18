# Reuse and UI Kit

## Table of Contents

1. Search first
2. Decide local versus shared
3. Where shared components live
4. Extending existing components
5. Documentation
6. Review checklist

## Search First

Before creating UI, inspect existing components:

```bash
rg "@Composable" ui-kit design-system core feature
rg "Button|TextField|Card|Sheet|Dialog|Scaffold|TopBar|Empty|Error|Loading" ui-kit design-system
rg "Preview|Showcase|Catalog|Sample|Component" ui-kit design-system
```

If the repository uses a different design-system module name, use that module instead of literal `ui-kit`.

## Decide Local Versus Shared

Keep a component feature-local when:

- It is only meaningful in one screen/feature.
- It embeds feature-specific business language.
- Reuse would make the API generic and unclear.

Move or create in `ui-kit` when:

- Two or more features need the same visual/interaction pattern.
- It is a design-system primitive or variant.
- It wraps a Material/Foundation component with project defaults.
- It standardizes accessibility, spacing, typography, loading, error, or empty-state behavior.

## Where Shared Components Live

Shared reusable UI belongs in `ui-kit` or the repository's design-system module.

Feature modules should consume ui-kit components. UI kit must not depend on feature routes, ViewModels, repositories, or feature-specific state.

Good:

```text
ui-kit/
  components/
    PrimaryActionButton.kt
    AppTextField.kt
    EmptyState.kt
    ConfirmationDialog.kt
```

Bad:

```text
feature/profile/
  components/AppButton.kt
feature/home/
  components/AppButton.kt
```

## Extending Existing Components

Prefer safe extension over duplication:

- Add a named variant: `Primary`, `Secondary`, `Danger`, `Compact`.
- Add a slot when caller content genuinely varies.
- Add a stable parameter only if the design system supports that variation.
- Avoid exposing raw low-level styling escape hatches everywhere, such as arbitrary colors, shapes, typography, or elevation, unless the component is intentionally low-level.

If a requested design needs a one-off visual exception, keep it local rather than weakening a shared component API.

## Documentation

When adding a shared component, also add discoverability:

- `@Preview` or sample usage near the component.
- KDoc for non-obvious variants or parameters.
- Entry in the project's component catalog/showcase/docs if one exists.
- Clear naming that appears in search results.

Minimum KDoc shape:

```kotlin
/**
 * Primary action button for the main action in a screen section.
 *
 * Use for one dominant action. Use [SecondaryActionButton] for supporting actions.
 */
@Composable
fun PrimaryActionButton(...)
```

## Review Checklist

- Was an existing component searched first?
- Is the new component genuinely reusable?
- Is it in `ui-kit` if shared?
- Does the API expose design intent rather than raw implementation details?
- Does it have preview/sample documentation?
- Does it preserve accessibility semantics?
- Are feature-specific dependencies absent from ui-kit?
