The roadmap indicates currently envisaged or candidate development directions for Polly.

_Community feedback on features you would like, or priorities, is welcome._

Comment on overall direction, new features, prioritisation requests under the [roadmap placeholder issue](https://github.com/App-vNext/Polly/issues/90).  

If you're interested in following and contributing to the development direction of Polly, join our [public Slack channel](http://www.pollytalk.org/) for real-time discussion of ideas. 

# Medium priority

_may be under active development_


## Rate-limit Policy

A policy to limit the number of calls placed through the policy per timespan.  Useful when calling a third-party system which imposes a rate-limit on its API, provided that rate-limit is known.  Perhaps taking a similar approach (with refinements) to something like [Jack Leitch's RateGate](http://www.jackleitch.net/2010/10/better-rate-limiting-with-dot-net/).

Compare [`BulkheadPolicy`](Bulkhead).  While `BulkheadPolicy` is a parallelism-throttle, `RateLimitPolicy` would be a serial throttle.

_Note_: A rate-limiting design of the [RateGate](http://www.jackleitch.net/2010/10/better-rate-limiting-with-dot-net/) kind, which 'holds back' already-executing hot `Task`s or threads until it is their time/turn to proceed, is intrinsically vulnerable to memory bulges (all those waiting executions have to be held in memory) in high-volume scenarios where fresh requests consistently outstrip the permitted rate.  Two possibilities to deal with this are co-operative demand control (aka [back-pressure](http://getakka.net/docs/streams/basics#back-pressure-explained)) and [load-shedding](https://en.wikipedia.org/wiki/Load_Shedding).  

In high-volume scenarios where you have control over the producers, co-operative demand control by back-pressure is recommended; [Akka streams](http://getakka.net/) is a mature solution for this.

For those whose scenario is amenable to Rx, there may be the option of in-built operators such as throttle, buffer, sample and window.

A `RateLimitPolicy` in Polly could still be useful, particularly if we can provide options for configurable load-limits/load-shedding.  Possibilities include: 

+ a configurable upper-bound on the number of executions (across all threads) that are allowed to queue. (This would have nice symmetry with the queue on `BulkheadPolicy`.)
+ shedding actions which have been queuing longer than a configurable `TimeSpan` (which `TimeoutPolicy` already provides).  

Discussion in our Slack channel [around here](https://pollytalk.slack.com/archives/C2EASUABD/p1489419182998068) also drew out the difference between being the _rate-abiding_ or _rate-imposing_ party.  Being the rate-imposing party sounds as simple as rejecting excess calls immediately rather than allowing them to queue. 

_See also important alternative below re RetryAfter_

### Honouring RetryAfter as an alternative to Rate-Limit Policy

Many Azure APIs impose a rate-limit on usage dependent on the pricing tier, eg CosmosDB, and many of the cognitive services.  

If you are seeking a Rate-Limit policy in connection with these, be sure to explore the alternative of [Retry policies honouring a 429 RetryAfter response code](https://github.com/App-vNext/Polly/issues/414).  CosmosDB and many cognitive services APIs return 429 responses indicating when a request may be retried.  Polly [already offers WaitAndRetry overloads which can calculate the duration to wait based on the returned result (ie the Retry-After header in this case)](https://github.com/App-vNext/Polly/blob/9c133b6303ca70d2879fddf16fb201c209eb6fd2/src/Polly.Shared/Retry/RetryTResultSyntaxAsync.cs#L615).

## Refresh syntax

The number of overloads available to configure policies and execute actions can cause confusion.  

A mitigation could be splitting up the fluent syntax of step 2, policy configuration.  Currently the mandatory parameters of policy configuration (eg how many retries to make) and optional delegate hooks (eg `OnRetry`) are configured in the same overload.  Separating out the optional delegate hooks into postfix methods as below would both reduce the overall number of overloads, and simplify overloads.

```csharp
// Syntax under consideration
Policy
  .Handle<HttpRequestException>()
  .Retry(3, i => TimeSpan.FromSeconds(Math.Pow(2,i)))
  .OnRetry(ex, timespan => ...)
  .Execute(...);
```

Other alternative syntax changes are possible, including the `Action<IPolicyConfiguration>` style; and `IOptions<PolicyOptions>` style.

Whatever syntax reconfiguration could be chosen, policies should probably remain immutable once used.

# Lower priority at present

_awaiting/seeking development resource, or evaluating importance_

## Consider moving handle-predicates to instance/interface-configuration style

The existing static `Policy.Handle<FooException>(...)` syntax returning concrete-class `PolicyBuilder` could be replaced with an instance-based style:

    new PolicyBuilder()
        .Handle<FooException>()

returning an `IPolicyBuilder` interface.

The primary benefit would be easier unit-testing of policy building, as `IPolicyBuilder` can be mocked. The main use case is where handle-clauses (ie the exception types) or other aspects of policies are driven from external configuration.  Unit-testing styles without mocking are possible, but more indirect.

Intellectually, this would be a good place for Polly to end up.  Challenges are:

+ The new syntax would be a major breaking change.  Weigh benefits against disruption to wider userbase.
+ Using an `IPolicyBuilder` probably [means the builder syntax would have to expose properties/methods which aren't part of a valid policy-building path](https://github.com/App-vNext/Polly/issues/685#issuecomment-531419796).
+ ASPNET Core HttpClientFactory [depends on concrete `PolicyBuilder`](https://github.com/aspnet/Extensions/blob/17b28e83aa85612289e00fa250ec4647cf26bba5/src/HttpClientFactory/Polly/src/DependencyInjection/PollyHttpClientBuilderExtensions.cs#L187-L236).
  - A change by Polly to `IPolicyBuilder` would have to be co-ordinated with a major release of ASPNET Core.
  - It would not be possible to use the newer Polly (with `IPolicyBuilder`) with older versions of ASPNET Core.  This would effectively lock the Polly version (cannot access any future releases) for projects using HttpClientFactory but not built on the newer version of ASPNET Core. 

## Ability to execute delegates taking strongly-typed input parameters

This proposes execute overloads giving the ability to execute delegates taking input parameters, without using closures, as discussed in [#271](https://github.com/App-vNext/Polly/issues/271#issuecomment-315565304): 

```csharp
TResult Policy.ExecuteAsync<T1, TResult>(Func<T1, Context, CancellationToken, Task<TResult>> action, T1 input1, Context context, CancellationToken cancellationToken, bool continueOnCapturedContext)
```

# Inactive

_not currently in line for active development_ (usually due to unavailable developer resource)

## Emit events, aggregate metrics to dashboards

_Old-ish proposal:_ [PROPOSAL--Polly-eventing-and-metrics-architecture](DISCUSSION-PROPOSAL--Polly-eventing-and-metrics-architecture)

_Slack channel:_ [Metrics slack channel](https://pollytalk.slack.com/messages/C75LUUM4L)

_Github discussion: [#326](https://github.com/App-vNext/Polly/issues/326)_

With the number of resilience strategies now available from Polly v5, emitting Policy events/statistics could be valuable.

Timings to completion/failure of Policy executions is now available via [Polly.Contrib.TimingPolicy](https://github.com/Polly-Contrib/Polly.Contrib.TimingPolicy).

## Circuit-breaker customisation

Some user requests concern refining circuit-breaker behaviour:

+ refining the transition out of half-open state [#239](https://github.com/App-vNext/Polly/issues/239); [#254](https://github.com/App-vNext/Polly/issues/254)

We could add a `CustomCircuitBreaker(ICircuitController myCustomController)` to open up circuit-breaker customisation.

# Getting involved!

Comment on this roadmap [here](https://github.com/App-vNext/Polly/issues/90)

Expressions of interest in developing any of the above functionality welcome! (for major features, contact the Polly team first to avoid duplication of effort).  Some issues are also marked as 'up-for-grabs' at any time, in the [Issues](https://github.com/App-vNext/Polly/issues) list.  See also the [notes for contributors](https://github.com/App-vNext/Polly/wiki)!  

# Status

The roadmap is published for transparency and to solicit community input, but is by its nature indicative and subject to change: proposed features may be more difficult to implement than envisaged, or may be down-prioritised as we continue to seek the balance for the library between power and simplicity.

# Features delivered from previous Roadmaps

_September 2019_: New jitter formula (via Polly.Contrib.WaitAndRetry)

_September 2019_: Distributed Circuit Breaker (via Polly.Contrib.AzureFunctions.CircuitBreaker)

_February 2019_: Clarified sync/async policy separation.  Added Source Link support.

_February 2019_: custom policies.  Polly.Contrib.  

_April 2018_: [integration to IHttpClientFactory](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/http-requests?view=aspnetcore-2.1#use-polly-based-handlers) for ASPNET Core 2.1

_February 2018_: dynamic reconfiguration during running

_November 2017_: numerous small enhancements including durations to wait in wait and retry, based on error response.

_October 2017_: CachePolicy (thanks to [@seanfarrow](https://github.com/SeanFarrow) for much contribution to the thinking).

_June 2017_: PolicyRegistry (thanks to [@ankitbko](https://github.com/ankitbko)); interfaces.

_May 2017_: Share rich information between execution and control delegates ([blog](http://www.thepollyproject.org/2017/05/04/putting-the-context-into-polly/))

_February 2017_: NoOp Policy (thanks to [@lakario](https://github.com/lakario))

_December 2016_:  Polly v5.0.3 RTM:
+ Full .NET Standard 1.0 compatibility 
+ Bulkhead policy
+ Timeout policy (including walking away from executions with no in-built timeout)
+ Fallback policy
+ PolicyWrap, 
+ PolicyKeys and ContextData
+ Rationalised .NET40 async support

_October 2016_: Polly v5.0-alpha, with four new policies: Bulkhead, Timeout, Fallback, and PolicyWrap

_July 2016_: .NET Core 1.0 RTM support; .NET Standard 1.0 support

_June 2016_: Policies to handle return values

_June 2016_: Polly.Net40Async

_April 2016_: Advanced Circuit Breaker

_Mar 2016:_ Full ContextualPolicy support

_Feb 2016:_ Manual control and public state for circuit breaker, for health/performance monitoring

_Jan 2016:_ Full async support.