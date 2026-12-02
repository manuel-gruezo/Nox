# Proposal: local MCP session control for LidAwake

This is a discussion proposal for [LidAwake](https://github.com/Vladimir-Podgornyi/LidAwake), not an official feature or release. The goal is to let a local AI client check whether a Mac stay-awake session is active, start a bounded session for a long-running task, and stop the session it started.

## Proposed interface

| MCP tool | Behavior |
| --- | --- |
| `nox_status` | Read the app's current mode and report separately whether the helper state could be confirmed. |
| `nox_start` | Request a named mode with a time limit, using the app's existing safety settings. Refuse if the needed helper is unavailable. |
| `nox_stop` | Stop only the session started by that client. If cleanup cannot be confirmed, report an uncertain result rather than success. |

## Design and safety

A local stdio MCP process would forward requests over an opt-in, same-user Unix socket. LidAwake would remain the sole owner of session state. The bridge would be disabled by default; enabling it would trust other processes running under the same macOS account, not isolate individual apps. No TCP listener, new privileged service, helper installation, or signing bypass is proposed. LidAwake's existing timers, sleep restoration, thermal and battery protections, and helper admission would stay in charge.

The first acceptance test would use an inert backend to exercise tool discovery, status, start, stop, session ownership, and lost replies without changing system power. A separate test on a signed macOS app would be needed to validate actual closed-lid behavior. This fork publishes the proposal only; it adds no MCP implementation and provides no new build or installer.

## Feedback requested

Would an opt-in local interface like this fit LidAwake? In particular, should an initial contribution include closed-lid sessions, or start with read-only status so maintainers can evaluate the interface first?

## License

This proposal is available under the [MIT License](LICENSE). The original LidAwake copyright notice remains in that file.
