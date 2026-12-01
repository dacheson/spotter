# Releasing

Spotter publishes to npm as [`@dcacheson/spotter`](https://www.npmjs.com/package/@dcacheson/spotter).

The package is built by `tsup`: `package.json` exposes the CLI through `bin`, and the public API
is exported from `src/index.ts`. `prepack` builds, and `prepublishOnly` runs typecheck and tests,
so a broken build cannot be published.

```bash
npm run release:check     # typecheck, test, build, pack --dry-run
```

To cut a release:

1. Bump `version` in `package.json` and move the `CHANGELOG.md` entry from Unreleased to that
   version, then merge to `main`
2. Create a GitHub release with tag `vX.Y.Z` on `main`, using the changelog entry as its notes

Publishing the release runs [`.github/workflows/publish.yml`](../.github/workflows/publish.yml).
It checks that the tag matches `package.json`, runs `release:check`, and publishes to npm through
npm trusted publishing, so no npm token or one-time password is involved. Check the result with
`npm view @dcacheson/spotter version`.

The release is the publish step on purpose. v0.2.1 was tagged and released on GitHub but never
published by hand, so for three months npm served a build that was missing its fixes.

One-time setup on npmjs.com: in the package's Settings, under Trusted Publisher, choose GitHub
Actions with owner `dacheson`, repository `spotter` and workflow `publish.yml`.
