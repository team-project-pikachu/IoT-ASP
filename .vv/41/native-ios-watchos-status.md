# Evidence: #41 Native iOS + watchOS status closeout

Date: 2026-12-23

## Status

Scaffolding and alarm/impulse state machine landed via prior PRs (#40, #57, #71).

Remaining residuals (owner-gated):
- Full Xcode.app `xcodebuild` (Studio CLT-only)
- SensorKit entitlement approval (not invented)
- On-device CoreMotion sample wiring verification
- Watch companion on-wrist impulse/alarmState live test

## Invariants preserved

- C1 native iOS A2DP only
- vol_hard_max=100
- Hold/Manual freeze
- No schemaVersion bump
- No keys in public/
- No site PII

## Out of scope

Live HW results, entitlement grants, App Store submission.

This docs slice records the current main/prior-PR state so Project 5 can track residual.
