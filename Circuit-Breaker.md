# Circuit Breaker

_For basic circuit-breaker syntax and background to the concept, read first https://github.com/App-vNext/Polly#circuit-breaker and circuit-breaker articles linked at the foot of that section.  This article describes the operation of the circuit-breaker in detail._

_Note also that this page describes the original Polly CircuitBreaker.  An AdvancedCircuitBreaker is now also available, as described in the wiki [here](https://github.com/App-vNext/Polly/wiki/Advanced-Circuit-Breaker)._

```csharp
CircuitBreakerPolicy breaker = Policy
  .Handle<HttpException>()
  .CircuitBreaker(2, TimeSpan.FromMinutes(1));
```

The above example will create a circuit-breaker which would break after two exceptions of the handled type (`HttpException`) are thrown by actions executed through the policy.  The circuit would remain broken for 1 minute.  

## How the Polly CircuitBreaker works 

Consider `.CircuitBreaker(int, TimeSpan)`.  

The circuit initially starts closed.  

The circuit will break after N _consecutive_ actions executed through the policy have thrown a handled exception, where N is the `int` number of exceptions the policy was configured with.   (If fewer than N _consecutive_ handled exceptions are thrown before the next success, the consecutive-failure counter returns to zero again on that next success.)

For the Nth (consecutive) action through the policy throwing a handled exception, the circuit will transition to open, but the original exception will still be thrown.  

For the given timespan thereafter, any action executed through the policy will be blocked (not executed); instead, the call will fail fast with a `BrokenCircuitException`.  This `BrokenCircuitException` contains the last exception (the one which caused the circuit to break) as the `InnerException`.

At the first action executed after the timespan, the circuit will transition to the half-open state.  The action delegate passed to the `.Execute(...)` (or similar) call will be attempted.  If this call throws a handled exception, the circuit transitions immediately back to open, and remains open again for the configured timespan.  If the call throws no exception, the circuit transitions back to closed.

All exceptions thrown by actions executed through the policy (both handled exceptions and unhandled exceptions) are rethrown.  The circuit-breaker _measures_ handled exceptions thrown by actions, in order to determine breaking action, but (unlike retry) does not absorb them.  Consider using circuit-breaker nested within a retry policy (or vice versa), for a powerful combination.

Unhandled exceptions thrown by an action governed by a circuit-breaker are rethrown, and have no effect on the metrics governing circuit state.

### Thread-safety and locking

As the circuit-breaker must track failures _across_ multiple calls to `.Execute(...)`, it must maintain state across calls.  For thread-safety it therefore uses locking.  Locks are held while the circuit-breaker reads or recalculates state, but not while the action delegate is executing.

The internal operation of the policy is thread-safe, but this does not magically make delegates you execute through the policy thread-safe: if the delegates you execute through the policy are not thread-safe, they remain not thread-safe!

## Circuit state (for health reporting) (Polly v4.0)

```csharp
CircuitState state = breaker.CircuitState;

/*
CircuitState.Closed
CircuitState.Open
CircuitState.HalfOpen
CircuitState.Isolated
*/
```

**Closed**: The circuit is operating normally and accepting calls.

**Open**: The automated circuit-breaker has broken the circuit (ie due to exceeding the configured threshold).

**HalfOpen**: Prior to executing the first action requested after an automated break timespan has expired.

**Isolated**: The circuit has been manually broken (see below).

_Note_: It is _not_ suggested to the query the circuit state as a basis for deciding whether to place an action.  Code such as this:

```csharp
if (breaker.State != breakerState.Open && breaker.State != breakerState.Isolated)
{
  breaker.Execute(...) // place call
}
```

is not recommended.  First, it is redundant: it is sufficient to place the call `breaker.Execute(...)`, and the breaker will decide whether the action can be executed.  Second, in a multi-threaded environment, the breaker state could in any case change between evaluating the if condition and executing the action.

## Manual control  (Polly v4.0)

```csharp
breaker.Isolate();
```

will place the circuit in to a manually open state.  This can be used, for example, to isolate a downstream system known to be struggling, or to take it offline for maintenance.  

Any action executed through the policy in this state will be blocked (not executed); instead, the call will fail fast with an `IsolatedCircuitException`.  This `IsolatedCircuitException` extends `BrokenCircuitException` but does not contain any  `InnerException`.

The circuit remains in the isolated state until a call to:

```csharp
breaker.Reset();
```

## Delegates on transitions of circuit state  (Polly v4.0)

The circuit-breaker can be configured with delegates on transition of circuit state (for example for logging, or other purposes).

`onBreak`: The delegate is executed immediately after the circuit transitions automatically to open.  Parameters passed include the exception causing the break, duration of break, and (where relevant) context.  

The delegate is also executed if `.Isolate()` is called.  In this instance, the duration of break will be `TimeSpan.MaxValue`; the `Exception` value passed is indeterminate.

`onHalfOpen`: The delegate is executed immediately after the circuit transitions to half-open.  _Note_: the delegate does not execute automatically after the automated break timespan has expired.  It executes when state is next queried - for example, at the next attempt to execute an action, or when the state is next queried manually.

`onReset`: The delegate is executed immediately after the circuit transitions automatically to closed, after a successful call placed through the half-open state.  

The delegate is also executed if a manual call to `.Reset()` is made.

_Note_: All state-transition delegates are executed within the lock held by the circuit-breaker during transitions of state.
Without this, in a multi-threaded environment, the state-change represented by the delegate could fail to hold (it could be superseded by other events while the delegate is executing).  For this reason, you should avoid long-running/potentially-blocking operations within a state-transition delegate.
