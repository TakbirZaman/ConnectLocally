# Remote Consent Invariant Test

Branch: `commercial/remote-consent-invariants`

## Implemented

Added a Rust regression test proving remote-input permission is monotonic: once a pending request is downgraded to view-only, a later pending update cannot restore input permission; likewise, an active session cannot regain input after the host disables it.

The test confirms that pointer input remains rejected after both attempted escalations.

## Changed file

- `rust/src/remote_session.rs`

## Verification

The Rust test was added but not executed in this session. Run `cargo test` from the `rust` directory.
