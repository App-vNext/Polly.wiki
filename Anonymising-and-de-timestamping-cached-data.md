# Using serializers to anonymise cached data or remove timestamps

`ICacheItemSerializer<TResult, TSerialized>` was introduced into Polly to allow `CachePolicy` to serialize values to storage formats required by individual cache providers.  However, serializers can also be used for manipulating data on the way in to and out of cache, without necessarily transforming the format.  

This can be useful for anonymising content stored in the cache, and ensuring that content served from cache does not present incorrect timestamps.

## Example: `HttpResponseMessage`

A typical example might be if using `CachePolicy` in a call returning `HttpResponseMessage`.  You may in this case want to:

##### Personal data or any data varying with the requester

+ **anonymize** before caching: remove any header information you consider personal to or varying with the original requester (eg Cookie; User-Agent and others); 
+ **re-personalize** (re-create corresponding headers relevant to the later requester) when re-serving an item from cache.  

##### Timestamps

+ **de-timestamp**: remove timestamps before storing in the cache; 
+ **re-timestamp** with current time when returning items from cache

### Implementation 

The simple implementation for this is to make an `ICacheItemSerializer<HttpResponseMessage, HttpResponseMessage>`:

+ the `Serialize(...)` method should anonymise and strip timestamps
+ the `Deserialize(...)` method should re-personalise and re-timestamp.

