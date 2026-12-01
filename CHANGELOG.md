# Changelog

All notable changes to Spotter are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/). While it is below 1.0, a minor version can break
compatibility.

## [0.3.0] - 2026-12-01

### Changed

- **Breaking:** Spotter now requires Node.js 22.12 or later. Node 20 reached end-of-life in April
  2026, and commander 15, which the CLI is built on, requires 22.12. CI now tests Node 22 and 24.
- Dependencies: commander 15, ajv 8.20, jiti 2.7. Toolchain: TypeScript 6, tsup 9, vitest 5.
  CLI behaviour is unchanged. Output and exit codes were compared against commander 14.

### Fixed

- The report now resolves each changed screenshot to its scenario by the exact
  (scenario, viewport, locale) tuple from `scenario-plan.json`, not by the longest matching
  prefix. The 0.2.1 fix could attribute `products-default-mobile-en-US` to a separate
  `products-default-mobile` scenario and report the wrong priority with full confidence. Without
  a plan, an ambiguous target now resolves to `unknown` instead of a guess.
- Fallback manifest rows no longer print "Execution scope unknown." when the scope is known.

### Documentation

- Shortened the README's reference sections and added this changelog.
- The design write-up now names the architectural weaknesses: LLM suggestions are deduplicated
  rather than proven reachable, and diffs are not weighted.
- Removed outdated planning documents. The product decisions are kept in
  `docs/planning/PLAN_DECISIONS.md`.

## [0.2.1] - 2026-09-03

Tagged on GitHub but never published to npm. Its changes first reach npm in 0.3.0.

### Added

- Next.js route discovery under `src/app` and `src/pages`, the layout `create-next-app` produces
  with `--src-dir`. Before this, such projects scanned to zero routes.
- CI on Ubuntu and Windows, and a design write-up ([docs/why-spotter.md](docs/why-spotter.md)).

### Fixed

- The report claimed no high-priority diffs when every changed scenario was high priority. Diffs
  are recorded by rendered target (`checkout-default-desktop-en-US`), but the priority lookup
  used the bare scenario id, so every lookup missed and came back `unknown`.
- `examples/fixture-next-ux` can now actually run: it has a root layout and depends on
  `@playwright/test`.

## [0.2.0] - 2026-04-27

### Added

- Trusted and `Possible Additional Impact` sets for `changed`. Files that map cleanly to a route
  select trusted scenarios. Shared-component changes produce a separate, capped set rather than
  being blended in.
- A scenario manifest summary showing route, reason for inclusion, confidence, provenance,
  execution scope and a correction hint for every scenario.
- The `override` command, which writes durable include and exclude corrections into
  `spotter.config.json`.
- Release guardrails: `prepack` builds, `prepublishOnly` runs typecheck and tests, and
  `npm run release:check` checks the packed tarball.

## 0.1.0 – 0.1.3 - 2026-04-19 to 2026-04-21

Initial releases: route discovery with per-framework adapters, AST state scanning, deterministic
scenarios and priorities, Playwright generation, baselines, diffs, Markdown reports and the
optional LLM fallback.

[0.3.0]: https://github.com/dacheson/spotter/compare/v0.2.1...v0.3.0
[0.2.1]: https://github.com/dacheson/spotter/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/dacheson/spotter/releases/tag/v0.2.0
