The roadmap indicates currently envisaged or candidate development directions for Polly.

_Community feedback on features you would like, or priorities, is welcome._

To comment on the roadmap - overall direction, new features, prioritisation requests - comment under the [roadmap placeholder issue](https://github.com/App-vNext/Polly/issues/90).  

And if you're interested in following and contributing to the development direction of Polly, join our [public Slack channel](http://www.pollytalk.org/) for easier real-time discussion of ideas and the direction of Polly as a whole. 

# High Priority

_may be under active development, may be found in an upcoming release_

## .NET Standard

**Align Polly to [.Net Core](https://dotnet.github.io/) / [.Net Standard](https://github.com/dotnet/corefx/blob/master/Documentation/architecture/net-platform-standard.md)** .  

Polly v5.0 is now [in alpha on nuget](https://www.nuget.org/packages/Polly/5.0.1-v5-0-alpha0001), targeting .NET Standard 1.0.

The previous stable version Polly v4.3.0 is also available targeting .NET Standard 1.0 as a [pre-release package on nuget](https://www.nuget.org/packages/Polly/4.5.0-beta-netstandar-0001).  

As both these packages target .NET Standard 1.0, they also supports higher versions such as .NET Standard 1.6, for targeting ASP.NET CORE 1.0.  



Following the announcement of the [upcoming changes to the .csproj/project.json format](https://blogs.msdn.microsoft.com/dotnet/2016/05/06/net-core-rc2-improvements-schedule-and-roadmap/), some revision to these packages is possible when the tooling stabilises, but this should not affect core functionality.

## Bulkhead isolation

**On nuget in alpha, in v5.0** 

Doco at: [https://github.com/App-vNext/Polly/wiki/Bulkhead](https://github.com/App-vNext/Polly/wiki/Bulkhead)
_discussion under [#138](https://github.com/App-vNext/Polly/issues/138)_

**Bulkhead isolation pattern** (see Nygard/Release It) by **parallelism throttling**.  A non-exception-handling policy, simply to throttle actions to a maximum parallelization, perhaps (for synchronous actions) on a defined-size thread pool.  

A bulkhead is a portion of a ship isolated from others, such that if it fails (holes), the whole ship does not sink.  Similarly, assigning certain types of request-handling to max parallelism or max-sized thread pools can ensure that one downstream system faulting or timing-out does not swamp or gobble all threads/CPU in the host of your application.  The impact of a faulting system is isolated to the resource-pool to which it is limited; other threads/pools/capacity remain to continue serving other calls.  

## Timeout

**On nuget in alpha, in v5.0** 

Doco at: [https://github.com/App-vNext/Polly/wiki/Timeout](https://github.com/App-vNext/Polly/wiki/Timeout)
_discussion under [#137](https://github.com/App-vNext/Polly/issues/137)_

A simple timeout policy, for actions which may not have an in-built timeout.  

```csharp
// Possible syntax
Policy
  .Timeout(TimeSpan timeout)
```

## Fallback

**On nuget in alpha, in v5.0** 

Doco at: [https://github.com/App-vNext/Polly/wiki/Fallback](https://github.com/App-vNext/Polly/wiki/Fallback)
_discussion under [#80](https://github.com/App-vNext/Polly/issues/80)_

A policy to provide a fallback result, if a handled exception is thrown.  Encourages developers to think what the fallback strategy should be, for a potentially failing operation, at the point of initial coding.  

```csharp
// Possible syntax
Policy
  .Handle<Whatever>(...)
  .Fallback<TResult>(() => // some Func<TResult> )
  .Execute(Func<..., TResult> myFunc) // Provides the result of the myFunc; but if a handled exception is thrown, provides the result of the fallback delegate.
```

## Caching

**In dev now for v5.1**

_discussion now under [#136](https://github.com/App-vNext/Polly/issues/136)_

A non-exception-handling policy, to provide results from cache, where available.  With a pluggable `ICacheProvider` interface, to allow any .NET-compatible cache to be plugged in.  A read-through cache: where the cache holds a result under the corresponding key, this would be provided rather than executing the `Func<TResult>`.  Where the Func was executed, the result would be stored in the cache.

```csharp
// Possible configuration syntax
var cachingPolicy = Policy
  .CacheProvider(ICacheProvider provider);
```

## Wrap

**On nuget in alpha, in v5.0** 

Doco at: [https://github.com/App-vNext/Polly/wiki/PolicyWrap](https://github.com/App-vNext/Polly/wiki/PolicyWrap)
_discussion under [#140](https://github.com/App-vNext/Polly/issues/140)_

An easy syntax to compose multiple resilience policies

```csharp
// Possible syntax
Policy
  .Wrap(params IEnumerable[] policies)
  .Execute(...) // Executes the action through the wrap of policies, each policy wrapping the next.  
  
// For example
Policy
  .Wrap(fallback, cache, retry, circuitBreaker, timeout, bulkhead) // where the individual policies have been configured earlier
  .ExecuteAsync(...) // Executes the action through the wrap of policies, nested within each other.
```

# Medium priority

_next after high-priority items are released_

## Emit events and/or statistics

With the greater number of resilience strategies available in v5+, emitting Policy events/statistics, and timings to completion/failure of Policy executions, could be valuable.

The planned architecture envisages three layers:

+ emit raw events from polices
+ aggregate those events with **Rx**, to form relevant metrics/stats
+ transform those metrics to the format required by any particular dashboard.

The layered architecture is intended to allow users to push metrics to any dashboard (eg Hystrix Dashboard; AppInsights), including users writing their own plugins for custom dashboards if desired.

Also discussion about at what point to ship those events/metrics 'off box' (off the original host of the app); ie whether the Polly metrics infrastructure should take a view about whether aggregation of raw events into metrics should take place on the original box or not.  

Relatedly there is a choice of format for shipping metrics/events off-box - various event data formats exist, including [Reactive Streams](http://www.reactive-streams.org/); a cross-platform standard could facilitate interop to non .NET dashboards.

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

_October 2016_: Polly v5.0, with four new policies: Bulkhead, Timeout, Fallback, and PolicyWrap

_July 2016_: .NET Core 1.0 RTM support; .NET Standard 1.0 support

_June 2016_: Policies to handle return values

_June 2016_: Polly.Net40Async

_April 2016_: Advanced Circuit Breaker

_Mar 2016:_ Full ContextualPolicy support

_Feb 2016:_ Manual control and public state for circuit breaker, for health/performance monitoring

_Jan 2016:_ Full async support.