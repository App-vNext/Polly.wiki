# Cache (v5.4.0 onwards)

The Cache policy is targeting Polly v5.4.0. Check out www.thepollyproject.org, our [public Slack channel](http://www.pollytalk.org/) or [#136](https://github.com/App-vNext/Polly/issues/136) for updates.

A non-exception-handling policy, to provide results from cache, where available:

+ Where the cache holds a result under the corresponding key, this would be provided rather than executing the `Func<TResult>`.  
+ Where the Func was executed, the result would be stored in the cache.

This is known as **read-through cache** or the [cache-aside pattern](https://msdn.microsoft.com/en-us/library/dn589799.aspx).

With a pluggable `ICacheProvider` interface, to allow any .NET-compatible cache to be plugged in.  We expect to supply default providers for a range of common cache providers, eg `MemoryCache`, disk-cache, Redis, Amazon AWS S3, Azure blob, etc.  If there are other cache providers you would like to see supported, please comment on the [Slack channel](http://www.pollytalk.org/) or [issue #136](https://github.com/App-vNext/Polly/issues/136).
