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
   version
2. `npm run release:check`
3. `npm login`, then `npm publish --access public`
4. `git tag vX.Y.Z && git push origin vX.Y.Z`, then create the GitHub release from that tag with
   the changelog entry as its notes
5. `npm view @dcacheson/spotter version` and `npx @dcacheson/spotter@latest --help` to verify the
   published artifact

Publish to npm before creating the GitHub release. v0.2.1 was tagged and released on GitHub but
never published, so for three months npm served a build that was missing its fixes.
