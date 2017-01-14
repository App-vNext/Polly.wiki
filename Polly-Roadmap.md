The roadmap indicates currently envisaged or candidate development directions for Polly.

_Community feedback on features you would like, or priorities, is welcome._

Comment on overall direction, new features, prioritisation requests under the [roadmap placeholder issue](https://github.com/App-vNext/Polly/issues/90).  

And if you're interested in following and contributing to the development direction of Polly, join our [public Slack channel](http://www.pollytalk.org/) for real-time discussion of ideas. 

# High Priority

_may be under active development, may be found in an upcoming release_


## Caching

**In dev now for v5.1**

_discussion now under [#136](https://github.com/App-vNext/Polly/issues/136)_

A non-exception-handling policy, to provide results from cache, where available.  With a pluggable `ICacheProvider` interface, to allow any .NET cache implementation to be plugged in.  

Where the cache holds a result under the corresponding key, the cached value would be provided ('read-through cache') rather than executing the `Func<TResult>`.  Where the Func was executed, the result would be stored in the cache.

```csharp
// Possible configuration syntax
var cachingPolicy = Policy
  .CacheProvider(ICacheProvider provider, ITtlStrategy ttlStrategy, ICacheKeyProvider cacheKeyProvider);
```

Serializers are also in development, allowing serialization of data eg to Json or base64, before sending to cache.  An `ICacheItemSerializer` interface allows any further custom serializer to be written. 

_in active development_

## Emit events, aggregate metrics to dashboards

With the number of resilience strategies now available in Polly v5, emitting Policy events/statistics, and timings to completion/failure of Policy executions, could be valuable.

The planned architecture envisages three layers:

+ raise raw events from policies
+ aggregate those events with **Rx**, to form relevant metrics/stats
+ transform those metrics to the format required by any particular dashboard.

The layered architecture is intended to allow users to push metrics to any dashboard (eg Hystrix Dashboard; AppInsights; Prometheus), including users writing their own plugins for custom dashboards if desired.

An open question is at what point to ship those events/metrics 'off box'? (off the original host of the app).  Should the Polly metrics infrastructure take a view about whether aggregation of raw events into metrics should take place on the original box or not?

There is a choice of format for shipping metrics/events off-box. Various event data formats exist, including [Reactive Streams](http://www.reactive-streams.org/); a cross-platform standard could facilitate interop to non .NET dashboards.

_prototyping started, active discussion transitioning to development_


# Medium priority

_next after high-priority items_

Below items not in priority order - priority feedback welcome.


## Failover Policy

A common resilience strategy is to have failover among a series of possible endpoints or systems to try, for a particular operation.  

The existing [`FallbackPolicy`](https://github.com/App-vNext/Polly/wiki/Fallback) provides a single fallback for a failed execution.  A `FailoverPolicy` would go further and automate the process of automatic failover among sources in a round-robin fashion: execute against system `A`; if that fails, execute against `B`; if that fails, execute against `C` etc (eventually wrapping back to `A`).

```csharp
// Possible syntax:

// configuration
FailoverPolicy failoverPolicy = Policy
   .Handle<WhateverException>() // These exceptions would cause failover to the next provider
   .Failover(IEnumerable<Provider> providers); // OR: .Failover(Func<Provider> getNextProvider)
 
// usage
TResult result = failoverPolicy.Execute<Provider, TResult>(Func<Provider, TResult> func);
TResult result = failoverPolicy.Execute<Provider>(Action<Provider> action);
```

Athough one configuration overload specifies `IEnumerable<Provider> providers`, this need not be a fixed collection.  It is easily possible to code an `IEnumerable` implementation iterating over a dynamic collection - supporting for example a set of providers that might be dynamically scaling out and in, horizontally. 

`FailoverPolicy` would also support a method for manually failing over, `.FailOver()`.  Any other metric/trigger you care could thus be used to trigger failover.  For instance, `.FailOver()` could be called from the `onBreak` delegate of a circuit-breaker, to make eg an `AdvancedCircuitBreaker` threshold the trigger for failing over, in a more automated version of the process described [here](https://github.com/App-vNext/Polly/issues/199#issuecomment-270372477). 

_Implementation consideration_: The double-generic nature of the method `.Execute<Provider, TResult>(Func<Provider, TResult> func)` means such a policy might not integrate easily with other policies in a `PolicyWrap`.

## NoOp Policy

A `NoOpPolicy`, which executes the passed delegate without intervention, could sometimes be valuable.  It could be used in live-running to feature-toggle-off a particular resilience strategy.  It could be useful in unit-testing to exclude policy operation (eg retries) from a system-under-test. 

## Dynamic reconfiguration during running

Allow dynamic reconfiguration during running, eg of circuit-breaker thresholds, timeouts etc.  This would make for easier in-production tweaking of systems for stability/optimum operation, especially once metrics/dashboarding expose real-time operation.

_Possible implementation_: Group the numeric aspects of policy configuration for each policy type (eg number of retries; delay between retries) into a parameter object; provide overloads updating the configuration in one shot from the parameter object.

## Other ways to configure, bank and apply policies

Other ways to configure and apply policies: for example configuration from a config file; application of policies by attributes; perhaps with a central PolicyRegistry .  See [#50](https://github.com/App-vNext/Polly/issues/50), [#87](https://github.com/App-vNext/Polly/issues/87), [#143](https://github.com/App-vNext/Polly/issues/143).  Perhaps more likely to form a separate project (eg Polly.config; Polly.Registry) than in the core Polly project.  

_Implementation consideration_: Configuration from config file could re-use the parameter-object idea (see above) grouping all numeric aspects of configuration for a particular policy type.

## Share rich information between execution and control-delegates

Some feature-requests seek to share more information between execution, control delegates and policy result, eg [#177](https://github.com/App-vNext/Polly/issues/177), [#73](https://github.com/App-vNext/Polly/issues/73), [#38](https://github.com/App-vNext/Polly/issues/38).  However, Polly already has over 100 configuration overloads for retry policies alone; we need to limit further growth or grow in a managed way rather than new-overload-per-feature-request.
 
The unique `Context` instance travelling with each policy execution can provide a more extensible mechanism for exchanging information between different aspects of policy operation (execution; control delegates; result).  Giving each aspect access to the `Context` instance would add only one(?) more overload per policy type; but open future extensibility, by adding subsequently to what `Context` carries.     

## IPolicy interface

Adding an `IPolicy` interface could allows users to write their own policies, enhancing the possibility to use Polly as middleware in a pipeline.  For example, users could insert a custom authentication `IPolicy` into a `PolicyWrap` supporting WebAPI, microservice, RESTful calls etc.

Careful consideration is needed on whether the signature of `Execute` etc methods on policies is now stable.  Publishing an `IPolicy` interface and then breaking it later could represent considerable disruption.
  
The Polly team was reluctant to add `IPolicy` prior v5.0, while Polly was undergoing rapid growth.  The desire to exchange more information among different parts of policy operation (see above) is likely to lead to further changes in the signature of `Execute`, so the time for `IPolicy` is not quite yet.

# Lower priority at present

_awaiting/seeking development resource, or evaluating importance_

## Default resilience strategy

Unlike Hystrix's approach of a fixed arrangement of resilience features, Polly's [PolicyWrap](https://github.com/App-vNext/Polly/wiki/PolicyWrap) intentionally offers fully flexible functional composition.  Users may combine Polly's resilience primitives in any order/combination for different functional outcomes; users can configure just the components they need, without having to learn a whole large-scale feature set. 

Some users may however prefer an 'off-the-shelf' / thought-through-for-them arrangement of resilience strategies.  A `DefaultPolicyWrap` or `DefaultResilienceStrategy` could provide this. 

# Inactive

_no longer considered for active development_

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

# Getting involved!

Comment on this roadmap [here](https://github.com/App-vNext/Polly/issues/90)

Expressions of interest in developing any of the above functionality welcome! (for major features, contact the Polly team first to avoid duplication of effort on either side).  Some issues are also marked as 'up-for-grabs' at any time, in the [Issues](https://github.com/App-vNext/Polly/issues) list.  See also the [notes for contributors](https://github.com/App-vNext/Polly/wiki)!  

# Status

The roadmap is published for transparency and to solicit community input, but is by its nature indicative and subject to change: proposed features may be more difficult to implement than envisaged, or may be down-prioritised as we continue to seek the balance for the library between power and simplicity.

# Features delivered from previous Roadmaps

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