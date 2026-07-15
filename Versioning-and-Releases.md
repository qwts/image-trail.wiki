# Versioning and Releases

Image Trail uses Changesets to accumulate release intent on `main`. Product PRs
do not bump the installed extension version directly. A dedicated workflow
creates or updates one ready version PR that consumes accumulated changesets,
updates the changelog, and synchronizes every committed version artifact.

Merging a version PR is the release-cut action. The version-cut workflow detects
that synchronized version advance, creates the matching tag, and explicitly
dispatches the Release workflow. Release then validates the tagged source, builds
a Chrome Web Store-compatible ZIP, and publishes the ZIP plus its SHA-256
checksum on a GitHub Release. Chrome Web Store upload and publication follow the
release-readiness checks without a separate approval gate. They remain manual
operations until dedicated automation has store credentials.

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

## Version-cut workflow

Every push to `main` runs `.github/workflows/version-cut.yml`. Its two jobs own
separate halves of the release lifecycle.

While changesets are pending, the version-PR job:

1. `changesets/action` finds accumulated changesets.
2. It runs `npm run changeset:version`.
3. Changesets updates `package.json` and `CHANGELOG.md` and consumes the entries.
4. `scripts/sync-manifest-version.mjs` validates the new Chrome-compatible
   version and copies it to `extension/manifest.json` plus both root
   `package-lock.json` version fields.
5. The action creates or updates one ready PR titled
   `chore: version Image Trail`.
6. Because a PR updated with `GITHUB_TOKEN` does not emit a normal
   `pull_request` workflow run, it explicitly dispatches `ci.yml` onto
   `changeset-release/main`. That dispatch runs the full CI and E2E gates.

The version-PR job has no publish command and does not approve or merge the PR.
Ordinary merges only refresh this rolling PR; they do not cut releases because
the committed package version did not change.

After the version PR merges, the tag job sees a changed `package.json` version
with no pending changesets. It verifies that package, manifest, and lockfile
versions match, creates `v<version>`, and dispatches `.github/workflows/release.yml`
from `main` with that existing tag as input. A tag pushed by `GITHUB_TOKEN` cannot
trigger another workflow, so the explicit dispatch is required rather than a
redundant manual release step.

## Reviewing and merging a version PR

Before merging:

1. Confirm the changelog contains the intended accumulated changes.
2. Confirm `package.json`, `extension/manifest.json`, and both root
   `package-lock.json` version fields have the same version.
3. Run `npm run ci`.
4. Run `npm run build:release` and inspect
   `extension/dist/build-info.json` for the expected version and release mode.
5. After these checks pass, merge the version PR without waiting for separate
   release authorization. The merge is the release-cut action and publishes the
   corresponding GitHub prerelease.

## Cutting a release

Preferred flow:

1. Merge the ready version PR.
2. The `Version cut` workflow verifies the fresh synchronized version and absence
   of pending changesets, creates `v0.2.4`, and dispatches `Release`.
3. `Release` checks out that tag, verifies its commit belongs to `main`, runs
   `npm run ci`, builds the package, and creates or refreshes the GitHub Release.
4. Verify the run, downloadable ZIP, and adjacent checksum before distribution.

Manual recovery for an existing tag uses **Actions → Release → Run workflow**
from `main` with the full tag, including the `v` prefix. Recovery does not create
a tag and Release still checks out the supplied tag rather than the dispatching
branch. Use **Actions → Version cut → Run workflow** when the synchronized current
version was never tagged; its recovery path creates the missing tag and dispatches
Release.

The human-tag fallback is:

```sh
git switch main
git pull --ff-only
git tag -a v0.2.4 -m "Image Trail v0.2.4"
git push origin v0.2.4
```

A supplied or pushed tag must exactly match the package/manifest version and its
commit must be on `main`. Otherwise the workflow stops before publishing.
Rerunning a release refreshes the ZIP and checksum assets with `--clobber`; it
does not rewrite the release notes.

While Image Trail's repository status is pre-release, the workflow marks GitHub
Releases as prereleases even though the Chrome manifest uses stable numeric
versions. Removing that marker requires an explicit release-readiness change;
automatic version-cut orchestration does not promote repository release status.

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
publish the extension, so complete those operational steps manually after the
release-readiness checks pass; no additional approval is required.
