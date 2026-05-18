# Migration and Troubleshooting

## Table of Contents

1. Navigation 2 migration
2. Deep links
3. Returning results
4. Common failures
5. Testing checklist

## Navigation 2 Migration

Follow the official migration order:

1. Add Navigation 3 dependencies.
2. Update routes to implement `NavKey`.
3. Create state holder classes for navigation state.
4. Replace `NavController` usage with those state holders.
5. Move destinations from `NavHost`/`NavGraph` into `entryProvider`.
6. Replace `NavHost` with `NavDisplay`.
7. Remove Navigation 2 dependencies after the migration is complete.

Before migrating, verify these assumptions:

- The app uses Compose destinations. Navigation 3 is designed for Compose, not Fragment destination graphs.
- The app can move to strongly typed routes.
- Existing navigation behavior is covered by tests or can be smoke-tested manually.
- Bottom navigation or top-level routes are understood before changing the stack model.

Do not mix Navigation 2 and Navigation 3 in the same flow unless the user explicitly asks for an incremental bridge and accepts the added complexity.

## Deep Links

Navigation 3 leaves the back stack under app control. Handle incoming links by parsing external input into route keys and constructing the desired stack:

```kotlin
fun parseDeepLink(uri: Uri): AppRoute? {
    val segments = uri.pathSegments
    return when {
        segments.size == 2 && segments[0] == "product" ->
            AppRoute.ProductDetail(segments[1])
        else -> null
    }
}

fun stackForDeepLink(route: AppRoute): List<AppRoute> {
    return when (route) {
        is AppRoute.ProductDetail -> listOf(AppRoute.Home, AppRoute.ProductList, route)
        else -> listOf(route)
    }
}
```

Initialize or replace the stack in one place near app startup/link handling.

## Returning Results

Navigation 3 does not require a special result API. Use explicit state at the owner of both screens.

For persistent results:

```kotlin
class ResultStore {
    private val values = mutableStateMapOf<String, Any?>()

    inline fun <reified T : Any> set(value: T) {
        values[T::class.qualifiedName.orEmpty()] = value
    }

    inline fun <reified T : Any> consume(): T? {
        return values.remove(T::class.qualifiedName.orEmpty()) as? T
    }
}
```

For one-shot results, use a Flow/Channel owned by the flow state holder or ViewModel. Avoid passing callbacks inside route keys.

## Common Failures

### State Lost After Rotation or Process Death

Check:

- Back stack is created with `rememberNavBackStack`, not plain `remember`.
- Every stack key implements `NavKey`.
- Every stack key is `@Serializable`.
- Kotlin serialization plugin and core dependency are present.
- Entry decorators include saveable state holder when `rememberSaveable` state is used inside entries.

### ViewModel Not Cleared or Shared Too Broadly

Check:

- `lifecycle-viewmodel-navigation3` is added.
- `rememberViewModelStoreNavEntryDecorator()` is in `entryDecorators`.
- The `viewModel()` call happens inside the entry content that should own the ViewModel.
- Multiple back-stack tabs use separate decorated entries.

### Back At Root Shows Blank Screen

Do not blindly pop the last entry if the stack has one item:

```kotlin
onBack = {
    if (backStack.size > 1) backStack.removeLastOrNull()
    else onExitOrParentBack()
}
```

### Entry Not Found

The `entryProvider` DSL throws when no key entry matches. Add an `entry<KeyType>` for every reachable route type or ensure the right route family is used by the stack.

### Duplicate Navigation From Fast Taps

Wrap click handlers with lifecycle-aware guards such as `dropUnlessResumed` where available:

```kotlin
Button(onClick = dropUnlessResumed { backStack.add(Route.Next) }) {
    Text("Next")
}
```

### Feature Imports Another Feature's Internal Route

Move the cross-feature action to a callback and let the parent/app module choose the target route.

### Dialog or Sheet Breaks Back Behavior

Model the overlay as a route when it should participate in back behavior. Use dialog/sheet scene metadata instead of local boolean visibility when navigation history matters.

## Testing Checklist

Test the behavior the task changed:

- Route push/pop and root back in unit tests for state holders.
- UI click navigates to the expected entry.
- Process recreation restores the expected screen when using saveable stacks.
- ViewModel is retained while an entry remains and cleared when popped.
- Bottom navigation preserves off-screen tab state.
- Deep links construct the expected synthetic stack.
