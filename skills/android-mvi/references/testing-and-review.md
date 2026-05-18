# Testing and Review

## Table of Contents

1. ViewModel tests
2. Mapper tests
3. Compose tests and previews
4. Review checklist

## ViewModel Tests

Test intent-to-state and intent-to-effect behavior:

```kotlin
@Test
fun amountChanged_updatesSubmitEnabled() = runTest {
    val viewModel = CheckoutViewModel(fakeSubmitPayment)

    viewModel.onIntent(CheckoutIntent.AmountChanged("10"))

    assertEquals("10", viewModel.state.value.amountText)
    assertFalse(viewModel.state.value.isSubmitEnabled)
}
```

For async work, use coroutine test dispatchers and fake use cases/repositories. Assert loading, success, error, and cancellation behavior.

## Mapper Tests

Test domain-to-UI mapping separately when it contains rules:

```kotlin
@Test
fun verifiedUser_mapsToVerifiedBadge() {
    val state = user.toUiState()

    assertTrue(state.isVerified)
    assertEquals("Jane Doe", state.fullName)
}
```

Mapper tests are cheap and prevent logic from drifting back into composables.

## Compose Tests And Previews

Stateless screens should be previewable without ViewModel:

```kotlin
@Preview
@Composable
private fun LoginScreenPreview() {
    LoginScreen(
        state = LoginState(
            email = "demo@example.com",
            isSubmitEnabled = true,
        ),
        onIntent = {},
    )
}
```

Compose tests should verify rendering and callback dispatch, not business rules:

```kotlin
composeTestRule.onNodeWithText("Submit").performClick()
assertEquals(LoginIntent.SubmitClicked, recordedIntent)
```

## Review Checklist

Lead reviews with these checks:

- Is every business/data operation outside composables?
- Does the route collect `StateFlow` with `collectAsStateWithLifecycle()` on Android?
- Does the route collect `SharedFlow` effects with the shared `collectWithLifecycle` extension?
- Does the screen composable receive state and callbacks rather than a ViewModel?
- Is `State` immutable, display-ready, and primitive-focused?
- Are domain models mapped before reaching Compose?
- Are one-off navigation/snackbar requests represented as effects or explicit callbacks?
- Are UI-only objects absent from ViewModel and `State`?
- Are validation and derived flags tested in ViewModel tests?
- Are previews simple because `Screen` is stateless?
- Did the change preserve existing architecture conventions where they are stricter than this skill?
