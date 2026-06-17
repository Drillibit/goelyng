# ADR-001: Project layout

Status: Accepted
Date: 2026-06-14

## Context
We're starting goelyng and need a layout that holds a thin binary entrypoint
plus growing internal code, and will later host more than one binary (worker,
migrate).

## Options considered
- cmd/ + internal/ — entrypoints under cmd/, all real code under internal/.
- flat — everything in the root package, main.go at root.
- pkg/ + cmd/ — like the first, but exposes a public pkg/ for external importers.

## Decision
We chose cmd/ + internal/. The Go compiler enforces an import rule on internal/:
a package there can only be imported by code rooted at the directory containing
internal/ — anyone outside the module gets a compile error. main.go stays thin
(loads config + dependencies, starts the server); all logic lives in internal/,
which keeps it testable since package main is nearly impossible to test.

## Consequences
- internal/ packages can never be imported by other modules.
- Adding a second binary later (cmd/migrate, cmd/worker) is cheap — each is a
  thin main reusing the same internal/ packages.
- Slightly more directory nesting today.
