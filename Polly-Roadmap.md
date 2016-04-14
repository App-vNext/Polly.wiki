# Polly Roadmap
The roadmap indicates currently envisaged or candidate development directions for Polly.

To comment on the roadmap - overall direction, new features, prioritisation requests - comment under the [roadmap placeholder issue](https://github.com/App-vNext/Polly/issues/90).  

**_Community feedback on features you would like, or priorities, is actively sought._**  


## Current roadmap

### High Priority

_may be under active development, may be found in an upcoming release_

**Align Polly to [.Net Core](https://dotnet.github.io/)** ([#51](https://github.com/App-vNext/Polly/pull/51))

**Policies to handle return values** ([#14](https://github.com/App-vNext/Polly/issues/14)) New Policy configuration to handle both exceptions and return values.  An example usage might be policies protecting HTTP calls, which may return failure either as an exception or an HTTP status code; but it could be applied to any function returning failure as status codes.  Policies of this kind should be able to handle both exceptions and return values in the same policy, eg:

```csharp
// Feature under consideration
HttpResponse result = Policy
  .Handle<HttpException>()
  .Or<HttpResponse>(r => r.StatusCode != 200) // (crude status code filtering for illustration only...)
  .Retry(...)
  .Execute<HttpResponse>( /* some Func<...,HttpResponse> */ )
```

### Medium priority

_awaiting/seeking development resource, or evaluating importance_

**Mitigate the number of overloads** Github issues raised suggest that the number of overloads available to configure policies and execute actions can cause confusion.  As more features are added to Polly, overloads may only proliferate.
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

_Is this an improvement? Is the existing number of overloads an issue?_  We would welcome community feedback (particularly as this represents development time for no new functionality). The intention is not change for change's sake: rather, so that each addition of a new optional feature to, say, the circuit-breaker, or `.Execute(...)`, does not lead to a doubling in the number of (already numerous) overloads.  

Existing syntax should be maintained for backward compatibility, but documentation could prefer, and new features could be added only in, a new syntax.

## Longer-term Roadmap

_other possibilities which can be envisaged, but on which we are seeking community feedback ('would this be useful?') or which simply lack development resource at present_

### A wider resilience framework

A longer-term possibility to grow Polly towards a wider resilience framework for the .NET community, as Hystrix is for Java, including:

**Bulkhead isolation pattern** (see Nygard/Release It) by **parallelism throttling**.  A non-exception-handling policy, simply to throttle actions to a maximum parallelization, perhaps (for synchronous actions) on a defined-size thread pool.  A bulkhead is a portion of a ship isolated from others, such that if it fails (holes), the whole ship does not sink.  Similarly, assigning certain types of request-handling to max parallelism or max-sized thread pools can ensure that one downstream system faulting or timing-out does not swamp or gobble all threads/CPU in the host of your application.  The impact of a faulting system is isolated to the resource-pool to which it is limited; other threads/pools/capacity remain to continue serving other calls.  Inspiration from Hystrix for Java.  

```csharp
// Possible syntax
Policy
  .ParallelThrottle(int maxDegreeOfParallelization)
```

**Timeout** A simple timeout policy, for actions which may not have an in-built timeout.  

```csharp
// Possible syntax
Policy
  .Timeout(TimeSpan timeout)
```

**Fallback** A policy to provide a fallback result, if a handled exception is thrown.  Inspiration from Hystrix for Java.  Encourages developers to think what the fallback strategy should be, for a potentially failing operation, at the point of initial coding.  

```csharp
// Possible syntax
Policy
  .Handle<Whatever>(...)
  .Fallback<TResult>(() => // some Func<TResult> )
  .Execute(Func<..., TResult> myFunc) // Provides the result of the myFunc; but if a handled exception is thrown, provides the result of the fallback delegate.
```

**Pipeline** If a number of new resilience strategies (as above) were added, an easy syntax to compose them (combine them in a pipeline) could be valuable.

```csharp
// Possible syntax
Policy
  .Pipeline(params IEnumerable[] policies)
  .Execute(...) // Executes the action through the pipeline of policies, each policy wrapping the next.  
  
// For example
Policy
  .Pipeline(fallback, retry, circuitBreaker, timeout, throttle) // where the individual policies have been configured earlier
  .ExecuteAsync(...) // Executes the action through the pipeline of policies, nested within each other.
```

_Are there better syntax options for this? Is pipeline the best terminology? The idea is that the policies to the left (in the pipeline declaration) wrap those further to the right, the combined set eventually wrapping the action._

### Further enhancements to existing functionality

**Ability to circuit break on proportion or frequency** The current (v4) circuit-breaker breaks on a number of consecutive action failures.  However, some systems may exhibit intermittent failure without a particularly high consecutive failure rate, eg ffsffsffsf (s= success, f=failure).  The ability to set a threshold for breaking the circuit based on proportion of failures (eg 7 in 10) or frequency (eg 5 per second) could address these scenarios.

```csharp
// Possible syntax
Policy
  .Handle<Whatever>(...)
  .ProportionCircuitBreaker(int exceptionThreshold, int perTotalActions, TimeSpan durationOfBreak)

// Possible syntax
Policy
  .Handle<Whatever>(...)
  .FrequencyCircuitBreaker(int exceptionThreshold, TimeSpan perTimeSpan, TimeSpan durationOfBreak)
```

**Other ways to configure and apply policies: for example configuration from a config file; application of policies by attributes; perhaps with a central PolicyRegistry** .  See [#50](https://github.com/App-vNext/Polly/issues/50), [#87](https://github.com/App-vNext/Polly/issues/50).  Perhaps more likely to form a separate project (eg Polly.config; Polly.Registry) than in the core Polly project.

## Getting involved!

Comment on this roadmap [here](https://github.com/App-vNext/Polly/issues/90)

Expressions of interest in developing any of the above functionality welcome! (if a major feature, contact the Polly team first, to avoid duplication of effort on either side).  Some issues are also marked as 'up-for-grabs' at any time, in the [Issues](https://github.com/App-vNext/Polly/issues) list.  See also the [notes for contributors](https://github.com/App-vNext/Polly/wiki)!  

## Status

The roadmap is published for transparency and to solicit community input, but is by its nature indicative and subject to change: proposed features may be more difficult to implement than envisaged, or may be down-prioritised as we continue to seek the balance for the library between power and simplicity.

### Delivered features from previous Roadmaps

March 2016: Full ContextualPolicy support

February 2016: Manual control and public state for circuit breaker, for health/performance monitoring

January 2016: Full async support.