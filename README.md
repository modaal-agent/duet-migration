# duet-migration

CombineRIBs coexistence helpers for [Duet](https://github.com/modaal-agent/duet)
adopters — the migration kit a legacy RIBs app adds **for the duration of its
migration and deletes at the end**.

> **Status: pre-release, current line 0.3.0**, pinning Duet `0.7.0` (`exact:`)
> and the frozen [CombineRIBs](https://github.com/modaal-agent/CombineRIBs)
> fork from `2.1.0`. One product, `DuetCombineRIBsMigration`; iOS 16 floor,
> swift-tools-version 6.0. [CHANGELOG.md](CHANGELOG.md) states which framework
> tag each release carries.

## Why a separate repo

SwiftPM resolves package-level dependencies for every consumer regardless of
which products they link. If these helpers lived inside the core Duet package,
every Duet consumer — greenfield apps included — would fetch and pin the frozen
CombineRIBs fork forever. Keeping them here keeps the core package's dependency
graph RIBs-free, and makes the migration itself visible as a single dependency
edge: add this package to start, delete the dependency to finish.

(SwiftPM also resolves one URL package per repository root, so this could never
ride along inside the `duet` repo anyway.)

## What's inside

- **`DuetCombineRIBsMigration`** — `InteractorScope.adopt(_ worker:)`: runs a
  Duet `Working` inside a CombineRIBs Interactor's active bracket (activation
  starts `run()`, deactivation cancels it), so workers convert one at a time
  while Routers still stand. One source file; receipt-tested against a real
  `Interactor` — four bracket receipts on an iOS simulator destination, since
  CombineRIBs is UIKit-bound and there is no host (macOS) lane.

  Note the deliberate deviation from the Duet-native bracket: RIBs re-fires
  the bracket per activate cycle, so re-activation re-enters `run()` on the
  same instance; `StoreHost.adopt` is one-instance-per-mount instead.

The dual-import discipline travels with the shim: CombineRIBs exports
`Working`/`Worker` too, so a file that imports CombineRIBs must never utter the
bare `Working` identifier — this module is the single sanctioned exception and
module-qualifies both sides.

## Migration recipes

Recipes live in [docs/](docs/), one page per recipe:

- **[docs/port-or-delete.md](docs/port-or-delete.md)** — what each legacy
  RIBs shape becomes on the Duet side: the Dependency/Component/Builder triad
  ports (it is the migration's destination), the Router deletes, the
  Interactor's logic moves into a `ViewShell`, and the RIBs `Worker` ports
  through this package's shim.

## Consuming

```swift
dependencies: [
  .package(url: "https://github.com/modaal-agent/duet-migration.git",
           .upToNextMinor(from: "0.3.0")),
],
targets: [
  .target(name: "App", dependencies: [
    .product(name: "DuetCombineRIBsMigration", package: "duet-migration"),
  ]),
]
```

This package resolves `duet` by URL at an exact tag. Pre-1.0 minors are
breaking by family convention, so moving to a newer framework tag is a
deliberate re-pin commit here — `0.3.0` pins `duet` `0.7.0`, and
[CHANGELOG.md](CHANGELOG.md) states which framework tag each release carries.

Pin this package and the framework in one change. SwiftPM version-solves an app
tree and every package it reaches as one graph, so an app declaring both `duet`
and `duet-migration` fails to resolve — before compiling anything, including
targets that link neither package — when the two name different framework tags.

## Layout and building

```
Package.swift                          the manifest at the repo root; duet at an exact tag, CombineRIBs
Sources/DuetCombineRIBsMigration/      CombineRIBsWorkerShim.swift — the whole shim
Tests/DuetCombineRIBsMigrationTests/   the four bracket receipts
docs/                                  port-or-delete.md
```

The tests need a simulator host: open the package in Xcode, or drive
`xcodebuild test` at the package root, with an iOS simulator destination.
The repo carries no CI workflow; the receipts are run locally before a tag,
and each changelog entry records the resolved set they passed against.
[CONTRIBUTING.md](CONTRIBUTING.md) states the rules every PR is reviewed
against.

## License

MIT — see [LICENSE](LICENSE).
