# Liveness and Control-Flow Patterns

STRIDE covers security threats from external actors but misses a class of self-inflicted failures: systems that freeze, spin, or starve themselves through internal control flow defects. These are not security vulnerabilities — they are **availability killers** that make the system unresponsive.

A busy loop doesn't just waste CPU — it blocks the event loop, prevents HTTP responses, makes signal handlers unreachable (SIGTERM ignored), and causes log files to grow at GB/s. The system appears "hung" with no error message.

## Pattern-Specific Questions

When the spec describes any of these patterns, ask the corresponding questions:

| Pattern in Spec | Liveness Questions |
|-----------------|--------------------|
| **Polling loop / consumer loop** | Does every branch path in the loop yield control (await, sleep, or exit)? A single synchronous `continue` without yield creates a busy loop that blocks the event loop and makes the entire process unresponsive. |
| **Shared work queue with filtered consumer** | How does the consumer skip items it can't handle? If it claims an item, rejects it, releases it back, and immediately re-claims — that's a deterministic infinite loop. The spec must specify whether filtering happens at the query level (safe) or post-claim (needs yield + backoff). |
| **Claim-process-confirm pattern** | What happens between claim and confirm if processing is rejected before the async work begins? Pre-processing rejection (wrong type, missing prerequisite) is synchronous and won't naturally yield. |
| **Multiple consumers on same queue** | Beyond concurrent claim races: can a single consumer enter a self-loop by repeatedly claiming and releasing the same item? This is different from a multi-consumer race — it's a single-consumer livelock. |
| **Retry / circuit breaker** | When the circuit breaker trips, does the consumer actually stop polling? When a message is retried, does it go to the back of the queue or get immediately re-claimed by the same consumer? |

## Depth Guidance

- **Light reviews**: Scan for polling loops and note any that lack explicit yield guarantees.
- **Standard and Full reviews**: Trace every loop path and verify each one yields or exits.
