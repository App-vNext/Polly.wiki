# Asynchronous action execution

_For an overview of syntax and policies available, read first the readme: https://github.com/App-vNext/Polly#asynchronous-support-net-45-and-pcl-only.  This article describes the asynchronous operation of policies in detail._

_Asynchronous action execution is available for all platform targets._

## Async execution of actions through policies

In general, asynchronous policies execute actions in the same manner as synchronous policies.  The following are the differences:

### Async / await

In asynchronous execution, all delegates are `async` and run with `await`.

### Async synchronization context

As recommended for libraries offering an async API, by default, async continuations (when a method resumes from `await`) are not run on a captured synchronization context.  However, if you require the whole `.ExecuteAsync(…)` call to continue on the captured synchronization context, use the overloads taking a `bool continueOnCapturedContext`, setting this to `true`.

The usual reason for requiring this is with retry policies: if you require the retries to run on the same synchonization context as the first try, pass `true` for `continueOnCapturedContext`.

### Cancellation support

Using an `.ExecuteAsync(…)` (or similar) method taking a `CancellationToken` allows async action execution to be cancelled.  Cancellation can occur:

* _Before the delegate is actioned at all_:  In common with the Base Class Library implementation in `Task.Run(…)` and elsewhere, if the cancellation token is cancelled before execution begins, the delegate is not executed at all.
* _During delegate execution_:  The action delegates taken by the relevant `.ExecuteAsync(…)` overloads take a `CancellationToken` input parameter.  Using this input parameter, the `CancellationToken` passed in to `.ExecuteAsync(…)` call is in turn passed in to (and can control cancellation within) the action delegate.
* _During any wait between retries_.

All cancellation throws the usual `OperationCanceledException`.  
