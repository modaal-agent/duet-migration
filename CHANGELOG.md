# Changelog

## [0.3.1] — 2026-12-05

The Duet framework pin moves to `0.7.1`. No API change, no behavior change and
no source edit in `DuetCombineRIBsMigration`.

### Changed — the framework pin moves to `0.7.1`

`exact: "0.7.1"` in `Package.swift`, with `Package.resolved` regenerated. Duet
`0.7.1` changes `DuetTesting`'s `WorkerTester` only: `finish()` waits until the
worker's `run()` returns, bounded by time. This package names only
`DuetShells.Working` and `CombineRIBs.InteractorScope`, so the shim compiled
against the new framework unchanged.

Verified before the cut on the iOS simulator lane (Xcode 27.2, iOS 27.2): the
library and the test target build against the new pin and the four bracket
receipts pass (resolved set: duet `0.7.1`, CombineRIBs `2.2.0`).

An adopting app moves both pins in one change: a tree that declares `duet` and
`duet-migration` cannot take Duet `0.7.1` while pinning `0.3.0` here.

## [0.3.0] — 2026-08-30

The Duet framework pin moves to `0.7.0`. No API change, no behavior change and
no source edit in `DuetCombineRIBsMigration`.

### Changed — the framework pin moves to `0.7.0`

`exact: "0.7.0"` in `Package.swift`, with `Package.resolved` regenerated. Duet
`0.7.0` makes the kernel's `Store` a `HostedObservation`, so
`StoreHost.adopt(_:)` takes a store. This package holds no kernel store and
names only `DuetShells.Working` and `CombineRIBs.InteractorScope`, so the shim
compiled against the new framework unchanged — this cut carries no source edit,
which is the receipt the framework change was owed.

Verified before the cut on the iOS simulator lane: the library and the test
target both build against the new pin and the four bracket receipts pass
(resolved set: duet `0.7.0`, CombineRIBs `2.2.0`).

**An adopting app moves both pins in one change.** SwiftPM version-solves an app
tree and every package it reaches as ONE graph, and this package holds the
framework with `exact:` too. An app that declares `duet` and `duet-migration` in
the same project therefore cannot take Duet `0.7.0` while pinning `0.2.0` here:
resolution fails before anything compiles, including targets that link neither
package. The constraint runs the other way too, and is the reason this release
exists — a tree cannot move to Duet `0.7.0` while pinning `0.2.0` here.

One item to read before moving that pin, from the framework's own changelog: a
module declaring its own `extension Store: HostedObservation`, or its own
`cancel()` on `Store`, now collides with the framework's. Delete the local
declaration.

## [0.2.0] — 2026-08-27

The Duet framework pin moves to `0.6.0`. No API change and no source edit in
`DuetCombineRIBsMigration`.

### Changed — the framework pin moves to `0.6.0`

`exact: "0.6.0"` in `Package.swift`, with `Package.resolved` regenerated.
`DuetShells` gained `AnyActionHandler` and an extended `Relay` between `0.2.1`
and `0.6.0`; the surface this package touches — `Working` and `InteractorScope`
— is unchanged, so the shim compiles as-is. Verified on the iOS simulator lane:
the library and the test target both build against the new pin (resolved set:
duet `0.6.0`, CombineRIBs `2.2.0`).

Consumers upgrading take the new `duet` pin with it: the framework is pinned
exactly here, so this release is the deliberate re-pin commit the manifest
comment calls for.

### Added — the test-double placement rule

`CONTRIBUTING.md` states where a test double lives: in the one test target that
uses it, or — when it is shared across targets or with consumers — in a
test-support library product that only test targets link. A `#if DEBUG` gate
keeps a double out of release binaries, not out of the module's API surface or
its compile graph, so the rule states placement rather than gating.

## [0.1.0] — 2026-08-17

**This is a `0.x` line.** Minor releases may break API while the package
stabilises; patch releases stay source-compatible. Pin with
`.upToNextMinor(from:)` rather than `from:` — SwiftPM reads `from: "0.1.0"` as
`0.1.0 ..< 1.0.0`, which would accept a breaking `0.2.0` without asking.

- Initial package: one library product, `DuetCombineRIBsMigration`, carrying
  `CombineRIBs.InteractorScope.adopt(_ worker:)`. It runs a Duet `Working`
  inside a CombineRIBs Interactor's active bracket — activation starts `run()`
  in a dedicated task, and deactivation, or cancelling the returned
  `AnyCancellable`, cancels it — so a legacy app converts its workers one at a
  time while Routers still stand. Hold the token like any `cancelOnDeactivate`
  sink.
- One deliberate deviation from the Duet-native bracket, stated at the method:
  RIBs re-fires the bracket on every activate cycle, so re-activation re-enters
  `run()` on the SAME instance. `run()` bodies keep their machinery in locals
  (the `untilCancelled()` shape) and re-entry is fresh by construction.
- iOS 16 floor. CombineRIBs is UIKit-bound, so the receipts run on an iOS
  simulator lane rather than a host `swift test` lane.
- The framework is an exact URL pin —
  `https://github.com/modaal-agent/duet.git`, `exact: "0.2.1"` — with
  `Package.resolved` committed, so the package resolves from anywhere rather
  than only from a sibling checkout layout.
- `docs/port-or-delete.md`: what each legacy RIBs shape becomes on the Duet
  side — the Dependency/Component/Builder triad ports, the Router deletes, the
  Interactor's logic moves into a `ViewShell`, and the RIBs `Worker` ports
  through this package's shim.
