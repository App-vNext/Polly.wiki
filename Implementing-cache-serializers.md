# Cache: Implementing serializers

> [!NOTE]
> This documentation describes the previous Polly v7 API. If you are using the new v8 API, please refer to [pollydocs.org](https://www.pollydocs.org/).

The `Polly.Caching` namespace provides an  `ICacheItemSerializer<TResult, TSerialized>` interface.

Implementations of this interface allow you to serialize items for placing in the cache, and deserialize again on retrieving from cache.

## Creating serializers

The interface `ICacheItemSerializer<TResult, TSerialized>` is very simple to fulfil:

```csharp
public interface ICacheItemSerializer<TResult, TSerialized>
{
    TSerialized Serialize(TResult objectToSerialize);
    TResult Deserialize(TSerialized objectToDeserialize);
}
```

## Why do we need serializers?

Some cache providers (such as Redis) store most items as specific types (eg `string` or `byte[]`), requiring you to serialize more complex types to those.  For example, for Redis you might have a:

```csharp
RedisCacheProvider<string>: ISyncCacheProvider<string>, IAsyncCacheProvider<string>
```

The above `RedisCacheProvider<string>` (as is) would only be usable in `CachePolicy<string>`.  To use the cache for other result types, you might implement (for example using [Newtonsoft.Json](https://www.nuget.org/packages/Newtonsoft.Json/)):

```csharp
JsonSerializer<TResult> : ICacheItemSerializer<TResult, string>
{
    string Serialize(TResult objectToSerialize);
    TResult Deserialize(string objectToDeserialize);
}
```

_Note_: Redis and NewtonSoft.Json are referenced above to provide an easy-to-grok example of why you might need to implement a serializer.  For these specific solutions, however, Polly already provides:

+ a [Cache provider for `Microsoft.Extensions.Caching.Distributed.IDistributedCache`](https://github.com/App-vNext/Polly.Caching.IDistributedCache), for which [Microsoft provides a Redis implementation](https://docs.microsoft.com/en-us/aspnet/core/performance/caching/distributed).
+ a [serialization plug-in for serializing to string via Newtonsoft.Json](https://github.com/App-vNext/Polly.Caching.Serialization.Json).

## Using a serializer with the Polly `CachePolicy`

An in-built extension method in Polly, `.WithSerializer<TResult, TSerialized>(...)` allows you to bridge from the native `TResult` of the execution to the `TSerialized` type of serialized objects in the cache.

`ISyncCacheProvider<TSerialized>.WithSerializer<TResult, TSerialized>(...)` returns an `ISyncCacheProvider<TResult>`, the type needed in order to configure `CachePolicy<TResult>`.  For example:

```csharp
ISyncCacheProvider<string> redisCacheProvider = ... // configured earlier
ICacheItemSerializer<TResult, string> jsonSerializer = ... // configured earlier

CachePolicy<TResult> cache = Policy.Cache<TResult>(
    redisCacheProvider.WithSerializer(jsonSerializer),
    TimeSpan.FromMinutes(5) /* for example; see https://github.com/App-vNext/Polly/wiki/Cache#syntax for deeper options */
);
```

The above examples are based around serializing to `string` using [Newtonsoft.Json](https://www.nuget.org/packages/Newtonsoft.Json/) as this is one of the most commonly understood serialization approaches.  However, it is far from the only option.  For a fuller overview of serialization options available, see the [Microsoft Patterns-and-Practices article on Caching](https://docs.microsoft.com/en-us/azure/architecture/best-practices/caching), section **Serialization considerations**.

## Other users for `ICacheItemSerializer`

Serialization/deserialization is just a form of manipulating the content in and out of cache.  It can therefore also be re-purposed for other uses, such as [removing personally-recognisable information](https://github.com/App-vNext/Polly/wiki/Anonymising-and-de-timestamping-cached-data) or [encrypting information on the way in and out of cache](https://github.com/App-vNext/Polly/issues/635).

## Community contributions

Community contributions of new third-party serializers for Polly are welcome.  Let us know, and we can make new providers available to the wider Polly community via [Polly-Contrib](https://github.com/Polly-Contrib).  The contrib contains a [blank template repo referencing Polly, with build](https://github.com/Polly-Contrib/Polly.Contrib.BlankTemplate), as a suitable starting poitn for a serializer implementation.
