The roadmap indicates currently envisaged or candidate development directions for Polly.

_Community feedback on features you would like, or priorities, is welcome._

Comment on overall direction, new features, prioritisation requests under the [roadmap placeholder issue](https://github.com/App-vNext/Polly/issues/90).  

If you're interested in following and contributing to the development direction of Polly, join our [public Slack channel](http://www.pollytalk.org/) for real-time discussion of ideas. 

# High Priority

_may be under active development, may be found in an upcoming release_

## Emit events, aggregate metrics to dashboards

**In dev now for v7.x**

_New fuller proposal:_ [PROPOSAL--Polly-eventing-and-metrics-architecture](DISCUSSION-PROPOSAL--Polly-eventing-and-metrics-architecture)

_Slack channel:_ [Metrics slack channel](https://pollytalk.slack.com/messages/C75LUUM4L)

_Github discussion: [#326](https://github.com/App-vNext/Polly/issues/326)_

With the number of resilience strategies now available in Polly v5, emitting Policy events/statistics, and timings to completion/failure of Policy executions, could be valuable.

The planned architecture envisages three layers:

+ raise raw events from policies
+ aggregate those events with **Rx** or another strategy, to form relevant metrics/stats
+ transform those metrics to the format required by any particular dashboard.

The layered architecture is intended to allow users to push metrics to any dashboard (eg AppInsights; Influx; Prometheus), including users writing their own plugins for custom dashboards if desired.

_prototyping started, discussion transitioning to development_


# Medium priority

_next after high-priority items_

## Ability to execute delegates taking strongly-typed input parameters

This proposes execute overloads giving the ability to execute delegates taking input parameters, without using closures, as discussed in [#271](https://github.com/App-vNext/Polly/issues/271#issuecomment-315565304): 

```csharp
TResult Policy.ExecuteAsync<T1, TResult>(Func<T1, Context, CancellationToken, Task<TResult>> action, T1 input1, Context context, CancellationToken cancellationToken, bool continueOnCapturedContext)
```

Polly v7.0 plans to deliver this.

## Circuit-breaker customisation

Several user requests concern refining circuit-breaker behaviour:

+ refining the transition out of half-open state [#239](https://github.com/App-vNext/Polly/issues/239); [#254](https://github.com/App-vNext/Polly/issues/254)
+ distributed circuit breaker [#287](https://github.com/App-vNext/Polly/issues/287)

Polly v7.0 proposes adding a `CustomCircuitBreaker(ICircuitController myCustomController)` to open up circuit-breaker customisation.

# Lower priority at present

_awaiting/seeking development resource, or evaluating importance_

## Refresh syntax to reduce the number of overloads

The number of overloads available to configure policies and execute actions can cause confusion.  

A possible mitigation could be splitting up the fluent syntax of step 2, policy configuration.  Currently the mandatory parameters of policy configuration (eg how many retries to make) and optional delegate hooks (eg `OnRetry`) are configured in the same overload.  Separating out the optional delegate hooks into postfix methods as below would both reduce the overall number of overloads, and simplify overloads.

```csharp
// Syntax under consideration
Policy
  .Handle<HttpRequestException>()
  .Retry(3, i => TimeSpan.FromSeconds(Math.Pow(2,i)))
  .OnRetry(ex, timespan => ...)
  .Execute(...);
```

Policies however should probably remain immutable once used: see discussion in [#281](https://github.com/App-vNext/Polly/issues/281)

## Remove split between sync and async policies

A [partial syntax proposal to address split sync/async policies](https://github.com/App-vNext/Polly/issues/281) now exists: comment welcome.

This would likely be implemented in combination with the syntax refresh above.  This is a large piece of work requiring a major time investment.

# Inactive

_not currently in line for active development_

## Failover Policy

A common resilience strategy is to have failover among a series of possible endpoints or systems to try, for a particular operation.  

The existing [`FallbackPolicy`](Fallback) provides a single fallback for a failed execution.  A `FailoverPolicy` would go further and automate the process of automatic failover among sources in a round-robin fashion: execute against system `A`; if that fails, execute against `B`; if that fails, execute against `C` etc (eventually wrapping back to `A`).

```csharp
// Possible syntax:

// configuration
FailoverPolicy failoverPolicy = Policy
   .Handle<WhateverException>() // These exceptions would cause failover to the next provider
   .Failover(IEnumerable<TProvider> providers); // OR: .Failover(Func<TProvider> getNextProvider)
 
// usage
TResult result = failoverPolicy.Execute<TProvider, TResult>(Func<TProvider, TResult> func);
failoverPolicy.Execute<TProvider>(Action<TProvider> action);
```

Athough one configuration overload specifies `IEnumerable<TProvider> providers`, this need not be a fixed collection.  It is easy to code an `IEnumerable` iterating over a dynamic collection.  Equally, this can be an infinite enumerable, looping back to the start when it hits the end, if desired.

`FailoverPolicy` would also support a method for manually failing to the next endpoint, `.FailOver()`.  Any other metric/trigger you care could thus be used to trigger failover.  For instance, `.FailOver()` could be called from the `onBreak` delegate of a circuit-breaker, to make eg an `AdvancedCircuitBreaker` threshold trigger failing over, in a more automated version of the process described [here](https://github.com/App-vNext/Polly/issues/199#issuecomment-270372477). 

_Implementation_: The double-generic nature of the method `.Execute<TProvider, TResult>(Func<TProvider, TResult> func)` provides a challenge for Polly v5.  Execute methods taking a strongly-typed input parameter do not exist in Polly v5; and even if they were added specifically on `FailoverPolicy`, that would not make them available for other policies in a `PolicyWrap` in which a `FailoverPolicy` featured.

The [`PollyExecutable`s proposed for Polly v7](https://github.com/reisenberger/Polly/commit/a2c2b7bff0b860a131420c8be3ec7808c9b496cc) solve all these problems, making this feature more realistic for v7.

_Moved to lower priority.  The concept fits well with resilience, but other options exist in many cases, such as network load-balancers, cloud traffic-management tools, in-built multi-node-targeting in APIs which connect to third-party systems._ 

_The following existing issues describe possibilities in the meantime: [#199](https://github.com/App-vNext/Polly/issues/199) and [#262](https://github.com/App-vNext/Polly/issues/262)_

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

## Consider introducing configuration-provider interfaces and/or POCOs

Consider introducing configuration-provider interfaces and/or POCOs such as [discussed here](https://github.com/App-vNext/Polly/issues/143#issuecomment-354732829) and [exemplified here](https://github.com/reisenberger/Polly/blob/fa4e8dfb54d79aff480e831a57445978b9205aa4/src/Polly.Shared/CircuitBreaker/IAdvancedCircuitBreakerConfiguration.cs).  

The original intention was that these POCOs might describe the numeric configuration parameters of a policy, such as 'number of consecutive faults before breaking'.  This in turn would allow external configuration sources to be mapped to these POCOs, allowing the creation of configuration-helper plugins for various configuration sources.

_Assessment_: This would be simple for policies whose key configuration details are numeric, such as circuit-breakers and bulkheads.  

A challenge would be policies offering configurations which are far from purely numeric.  `WaitAndRetry()`, for instance, has two key use cases which define waits between retries as dynamic functions: [exponential backoff](https://github.com/App-vNext/Polly/wiki/Retry#exponential-backoff) and [jitter](https://github.com/App-vNext/Polly/wiki/Retry-with-jitter).  These could be parameterized in the numeric parameters defining the exponential backoff and jitter.  However `WaitAndRetry` still offers purely dynamic `Func<int, TimeSpan>` option and `IEnumerable<TimeSpan>` options which are not definable at all through numeric parameters; a retry configuration POCO mapped to a config source could only ever provide partial coverage of the available retry options. 

Timeout policy also falls in this category as it has an entirely dynamic `Func<TimeSpan>` configuration option.

_Current view:_ Low priority for the Polly team's time (as against deeper resilience challenges where that time can be invested).  It is relatively easy for users to develop links to their own configuration sources for the subset of Polly options they choose to use. _Moved to inactive._

# Getting involved!

Comment on this roadmap [here](https://github.com/App-vNext/Polly/issues/90)

Expressions of interest in developing any of the above functionality welcome! (for major features, contact the Polly team first to avoid duplication of effort).  Some issues are also marked as 'up-for-grabs' at any time, in the [Issues](https://github.com/App-vNext/Polly/issues) list.  See also the [notes for contributors](https://github.com/App-vNext/Polly/wiki)!  

# Status

The roadmap is published for transparency and to solicit community input, but is by its nature indicative and subject to change: proposed features may be more difficult to implement than envisaged, or may be down-prioritised as we continue to seek the balance for the library between power and simplicity.

# Features delivered from previous Roadmaps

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