How to approach unit-testing code wrapped in Polly policies depends what you are aiming to test  

## [1] I want to unit-test what my code does, independent of Polly policies I apply 

**TL:DR; Polly's [`NoOpPolicy`](https://github.com/App-vNext/Polly/wiki/NoOp) allows you to stub out Polly, to test your code as if Polly were not in the mix**.

A common situation may be that you have code modules for which you already have unit tests, including success and failure test cases.  You then retro-fit Polly for more robust operation.  How does having the Polly policy in play here affect your existing unit tests?  Do all the tests need adjusting?  How do I test what my code does without Polly 'interfering'?

Suggested strategy: stub out Polly for the purposes of those tests.  This can be facilitated by using dependency injection to pass policies into code.  That could be with a full DI container, or just simple constructor injection or property injection, per preference.  
 
Polly now defines a [`NoOpPolicy`](https://github.com/App-vNext/Polly/wiki/NoOp) specifically for this scenario.  `NoOpPolicy` does nothing but execute the governed delegate as if Polly was not involved.  In your tests, simply inject `NoOpPolicy` rather than the policies you use in production, and Polly is stubbed out of those tests.


## [2] I want to unit-test that the Polly policies I apply actually do what they say on the tin

**TL:DR; Bear in mind the Polly codebase already tests this for you extensively.**

An understandable desire after introducing Polly to a project, is to want to check the Polly policy does what it says on the tin.  If I configure `.Retry(3)` (maybe even with a nice exponential backoff), it would be nice to have an integration test checking it really works, right?

No-one's going to stop you coding these tests, and it's a good exercise to satisfy yourself you understand what Polly does.  But,  _to allow you to concentrate on delivering your business value rather than reinventing Polly's (test) wheel_, it's worth noting the Polly codebase already tests this for you extensively.  As at Polly v5.0, the Polly codebase has [over 1000 tests per nuget target](https://github.com/App-vNext/Polly/tree/master/src/Polly.SharedSpecs).  Have a browse - tests are grouped by policy, and named by what they do. 
 
## [3] I want to unit-test that I've configured Polly policies to achieve my purpose

**TL;DR: Useful as a specification for, and regression check on, the kinds of scenario you intend Polly to handle.**

Slightly different from [2] above, this angle on testing aims to check you've _configured_ policies to match your desired resilience behaviour, not that Polly policies actually operate as specified.  If somebody changes the configuration, the test provides regression value by failing.  The test can be read as a _specification_ of the resilience behaviour for that piece of code.

In this testing approach, you typically stub or mock out the underlying systems called (for instance you might stub out a call to some endpoint to return `TimeoutException`), then check your configured policy does handle that.

If taking this approach, a test-helper approach such as that in Polly's [`PolicyExtensions`](https://github.com/App-vNext/Polly/blob/master/src/Polly.SharedSpecs/Helpers/PolicyExtensions.cs) (and similar classes) can be useful, to provide convenient ways of stubbing raising specified exceptions from the underlying call.  

## [4] I want to unit-test how my code reacts to results or faults returned by the execution through Polly

**TL;DR Mock your policies to return or throw particular outcomes, to test how your code responds.**

You may want to test how your code reacts to results or faults returned by an execution through Polly.  For instance, you may want to test how your code reacts to a `BrokenCircuitException` thrown by a circuit-breaker, or a `TimeoutRejectedException` thrown by timeout policy (assuming you are not using other Polly features such as a `FallbackPoliy` in a `PolicyWrap` to respond to these). 

To do this, it can be helpful to mock your Polly policy to return particular results (or throw particular outcomes) on execution.  As before, dependency injection will facilitate replacing your usual production policy with a mock.

From v5.2.0, Polly has [interfaces](https://github.com/App-vNext/Polly/wiki/Polly-and-interfaces) which facilitate mocking: you can use the execution interfaces `ISyncPolicy`, `ISyncPolicy<TResult>`, `IAsyncPolicy` and `IAsyncPolicy<TResult>` to mock particular `.Execute/AndCapture/Async()` overloads to return or throw particular outcomes.

From v5.4.0, `PolicyResult` and `PolicyResult<TResult>` and public factory methods, allowing you to mock `.ExecuteAndCapture(...)` overloads to return the `PolicyResult` of your choice.   

### Questions?

Thoughts/questions about unit-testing?  Post an issue on the issues board.