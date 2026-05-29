---
title: Partial fill edge case in risk manager
date: 2026-05-14
status: fixed
---

# Bug: Partial fill edge case in risk manager

## Steps to Reproduce

1. Place a large market order that the exchange fills in two separate partial fills
2. Observe the risk manager's position size tracking after both fills settle
3. Compare the tracked exposure against the actual filled quantity

## Expected Behaviour

The risk manager should sum all partial fills for the same order ID and treat the total as a single position, keeping exposure calculations accurate.

## Actual Behaviour

On the second partial fill, the risk manager appears to open a second exposure entry instead of merging it with the first. This causes the reported exposure to be roughly double the real position size, which can trigger premature hard-stop logic.

## Root Cause

<!-- Leave blank until identified -->

## Notes

- Only observed when fill events arrive within the same event-loop tick
- May be related to how `OrderTracker.onFill()` deduplicates by order ID
- Worth checking if limit orders are affected, not just market orders
