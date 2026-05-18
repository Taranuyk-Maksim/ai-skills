# Accessibility, Testing, and Review

## Table of Contents

1. Accessibility
2. Previews
3. UI tests
4. Screenshot tests
5. Review checklist

## Accessibility

Prefer Material/design-system components because they include many semantics by default.

Add semantics for custom UI:

```kotlin
Modifier.semantics {
    contentDescription = "Upload photo"
    role = Role.Button
    stateDescription = if (selected) "Selected" else "Not selected"
}
```

Use `contentDescription = null` for decorative images.

For complex rows, merge/clear semantics deliberately and expose custom actions when needed.

Check touch targets and text scaling. Do not hard-code layouts that break with larger font sizes.

## Previews

Add previews for reusable ui-kit components and important screen states.

Keep previews private unless project convention says otherwise:

```kotlin
@Preview
@Composable
private fun PrimaryActionButtonPreview() {
    PrimaryActionButton(text = "Continue", onClick = {})
}
```

Preview loading, empty, error, and long-text states for shared components.

## UI Tests

Test behavior through semantics:

```kotlin
composeTestRule
    .onNodeWithText("Continue")
    .assertIsDisplayed()
    .performClick()
```

Prefer semantic matchers over brittle hierarchy assumptions.

Use `Modifier.testTag` sparingly for nodes that have no stable semantic text/description.

## Screenshot Tests

Use the repository's screenshot tool if present. Capture reusable components in representative variants.

For ui-kit, screenshot tests are especially valuable because component changes affect many features.

## Review Checklist

- Existing ui-kit components were searched before creating new UI.
- Shared component lives in ui-kit/design-system, not a feature module.
- New shared component has preview/sample documentation.
- Public composable has `modifier`.
- Modifier is applied to the root exactly once.
- State is hoisted correctly.
- Reusable components do not take ViewModels.
- Lazy lists use keys and content types when appropriate.
- Accessibility semantics are preserved.
- Tests/previews cover important variants.
