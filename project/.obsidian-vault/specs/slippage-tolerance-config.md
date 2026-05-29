---
title: Slippage tolerance configuration
date: 2026-05-18
status: in-progress
---

# Spec: Slippage tolerance configuration

## Goal

Allow operators to configure a per-instrument slippage tolerance that the risk manager enforces before accepting a fill. Orders filled outside the tolerance should be flagged and logged, and optionally rejected.

## Acceptance Criteria

- [ ] A `slippageTolerance` field (in basis points) can be set per instrument in the config
- [ ] The risk manager compares fill price against the order's limit price and emits a `SlippageWarning` event when tolerance is exceeded
- [ ] When `rejectOnExceed` is true, the fill is rejected and the position is not updated
- [ ] Tolerance defaults to 10 bps if not configured
- [ ] All slippage events appear in the audit log with order ID, instrument, and bps deviation

## Out of Scope

- Dynamic tolerance adjustment based on market volatility (future spec)
- UI surface for configuring tolerance (config file only for now)
