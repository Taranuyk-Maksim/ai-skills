# Tool Integrations

## Table of Contents

1. When to use other skills
2. Navigation boundaries
3. DI boundaries
4. UI state boundaries
5. Integration modules

## When To Use Other Skills

Use this skill for module boundaries and clean architecture.

Use specialized skills only for concrete implementation details:

- `$navigation3`: route keys, entry providers, back stacks, multiple stacks, dialogs/sheets as navigation.
- `$metro-di`: dependency graphs, scopes, bindings, multibindings, ViewModel factories.
- `$android-mvi`: Compose route/screen split, ViewModel state, intents, effects, primitive UI state.

Do not paste all tool rules into a module design. Load the specialized skill only when the task reaches that tool.

## Navigation Boundaries

If a feature must be reachable from other modules:

```text
:feature:x:api
  XRoute or public navigation contract

:feature:x:impl
  entry builders
  screen/route composables
  internal navigation
```

Other features import `:feature:x:api`, never `:feature:x:impl`.

The app/composition module depends on impl modules to assemble entries.

Use `$navigation3` for exact route/entry code.

## DI Boundaries

DI connects contracts to implementations without making consumers depend on concrete modules.

Rules:

- API modules declare interfaces/contracts.
- Impl modules bind concrete implementations.
- Root/composition modules include or discover impl bindings.
- Feature consumers request API contracts.
- Do not put implementation bindings in API modules.

Use `$metro-di` for exact Metro annotations, graph extensions, scopes, and multibindings.

## UI State Boundaries

If a module contains Compose UI:

- Keep reusable UI composables stateless.
- Keep screen logic in ViewModel/state holder.
- Keep UI state primitive/display-ready.
- Do not expose ViewModels or UI state from API modules unless the API is explicitly a UI contract.

Use `$android-mvi` for exact state/intent/effect patterns.

## Integration Modules

Root/app/composition modules are allowed to know implementations because their role is assembly.

Feature modules should not use that exception. A feature implementation can depend on its own API, other feature APIs, domain/core contracts, and infrastructure APIs.

It should not depend on unrelated feature implementations.
