# Rnpm

**Design only.** Rnpm is a proposed Rust package catalog and migration tool for teams moving selected npm dependencies to Rust. No executable, registry, published packages or npm compatibility claims exist in this repository.

## Execution model

The package service runs natively on Hyper + Tokio without WASM. Start with a local catalog and a reproducible lockfile for individuals. Teams can share an approved catalog via trusted GraphQL operations through Cosmo or generated ConnectRPC. Keep one backward-compatible schema and exclude REST.

The consuming application chooses delivery. A form can work as HTML alone. A slow chart interaction can use a Reaxt Signals island while the server persists only the final selection. A typed JavaScript adapter remains an option under review for browser-only editors.

## First decision

Compare a native form, an optional modal and a browser editor. Record behavior, accessibility, download size and maintenance cost. Start with reviewed Rust ports. Decide the scope of wrappers and package resolution after these trials.

[DESIGN.md](DESIGN.md) · [PORTING.md](PORTING.md) · [POLICY.md](POLICY.md) · [AGENTS.md](AGENTS.md)

## Open choice

Rust ports give control over dependencies but require ongoing parity work. Typed JS adapters preserve browser features but introduce a second runtime.

**Trial proposal** — Keep the package service native. Compare Rust forms and an isolated editor adapter on accessibility, transfer size and update effort before allowing exceptions.

## Automatic updates with aruaru-llm

After acceptance, serve Rnpm through open-easy-web at https://easy-web.tokyo/rnpm. This is a design proposal. Check opted-in dependencies daily and automatically apply approved patches after aruaru-llm review and reproducible tests. Rnpm upgrades and package publication require separate approval.
