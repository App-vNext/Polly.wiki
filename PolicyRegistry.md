# PolicyRegistry

_available from v5.2 onwards, IReadOnlyPolicyRegistry interface from v5.3_

## Purpose

`PolicyRegistry` provides a registry for storing configured policy instances and retrieving them later for use. 

`PolicyRegistry` promotes separation of policy definition and usage, enabling common patterns such as defining policies centrally on start-up, and accessing them at point-of-use as an injected dependency.  

## Syntax

`PolicyRegistry` has `Dictionary<string, Policy>`-like semantics.

### Create a registry 

```csharp
PolicyRegistry registry = new PolicyRegistry();
```

### Populate a registry with policies

```csharp
registry.Add("StandardHttpResilience", myStandardHttpResiliencePolicy);
// Or:
registry["StandardHttpResilience"] = myStandardHttpResiliencePolicy;

// Or (from Polly v7) with collection initialisation syntax:
PolicyRegistry registry = new PolicyRegistry()
{
    { "StandardHttpResilience", myStandardHttpResiliencePolicy }
};
```

### Provide the registry to usage sites

```csharp
// Pass the registry instance to usage sites by DI, perhaps
public class MyServiceGateway 
{
    public void MyServiceGateway(..., IReadOnlyPolicyRegistry<string> registry, ...)
    {
       ...
    } 
}
```

Other patterns are of course possible: for example, a `PolicyRegistry` instance could be exposed as a thread-safe singleton, allowing it to be used as an ambient context.

For those who want to enforce separation of registry population (typically at startup) from registry usage, an `IReadOnlyPolicyRegistry<TKey>` interface exists, allowing you to pass a read-only registry to usage sites. 

### Use policies from the registry 

```csharp
var policy = registry.Get<IAsyncPolicy<HttpResponseMessage>>("StandardHttpResilience");
HttpResponseMessage response = await policy.ExecuteAsync<HttpResponseMessage>(...);

// Or:
HttpResponseMessage response = await 
    registry.Get<IAsyncPolicy<HttpResponseMessage>>("StandardHttpResilience")
    .ExecuteAsync<HttpResponseMessage>(...);

// Or:
HttpResponseMessage response = await 
    ((IAsyncPolicy<HttpResponseMessage>)registry["StandardHttpResilience"])
    .ExecuteAsync<HttpResponseMessage>(...);
```

### Further syntax

`PolicyRegistry` exposes further semantics, with standard dictionary-like behaviour:

+ `bool ContainsKey(TKey key)`
+ `bool TryGet<TPolicy>(TKey key, out TPolicy policy)`
+ `int Count`
+ `void Clear()`
+ `bool Remove(TKey key)`.

## Operation

The default implementation is in-memory, backed by `ConcurrentDictionary`.

### What does the key represent?

The default implementation is (intentionally) agnostic about what the string `key` represents, for maximum flexibility.  Users may define their own patterns for string keys.

## Implementing an alternative registry with `IPolicyRegistry<TKey>` 

Polly also exposes an `IPolicyRegistry<TKey>` interface.  You may fulfil this interface with your own implementation.  This could be used, for example:

+ to provide an implementation backed by an alternative store
+ to provide an implementation with a compound `TKey` of some kind.
