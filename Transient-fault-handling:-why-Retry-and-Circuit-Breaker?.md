Today's cloud-based, microservice-based or internet-of-things applications often depend on communicating with other systems across an _unreliable network_.  Such systems can be unavailable or unreachable due to transient faults such as network problems, timeouts, subsystems being offline, under load, or otherwise non-responsive.  Retry and Circuit Breaker present two different strategies for dealing with this problem.  

## Retry

[Retry](https://github.com/App-vNext/Polly/wiki/Retry) allows callers to retry calls in the expectation that many faults are transient ones which may self-correct: the operation may succeed if retried, possibly after a short delay.

## Circuit-Breaker

Faults do arise, however, where retries are not likely to succeed or may be counter-productive - for example, where a subsystem is completely offline, or may be struggling under load.  In such cases additional retries may be inappropriate, either because they have no chance of succeeding, or because they may just place additional load on the called system.  
 
A further ramification is that a caller which is unable to detect that a downstream system is unavailable, may itself queue up large numbers of requests and retries which have no chance of succeeding.  These in turn consume resources on the caller, and could, in the worst case, lead to a cascading failure.  Resources in the caller may become exhausted or excessively blocked waiting for replies which will never come, and in turn fail.
 
Callers thus need a way to detect, and react, when a downstream system's faulting is _not_ transient.  The [Circuit Breaker](https://github.com/App-vNext/Polly/wiki/Circuit-Breaker) presents a strategy for such situations.  A circuit breaker detects the level of faults in calls placed through it.  If faults exceed some threshold, the circuit breaks (opens).  While open, calls placed through the circuit, rather than being actioned, fail fast, throwing an exception immediately, without attempting the call at all.  This both protects a significantly faulting downstream system from extra load, and allows the upstream system to avoid placing calls which are unlikely to succeed.  

After a configured period, the circuit moves to a half-open state, where the next call will be treated as a trial to determine the downstream system's health.  On the basis of this trial call, the breaker decides whether to close the circuit (resume normal operation) or break again.

The analogy is with a circuit-breaker in electrical wiring: significant faults will 'trip' the circuit, protecting systems governed by the circuit.  