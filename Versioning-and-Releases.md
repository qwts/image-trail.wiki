# Versioning and Releases

Image Trail uses Changesets to accumulate release intent on `main`. Product PRs
do not bump the installed extension version directly. A dedicated workflow
creates or updates one ready version PR that consumes accumulated changesets,
updates the changelog, and synchronizes the package and extension versions.

Publishing to the Chrome Web Store or GitHub Releases is not automated by this
workflow. Merging a version PR records the release version in the repository;
distribution remains a separate, explicitly authorized operation.

## Version policy

- `package.json` is the Changesets version source.
- `extension/manifest.json` must carry the exact same version.
- Release versions are stable three-component semantic versions such as
  `0.2.0`. Prerelease or build suffixes are not copied into the manifest.
- Chrome's manifest version remains numeric: one to four dot-separated integers,
  each from `0` through `65535`, with no leading zeroes and not all zero.
- Ordinary merges do not bump the package or manifest. They retain the current
  release version and receive fresh development identity at build time.
- Development metadata belongs in `extension/dist/build-info.json`, not in the
  manifest version or `version_name`.

## When a changeset is required

A PR that changes shipping files under `extension/` needs a changeset. The gate
excludes generated `extension/dist/`, tests, component stories, and the
Storybook-only `extension/src/ui/stories/` harness.

Use:

```sh
npm run changeset
```

Choose the semantic bump that matches the release impact:

- `patch` for fixes and compatible user-visible adjustments;
- `minor` for compatible features;
- `major` for intentionally incompatible behavior or data contracts.

The summary becomes a `CHANGELOG.md` entry, so describe the user or operator
impact rather than implementation mechanics.

Tests, documentation, repository automation, and tooling-only changes do not
need a changeset. A refactor under `extension/` that genuinely has no release
impact must use the explicit `no-version-impact` exemption:

- add `no-version-impact` to the PR body or apply that label for CI;
- before a PR exists, include `no-version-impact` in a branch commit message, or
  run the local gate with `VERSION_POLICY_ACK=no-version-impact`.

The exemption is a reviewed assertion, not a substitute for a changeset when
users, permissions, storage behavior, or shipped output change.

## Automated checks

`npm run check:version-policy` enforces both halves of the policy:

1. `package.json` and `extension/manifest.json` are synchronized and valid.
2. Release-impacting extension diffs have a changeset or an explicit exemption.

The command runs in `npm run ci` and the required `CI` workflow. Builds also
check that `extension/dist/build-info.json` matches the manifest version and
contains a valid local or release mode.

Use these focused commands when diagnosing the gate:

```sh
npm run check:version
npm run check:changeset
npm run build
npm run build:release
```

`npm run build` writes `mode: "local"` with commit, branch when available, and
the local worktree label. `npm run build:release` writes `mode: "release"` and
sets the worktree field to `null`; commit and branch still identify the source.

## Version PR workflow

Every push to `main` runs `.github/workflows/version-pr.yml`:

1. `changesets/action` finds accumulated changesets.
2. It runs `npm run changeset:version`.
3. Changesets updates `package.json` and `CHANGELOG.md` and consumes the entries.
4. `scripts/sync-manifest-version.mjs` validates the new Chrome-compatible
   version and copies it to `extension/manifest.json`.
5. The action creates or updates one ready PR titled
   `chore: version Image Trail`.

The workflow has no publish command and does not tag, create releases, approve,
merge, or publish the PR.

## Reviewing and merging a version PR

Before merging:

1. Confirm the changelog contains the intended accumulated changes.
2. Confirm `package.json` and `extension/manifest.json` have the same version.
3. Run `npm run ci`.
4. Run `npm run build:release` and inspect
   `extension/dist/build-info.json` for the expected version and release mode.
5. Merge only when that version is intended to become the repository's release
   baseline.

Chrome Web Store packaging/publishing and GitHub Release creation require their
own documented workflow and authorization; they are not implied by merging the
version PR.
