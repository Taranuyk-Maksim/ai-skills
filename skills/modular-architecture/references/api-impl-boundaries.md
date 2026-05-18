# API/Impl Boundaries

## Table of Contents

1. Purpose
2. API contents
3. Impl contents
4. Dependency inversion
5. Public ABI
6. Examples
7. Leak checks

## Purpose

Use an API module to expose stable contracts and an implementation module to hide concrete behavior.

This enables consumers depending on contracts, alternate implementations, smaller compile surfaces, easier testing, and implementation churn without recompiling consumers.

## API Contents

Allowed in API:

- small public interfaces;
- route/navigation keys;
- public value types and IDs;
- public request/result/error models when part of the contract;
- extension-point interfaces;
- qualifier annotations when needed by consumers.

Keep APIs boring, stable, and minimal.

```kotlin
interface PaymentRepository {
    fun observeBalance(accountId: AccountId): Flow<Balance>
    suspend fun submitPayment(request: PaymentRequest): PaymentResult
}

@JvmInline
value class AccountId(val value: String)

data class Balance(
    val amountMinor: Long,
    val currencyCode: String,
)
```

## Impl Contents

Allowed in impl:

- concrete classes;
- framework/SDK clients;
- DTOs and database entities;
- mappers;
- screens/state holders;
- DI bindings/graphs;
- navigation entry providers;
- resources;
- internal use cases.

```kotlin
internal class RealPaymentRepository(
    private val api: PaymentApi,
    private val mapper: PaymentMapper,
) : PaymentRepository
```

## Dependency Inversion

Consumers depend on abstraction:

```text
:feature:checkout
  -> :feature:payments:api

:feature:payments:impl
  -> :feature:payments:api

:app
  -> :feature:payments:impl
  -> :feature:checkout
```

The root/composition module connects abstractions to implementations through DI, factories, build variants, or manual composition.

## Public ABI

Anything in public signatures becomes part of the API boundary:

- public supertypes;
- public function parameters/returns/generic arguments;
- public properties;
- public annotations;
- route types;
- public sealed subclasses.

If a type appears in public ABI, the module must expose the dependency with Gradle `api(...)`.

If a type is used only in method bodies or internal classes, keep the dependency as `implementation(...)`.

## Examples

Route API:

```kotlin
@Serializable
sealed interface CheckoutRoute : NavKey {
    @Serializable data object Cart : CheckoutRoute
    @Serializable data class Payment(val cartId: String) : CheckoutRoute
}
```

Bad route API:

```kotlin
@Serializable
data class PaymentRoute(
    val dto: PaymentResponseDto,
    val uiState: PaymentState,
) : NavKey
```

The bad route leaks transport and UI implementation details. Pass stable IDs and let the destination load data.

## Leak Checks

Before publishing an API:

- Can every public type be explained as domain/product contract?
- Can a primitive ID or value type replace a concrete object?
- Does this type force consumers to depend on a framework/SDK?
- Would a change to database/network/UI internals recompile consumers?
- Is this truly needed by another module?

Search examples:

```bash
rg "Dto|Response|Request|Entity|Mapper|Screen|ViewModel" path/to/api
rg "compose|ui\\.|resources|generated" path/to/api
rg "impl" path/to/api
```
