[Polly v7](https://www.nuget.org/packages/Polly/7.0.0) contains the following breaking changes over v6.

| Change | Summary rationale | 
| --- | --- | 
| Clarify the separation of synchronous and asynchronous policies in Polly | Remove ugly runtime exception;<br/>replace with compile-time validation | 

No deprecations with `[Obsolete]` attributes were published for these changes, because the removed behaviours were runtime exceptions (not valid functionality) in any case.

## Clarify the separation of synchronous and asynchronous policies

#### What changed?

To Polly v6, it was possibly to call a synchronous `.Execute()` method on a concrete class of an asynchronously-configured policy (eg `.RetryAsync()`) - and vice versa - resulting in a _runtime_ exception.

Polly v6 had already reduced the impact of this legacy behaviour by introducing [execution interfaces](https://github.com/App-vNext/Polly/wiki/Polly-and-interfaces#the-execution-interfaces) limiting the execution overloads to those appropriate for the policy type (sync for sync policies; async for async policies).  _You will see no change in behaviour if you have already been referencing policies via the policy execution interfaces_:

    IAsyncPolicy retryPolicy = Policy.Handle<Exception>().RetryAsync();

Polly v7 gives async policies their own concrete base classes. These entirely eliminate the possibility of calling async execute overloads on sync policies (and vice versa).  There are no changes for policies for synchronous executions.

| Configuration overload | Created, Polly to v6 | Creates, from Polly v7 | 
| --- | --- | --- | 
| `.Retry()`| `RetryPolicy : Policy : ISyncPolicy` | `RetryPolicy : Policy : ISyncPolicy` |
| `.Retry<TResult>()`  | `RetryPolicy<TResult> : Policy<TResult> : ISyncPolicy<TResult>` | `RetryPolicy<TResult> : Policy<TResult> : ISyncPolicy<TResult>` |
| `.RetryAsync()`  | `RetryPolicy : Policy : IAsyncPolicy` | `AsyncRetryPolicy : AsyncPolicy : IAsyncPolicy` |
| `.RetryAsync<TResult>()`  | `RetryPolicy<TResult> : Policy<TResult> : IAsyncPolicy<TResult>` | `AsyncRetryPolicy<TResult> : AsyncPolicy<TResult> : IAsyncPolicy<TResult>` |

`Retry` is an example of the pattern, which applies to all policy types.

#### Why?

The change replaces a runtime exception with compile-time validation.


#### How to upgrade to v7

_If you are already you are already referencing policies via the policy [execution interfaces](https://github.com/App-vNext/Polly/wiki/Polly-and-interfaces#the-execution-interfaces), no changes will be necessary._

_There are no changes for synchronous policies._

##### If referencing async, non-generic policies via concrete base types

Code referencing a configured async policy via the v6 concrete base type will cause a compilation error in v7:

    Policy retryPolicy = Policy.Handle<Exception>().RetryAsync(); // intentional compile-time error from v7

Replace the policy type either with the new, concrete async base type:

    AsyncPolicy retryPolicy = Policy.Handle<Exception>().RetryAsync();

or the relevant execution interface:

    IAsyncPolicy retryPolicy = Policy.Handle<Exception>().RetryAsync();

or `var`:

    var retryPolicy = Policy.Handle<Exception>().RetryAsync();

##### If referencing async, generic policies via concrete base types

Similarly for generic policies, replace:

    Policy<HttpResponseMessage> retryPolicy = Policy.HandleResult<HttpResponseMessage>(r => /* some predicate on HttpResponseMessage */).RetryAsync(); // intentional compile-time error from v7

with:

    AsyncPolicy<HttpResponseMessage> retryPolicy = Policy.HandleResult<HttpResponseMessage>(r => /* etc */).RetryAsync();

or:

    IAsyncPolicy<HttpResponseMessage> retryPolicy = Policy.HandleResult<HttpResponseMessage>(r => /* etc */).RetryAsync();

or:

    var retryPolicy = Policy.HandleResult<HttpResponseMessage>(r => /* etc */).RetryAsync();
