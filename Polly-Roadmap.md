The roadmap indicates currently envisaged or candidate development directions for Polly.

_Community feedback on features you would like, or priorities, is welcome._

Comment on overall direction, new features, prioritisation requests under the [roadmap placeholder issue](https://github.com/App-vNext/Polly/issues/90).  

If you're interested in following and contributing to the development direction of Polly, join our [public Slack channel](http://www.pollytalk.org/) for real-time discussion of ideas. 

# High Priority

_may be under active development, may be found in an upcoming release_


## Result Caching

**In dev now for v5.x**

_discussion now under [#136](https://github.com/App-vNext/Polly/issues/136)_

A non-exception-handling policy, to provide results from cache, where available.  With a pluggable `ICacheProvider` interface, to allow any .NET cache implementation to be plugged in.  

Where the cache holds a result under the corresponding key, the cached value would be provided ('read-through cache' or 'cache-aside pattern') rather than executing the `Func<TResult>`.  Where the Func was executed, the result would be stored in the cache.

```csharp
// Possible configuration syntax
var cachingPolicy = Policy
  .CacheProvider(ICacheProvider provider, ITtlStrategy ttlStrategy, ICacheKeyProvider cacheKeyProvider);
```

Serializers are also in development, allowing serialization of data eg to Json, base64, via protobuf etc, before sending to cache.  An `ICacheItemSerializer` interface allows any further custom serializer to be written. 

_in active development_

## Emit events, aggregate metrics to dashboards

**In dev now for v6.x**

_New fuller proposal:_ [PROPOSAL--Polly-eventing-and-metrics-architecture](https://github.com/App-vNext/Polly/wiki/DISCUSSION-PROPOSAL--Polly-eventing-and-metrics-architecture)

_Slack channel:_ [Metrics slack channel](https://pollytalk.slack.com/messages/C75LUUM4L)

_Github discussion: [#326](https://github.com/App-vNext/Polly/issues/326)_

With the number of resilience strategies now available in Polly v5, emitting Policy events/statistics, and timings to completion/failure of Policy executions, could be valuable.

The planned architecture envisages three layers:

+ raise raw events from policies
+ aggregate those events with **Rx**, to form relevant metrics/stats
+ transform those metrics to the format required by any particular dashboard.

The layered architecture is intended to allow users to push metrics to any dashboard (eg Hystrix Dashboard; AppInsights; Prometheus; Elastic Kibana), including users writing their own plugins for custom dashboards if desired.

An open question is at what point to ship those events/metrics 'off box'? (off the original host of the app).  Should the Polly metrics infrastructure take a view about whether aggregation of raw events into metrics should take place on the original box or not?

There is a choice of format for shipping metrics/events off-box. Various event data formats exist, including [Reactive Streams](http://www.reactive-streams.org/); a cross-platform standard could facilitate interop to non .NET dashboards.

_prototyping started, discussion transitioning to development_


# Medium priority

_next after high-priority items_

Below items not in priority order - priority feedback welcome.

## Dynamic reconfiguration during running

Allow dynamic reconfiguration during running, eg of circuit-breaker thresholds, timeouts etc.  This would make for easier in-production tweaking of systems for stability/optimum operation, especially once metrics/dashboarding expose real-time operation.

_Possible implementation_: Group the numeric aspects of policy configuration for each policy type (eg number of retries; delay between retries) into a parameter object; provide overloads updating the configuration in one shot from the parameter object.

# Lower priority at present

_awaiting/seeking development resource, or evaluating importance_

## Rate-limit Policy

A policy to limit the number of calls placed through the policy per timespan.  Useful when calling a third-party system which imposes a rate-limit on its API, provided that rate-limit is known.  Perhaps taking a similar approach (with refinements) to something like [Jack Leitch's RateGate](http://www.jackleitch.net/2010/10/better-rate-limiting-with-dot-net/).

Compare [`BulkheadPolicy`](https://github.com/App-vNext/Polly/wiki/Bulkhead).  While `BulkheadPolicy` is a parallelism-throttle, `RateLimitPolicy` would be a serial throttle.

_Note_: A rate-limiting design of the [RateGate](http://www.jackleitch.net/2010/10/better-rate-limiting-with-dot-net/) kind, which 'holds back' already-executing hot `Task`s or threads until it is their time/turn to proceed, is intrinsically vulnerable to memory bulges (all those waiting executions have to be held in memory) in scenarios where fresh requests consistently outstrip the permitted rate.  Two possibilities to deal with this are co-operative demand control (aka [back-pressure](http://getakka.net/docs/streams/basics#back-pressure-explained)) and [load-shedding](https://en.wikipedia.org/wiki/Load_Shedding).  

In scenarios where you have control over the producers, co-operative demand control by back-pressure is recommended; [Akka streams](http://getakka.net/) is a mature solution for this.

For those whose scenario is amenable to Rx, there is also the option of in-built operators such as throttle, buffer, sample and window.

A `RateLimitPolicy` in Polly could still be useful provided the policy also offered configurable, pro-active load-shedding.  Possibilities for this include: 

+ a configurable upper-bound on the number of executions (across all threads) that are allowed to queue. (This would have nice symmetry with the queue on `BulkheadPolicy`.)
+ shedding actions which have been queuing longer than a configurable `TimeSpan`.  

Discussion in our Slack channel [around here](https://pollytalk.slack.com/archives/C2EASUABD/p1489419182998068) also drew out the difference between being the _rate-abiding_ or _rate-imposing_ party.  Being the rate-imposing party sounds as simple as rejecting excess calls immediately rather than allowing them to queue. 

## Failover Policy

A common resilience strategy is to have failover among a series of possible endpoints or systems to try, for a particular operation.  

The existing [`FallbackPolicy`](https://github.com/App-vNext/Polly/wiki/Fallback) provides a single fallback for a failed execution.  A `FailoverPolicy` would go further and automate the process of automatic failover among sources in a round-robin fashion: execute against system `A`; if that fails, execute against `B`; if that fails, execute against `C` etc (eventually wrapping back to `A`).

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

Athough one configuration overload specifies `IEnumerable<TProvider> providers`, this need not be a fixed collection.  It is easy to code an `IEnumerable` iterating over a dynamic collection - supporting for example a set of providers that are dynamically scaling horizontally.  Equally, this can be an infinite enumerable, looping back to the start when it hits the end, if desired.

`FailoverPolicy` would also support a method for manually failing to the next endpoint, `.FailOver()`.  Any other metric/trigger you care could thus be used to trigger failover.  For instance, `.FailOver()` could be called from the `onBreak` delegate of a circuit-breaker, to make eg an `AdvancedCircuitBreaker` threshold trigger failing over, in a more automated version of the process described [here](https://github.com/App-vNext/Polly/issues/199#issuecomment-270372477). 

_Implementation consideration_: The double-generic nature of the method `.Execute<TProvider, TResult>(Func<TProvider, TResult> func)` means such a policy might not integrate easily with other (single-generic) policies in a `PolicyWrap`.  _Update_: Polly v5.1, which [makes `Context` available throughout Policy execution](http://www.thepollyproject.org/2017/05/04/putting-the-context-into-polly/), might provide the solution to this.

_Moved to lower priority.  This concept fits well with resilience, but other options exist in many cases, such as other load-balancing tools, cloud traffic-management tools, in-built multi-node-targeting in APIs which connect to third-party systems. Existing requests: [#199](https://github.com/App-vNext/Polly/issues/199) and [#262](https://github.com/App-vNext/Polly/issues/262)_

# Inactive

_not currently considered for active development_

## Extend fluent syntax to reduce the number of overloads

The number of overloads available to configure policies and execute actions can cause confusion.  A possible mitigation could be extending the fluent syntax to step 2, policy configuration, eg:

```csharp
// Syntax under consideration
Policy
  .Handle<HttpException>()
  .Or<WebException>()
  .Retry(3)
  .WithDelay(i => TimeSpan.FromSeconds(Math.Pow(2,i)))
  .OnRetry(ex, timespan => ...)
  .Execute(...);
```

_Not currently under consideration, because of the degree of change involved to well-established syntax, and lack of fit with dynamic reconfiguration ideas elsewhere on roadmap_

**EDIT**: A [partial syntax proposal to address split sync/async policies](https://github.com/App-vNext/Polly/issues/281) now exists: comment welcome!

## Default resilience strategy

Unlike Hystrix's approach of a fixed arrangement of resilience features, Polly's [PolicyWrap](https://github.com/App-vNext/Polly/wiki/PolicyWrap) intentionally offers fully flexible functional composition.  Users may combine Polly's resilience primitives in any order/combination for different functional results; users can configure just the components they need, without having to learn a whole large-scale feature set. 

Some users may however prefer an 'off-the-shelf' / thought-through-for-them arrangement of resilience strategies.  A `DefaultPolicyWrap` or `DefaultResilienceStrategy` could provide this.

_Inactive: Since the introduction of `PolicyWrap`, no user has been expressed demand for this._
 
## Other ways to configure and apply policies

Other ways to configure and apply policies: for example configuration from a config file; application of policies by attributes.  See [#50](https://github.com/App-vNext/Polly/issues/50), [#87](https://github.com/App-vNext/Polly/issues/87), [#143](https://github.com/App-vNext/Polly/issues/143).  

_Implementation consideration_: Configuration from config file could re-use (if introduced elsewhere) a parameter-object which grouped all numeric aspects of configuration for a particular policy type.  Configuration would likely populate the [`PolicyRegistry`](https://github.com/App-vNext/Polly/wiki/PolicyRegistry).

# Getting involved!

Comment on this roadmap [here](https://github.com/App-vNext/Polly/issues/90)

Expressions of interest in developing any of the above functionality welcome! (for major features, contact the Polly team first to avoid duplication of effort).  Some issues are also marked as 'up-for-grabs' at any time, in the [Issues](https://github.com/App-vNext/Polly/issues) list.  See also the [notes for contributors](https://github.com/App-vNext/Polly/wiki)!  

# Status

The roadmap is published for transparency and to solicit community input, but is by its nature indicative and subject to change: proposed features may be more difficult to implement than envisaged, or may be down-prioritised as we continue to seek the balance for the library between power and simplicity.

# Features delivered from previous Roadmaps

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