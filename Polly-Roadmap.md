The roadmap indicates currently envisaged or candidate development directions for Polly.

_Community feedback on features you would like, or priorities, is welcome._

To comment on the roadmap - overall direction, new features, prioritisation requests - comment under the [roadmap placeholder issue](https://github.com/App-vNext/Polly/issues/90).  

And if you're interested in following and contributing to the development direction of Polly, join our [public Slack channel](http://www.pollytalk.org/) for easier real-time discussion of ideas and the direction of Polly as a whole. 

# High Priority

_may be under active development, may be found in an upcoming release_


## Caching

**In dev now for v5.1**

_discussion now under [#136](https://github.com/App-vNext/Polly/issues/136)_

A non-exception-handling policy, to provide results from cache, where available.  With a pluggable `ICacheProvider` interface, to allow any .NET-compatible cache to be plugged in.  A read-through cache: where the cache holds a result under the corresponding key, this would be provided rather than executing the `Func<TResult>`.  Where the Func was executed, the result would be stored in the cache.

```csharp
// Possible configuration syntax
var cachingPolicy = Policy
  .CacheProvider(ICacheProvider provider);
```

_in active development_

# Medium priority

_next after high-priority items are released_

## Emit events and/or statistics

With the greater number of resilience strategies available in v5+, emitting Policy events/statistics, and timings to completion/failure of Policy executions, could be valuable.

The planned architecture envisages three layers:

+ emit raw events from policies
+ aggregate those events with **Rx**, to form relevant metrics/stats
+ transform those metrics to the format required by any particular dashboard.

The layered architecture is intended to allow users to push metrics to any dashboard (eg Hystrix Dashboard; AppInsights), including users writing their own plugins for custom dashboards if desired.

An open question is at what point to ship those events/metrics 'off box'? (off the original host of the app).  Should the Polly metrics infrastructure take/enforce a view about whether aggregation of raw events into metrics should take place on the original box or not?

Relatedly, there is a choice of format for shipping metrics/events off-box. Various event data formats exist, including [Reactive Streams](http://www.reactive-streams.org/); a cross-platform standard could facilitate interop to non .NET dashboards.

_some prototyping started_

## Configuration enhancements

**Other ways to configure and apply policies: for example configuration from a config file; application of policies by attributes; perhaps with a central PolicyRegistry** .  See [#50](https://github.com/App-vNext/Polly/issues/50), [#87](https://github.com/App-vNext/Polly/issues/87), [#143](https://github.com/App-vNext/Polly/issues/143).  Perhaps more likely to form a separate project (eg Polly.config; Polly.Registry) than in the core Polly project.

**Dynamic reconfiguration during running**: Allow dynamic reconfiguration during running, eg of circuit-breaker thresholds, timeouts etc.  This would make for easier in-production tweaking of systems for stability.

## (possibility) IPolicy interface

Consider adding an `IPolicy` interface.  Adding an `IPolicy` interface could allows users to write their own policies, enhancing the possibility to use Polly as middleware in a pipeline.  

For example, users could insert a custom authentication `IPolicy` into a `PolicyWrap` supporting WebAPI, microservice, RESTful calls etc.

Careful consideration is needed on whether the signature of `Execute` etc methods on policies is now stable.  Publishing an `IPolicy` interface and then breaking it later could represent considerable disruption.

# Lower priority at present

_awaiting/seeking development resource, or evaluating importance_

## Mitigate the number of overloads 

Github issues raised suggest that the number of overloads available to configure policies and execute actions can cause confusion.  As more features are added to Polly, overloads may only proliferate.
Possible mitigations include extending the fluent syntax to step 2, policy configuration, eg:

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

_Is this an improvement? Is the existing number of overloads an issue?_  We would welcome community feedback (particularly as this represents development time for no new functionality). Existing syntax would be maintained for backward compatibility, but documentation could prefer, and new features could be added only in, a new syntax.

# Getting involved!

Comment on this roadmap [here](https://github.com/App-vNext/Polly/issues/90)

Expressions of interest in developing any of the above functionality welcome! (if a major feature, contact the Polly team first, to avoid duplication of effort on either side).  Some issues are also marked as 'up-for-grabs' at any time, in the [Issues](https://github.com/App-vNext/Polly/issues) list.  See also the [notes for contributors](https://github.com/App-vNext/Polly/wiki)!  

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