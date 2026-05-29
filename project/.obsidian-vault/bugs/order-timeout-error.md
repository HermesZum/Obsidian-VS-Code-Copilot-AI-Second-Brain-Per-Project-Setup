---
title: Order placement times out under high load
date: 2026-05-20
status: fixed
---

# Bug: Order placement times out under high load

## Steps to Reproduce

1. Simulate high-frequency quote updates (> 500 events/sec) in the local dev environment
2. Attempt to place a new order while the event queue is saturated
3. Observe the order gateway response

## Expected Behaviour

The order should be queued and placed within the gateway's configured timeout window (5 s). A warning log should appear if the queue depth exceeds 80 %.

## Actual Behaviour

The order placement call throws a `GatewayTimeoutError` after ~1 s, well before the 5 s limit. No queue-depth warning is emitted.

## Root Cause

<!-- Leave blank until identified -->

## Notes

- Not reproducible with < 200 events/sec
- Suspect the event loop is starved before the timeout ticker fires
- Could be related to the synchronous JSON serialisation step inside `OrderGateway.send()`
