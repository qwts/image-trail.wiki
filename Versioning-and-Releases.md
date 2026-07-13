# Versioning and Releases

Image Trail uses Changesets to accumulate release intent on `main`. Product PRs
do not bump the installed extension version directly. A dedicated workflow
creates or updates one ready version PR that consumes accumulated changesets,
updates the changelog, and synchronizes every committed version artifact.

Merging a version PR records the release version in the repository. A separate,
explicitly triggered Release workflow validates that version, creates a tag when
needed, builds a Chrome Web Store-compatible ZIP, and publishes the ZIP plus its
SHA-256 checksum on a GitHub Release. Chrome Web Store upload and publication
remain manual owner operations.

## Version policy

- `package.json` is the Changesets version source.
- `extension/manifest.json` must carry the exact same version.
- The top-level and root-package `package-lock.json` version fields must carry
  the exact same version.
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

The version-policy gate parses each changed changeset. Its frontmatter must
name `image-trail` with a `patch`, `minor`, or `major` bump. Empty or malformed
changesets, `none` bumps, unknown packages, and changesets that omit
`image-trail` fail validation.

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

1. `package.json`, `extension/manifest.json`, and both root
   `package-lock.json` version fields are synchronized and valid.
2. Release-impacting extension diffs have a valid changeset or an explicit
   exemption. A version PR may consume changesets only when the package version
   advances from its base.

The command runs in `npm run ci` and the required `CI` workflow. Builds also
check that `extension/dist/build-info.json` matches the manifest version and
contains a valid local or release mode.

Use these focused commands when diagnosing the gate:

```sh
npm run check:version
npm run check:changeset
npm run build
npm run build:release
npm run package:release
```

`npm run build` writes `mode: "local"` with commit, branch when available, and
the local worktree label. `npm run build:release` writes `mode: "release"` and
sets the worktree field to `null`; commit and branch still identify the source.

`npm run package:release` runs the release build and writes:

- `release/image-trail-vX.Y.Z.zip`
- `release/image-trail-vX.Y.Z.zip.sha256`

The archive contains the contents of `extension/dist`, not the directory itself,
so `manifest.json` and `build-info.json` are at the ZIP root. The packager rejects
version drift, a non-release build identity, unsafe archive paths, symbolic links,
macOS metadata, and an archive whose contents differ from the validated build.
It requires the `zip` and `unzip` commands available on macOS and GitHub's Ubuntu
runners.

## Version PR workflow

Every push to `main` runs `.github/workflows/version-pr.yml`:

1. `changesets/action` finds accumulated changesets.
2. It runs `npm run changeset:version`.
3. Changesets updates `package.json` and `CHANGELOG.md` and consumes the entries.
4. `scripts/sync-manifest-version.mjs` validates the new Chrome-compatible
   version and copies it to `extension/manifest.json` plus both root
   `package-lock.json` version fields.
5. The action creates or updates one ready PR titled
   `chore: version Image Trail`.

The version-PR workflow has no publish command and does not tag, create releases,
approve, merge, or publish the PR. Release creation is owned by the separate
`.github/workflows/release.yml` workflow.

## Reviewing and merging a version PR

Before merging:

1. Confirm the changelog contains the intended accumulated changes.
2. Confirm `package.json`, `extension/manifest.json`, and both root
   `package-lock.json` version fields have the same version.
3. Run `npm run ci`.
4. Run `npm run build:release` and inspect
   `extension/dist/build-info.json` for the expected version and release mode.
5. Merge only when that version is intended to become the repository's release
   baseline.

Merging the version PR does not cut a release. Continue with the explicit release
flow below only when that exact version is intended for distribution.

## Cutting a release

Preferred flow:

1. Merge the ready version PR and wait for required checks on `main`.
2. Open **Actions → Release → Run workflow**.
3. Select `main` and enter the exact `package.json` version without the `v`
   prefix, for example `0.2.4`.
4. The workflow validates `main`, runs `npm run ci`, builds and verifies the
   release package, creates or reuses tag `v0.2.4` at that exact commit, and
   creates the GitHub Release.

The equivalent tag-driven flow is:

```sh
git switch main
git pull --ff-only
git tag -a v0.2.4 -m "Image Trail v0.2.4"
git push origin v0.2.4
```

A pushed tag must exactly match the package/manifest version and its commit must
be on `main`. Otherwise the workflow stops before publishing. Rerunning a release
refreshes the ZIP and checksum assets with `--clobber`; it does not rewrite the
release notes.

While Image Trail's repository status is pre-release, the workflow marks GitHub
Releases as prereleases even though the Chrome manifest uses stable numeric
versions. Removing that marker requires an explicit release-readiness change; it
must not happen implicitly because a version PR merged.

## Downloading or submitting the package

The GitHub Release exposes the exact same ZIP for both uses:

- users can download it, extract it, and load the extracted directory as an
  unpacked extension;
- an owner can upload the ZIP directly in the Chrome Web Store dashboard because
  `manifest.json` is already at the archive root.

Verify a downloaded package with the adjacent checksum file:

```sh
shasum -a 256 -c image-trail-v0.2.4.zip.sha256
```

Do not re-zip the repository or `extension/dist` directory: doing so can add an
extra parent directory or local-development files. Chrome Web Store listing
copy, privacy/data-use answers, permission justifications, screenshots, review
instructions, upload, and publication are tracked separately from release
packaging. The workflow contains no store credentials and cannot submit or
publish the extension.
