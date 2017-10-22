Today's cloud-based, microservice-based or internet-of-things applications often depend on communicating with other systems across an [unreliable network](https://en.wikipedia.org/wiki/Fallacies_of_distributed_computing).  Such systems can be unavailable or unreachable due to transient faults such as network problems, timeouts, subsystems being offline, under load, or otherwise non-responsive.  

The [resilience policies offered by Polly](https://github.com/App-vNext/Polly#resilience-policies) provide a range of **reactive** and **proactive** strategies for dealing with transient faults and for promoting resilience and stability.  

## Handling transient faults with retry and circuit-breaker

Transient faults are errors whose cause is expected to be some temporary condition such as temporary service unavailability or network connectivity issues.   

### Retry

[Retry](https://github.com/App-vNext/Polly/wiki/Retry) allows callers to retry operations in the expectation that many faults are transient ones which may self-correct: the operation may succeed if retried, possibly after a short delay.  

[Waiting between retries](https://github.com/App-vNext/Polly#wait-and-retry) allows faults time to self-correct, and practices such as [exponential backoff](https://github.com/App-vNext/Polly/wiki/Retry#exponential-backoff) and [jitter](https://github.com/App-vNext/Polly/wiki/Retry#jitter) help schedule retries to prevent them becoming sources of further spikes in load.

### Circuit-Breaker

While retrying plays for success, faults do arise where retries are not likely to succeed or may be counter-productive - for example, where a subsystem is completely offline, or may be struggling under load.  In such cases additional retries may be inappropriate, either because they have no chance of succeeding, or because they may just place additional load on the called system.  
 
A further ramification is that a caller which is unable to detect that a downstream system is unavailable, may itself queue up large numbers of requests and retries which have no chance of succeeding.  Resources in the caller may become exhausted or excessively blocked waiting for replies which will never come; these could, in the worst case, consume so much resource that the caller in turn fails - causing an upstream-cascading failure.
  
 
Callers thus need a way to detect, and react, when a downstream system's faulting is _not_ transient.  [Circuit Breaker](https://github.com/App-vNext/Polly/wiki/Circuit-Breaker) presents a strategy for this.  A circuit breaker detects the level of faults in calls placed through it.  If faults exceed some threshold, the circuit breaks (opens).  While open, calls placed through the circuit, rather than being actioned, fail fast, throwing an exception immediately without attempting the call at all.  This both protects a significantly faulting downstream system from extra load, and allows the upstream system to avoid placing calls which are unlikely to succeed.  Failing fast to the caller usually promotes a better user experience, and as a side benefit, network traffic is reduced.     

After a configured period, the circuit moves to a half-open state, where the next call will be treated as a trial to determine the downstream system's health.  On the basis of this trial call, the breaker decides whether to close the circuit (resume normal operation) or break again.

The analogy is with a circuit-breaker in electrical wiring: significant faults will 'trip' the circuit, protecting systems governed by the circuit.  

## Promoting resilience through a proactive, stability-oriented strategy

Retry and circuit-breaker are primary strategies for making systems resilient to transient faults, but both are **reactive** in the sense that they react once the failure response to a call has been received.   

What though if that response never comes - or is so delayed that we do not wish to continue waiting?  And what if that delay in itself could be the cause of problems?  For high-throughput systems, these can be additional issues to consider.  In a high-throughput system, many calls could be put through to a recently-failed system, before the first timeout arrives.  For example, with 20 calls/second to a downstream system on which a 15-second timeout is imposed, 300 calls could be in flight in parallel (assuming no other limitations) before the first timeout is received.  A circuit-breaker will react to this scenario as soon as sufficient failures are received, but a resource bulge can certainly occur before then.

**Timeout**, **Bulkhead** (facilitating **load segregation and shedding**) and **Caching** (forthcoming)  offer **preemptive** and **proactive** strategies which increase resilience for such high-throughput systems by explicitly managing load to promote stability.

### Timeout

[Timeout](https://github.com/App-vNext/Polly/wiki/Timeout) allows callers to walk away from a pending call.  This primary benefit improves resilience (and user experience) by freeing callers when a response no longer seems likely.  However, as the above numerical examples show, timeouts (and choice of timeouts) can also have a significant influence on resource consumption in a high-throughput system.  

Ultimately, the blocking up of threads or connections, or the memory those pending calls consume, is often the cause of further failure in a faulting scenario.  In a high-throughput system, consider how long you want to let your pending calls consume those resources.  

### Bulkhead

Excessive load is a primary cause of system instability and failure.  Building resilience thus involves explicitly managing that load.  Excessive load can be caused by genuine external demand (for example user traffic), but also, as described previously, by faulting scenarios, where large numbers of calls back up and threaten resource starvation.   

[Bulkhead](https://github.com/App-vNext/Polly/wiki/Bulkhead) strategies promote stability by directly managing load and thus resource consumption.  The Polly Bulkhead is a simple parallelism throttle: it limits parallelism of calls placed through it, with the option to queue and/or reject excess calls.

A **bulkhead** is a section of a ship which can be sealed off from others, such that if the ship is holed in one place, that bulkhead section can be sealed, other sections will not flood, and the whole ship will not sink.  Similarly, placing a bulkhead policy - a parallelism limit - around one stream of calls, limits the resource that stream of calls can consume, such that if that stream faults, it cannot consume all resources in the host and bring down the whole host.

More than one Bulkhead policy can be used in the same process to achieve **load segregation** and **relative resource allocation**.  The check-out lanes of supermarkets/grocery stores are a good metaphor: there are often separate lanes for "baskets only"/"8 items or fewer" as opposed to full shopping carts; two lanes might be allocated to "baskets only" and six to full carts.   The segregation allows those with "baskets only" to always check-out quickly, not wait behind full carts; separate bulkhead policies can provide similar resource/prioritisation benefits for different operations.   

More than one kind of operation can also share the same bulkhead. Airline check-in typically offers different kinds of check-in desk, but one kind of desk (one bulkhead) might cater for multiple classes of demand (economy, and bronze card holders), while another caters for others (first class, silver and gold card holders).

Bulkhead policies can also be used to **proactively shed load** (reject calls) beyond a certain limit.  Why actively reject calls, when the host might yet have more capacity to service them?  The answer is it depends [whether you prefer managed or unmanaged failure](http://bravenewgeek.com/take-it-to-the-limit-considerations-for-building-reliable-systems/).  Prescribing explicit limits (while setting those limits to make good utilisation of available resource) enables your systems to fail in predictable, testable ways.  Leaving systems unbounded doesn't mean there isn't a limit: it just means you don't know where it is, and your system is liable to unpredictable, unexpected failure.

**Load shedding** (rejecting calls) is a strong proactive resilience practice in a stability-oriented engineering, pre-empting resource exhaustion, but not of course the only response to growing load.  The bulkhead utilizaation or queue size can also be monitored as a trigger for adding capacity - **horizontal scaling** - just as the supermarket might open extra lanes at times of high demand.

To return to the airline departures hall metaphor: a first response might be horizontal scaling (open another check-in desk), but if capacity was exhausted (all desks in use) and load still excessive (too many people in the departures hall), it would be preferable to shed load proactively in a planned manner (ask some people to queue on the pavement outside) than have no plan, which could lead to an unplanned and potentially more dangerous failure (say, dangerous overcrowding inside the building).

### Cache

Anything that reduces network traffic and overall call latency increases resilience and improves user experience.  [Caching](https://github.com/App-vNext/Polly/wiki/Cache) (forthcoming) provides the ability to not place calls at all - or obtain answers from a nearer-by network resource - if you may know the answer already.  

Caching can be used with multiple caches - in-memory/local caches and distributed caches - in combination.  Polly CachePolicy will support multiple caches in the same call, using [PolicyWrap](https://github.com/App-vNext/Polly/wiki/PolicyWrap).

### Fallback

However well resilience-engineered your system, failures will happen.  [Fallback](https://github.com/App-vNext/Polly/wiki/Fallback) means defining what you will do when that happens: plan for failure, rather than leave it to have unpredictable effects on your system.