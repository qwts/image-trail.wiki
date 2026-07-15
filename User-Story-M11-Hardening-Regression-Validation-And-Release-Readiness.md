> Migrated from repository path: `docs/user-stories/m11-hardening-regression-validation-and-release-readiness.md`. Update this wiki page as the canonical source.

# M11: Hardening, Regression Validation, And Release Readiness

**Order:** 11

**Type:** Release gate

**Status:** in progress

## Goal

Prove that the extension is reliable, recoverable, privacy-conscious, and
distributable before removing the repository's pre-release status or treating it
as the primary workflow. This milestone collects evidence and closes blockers; it
does not absorb new feature work.

## Completed foundation

- [x] Required CI covers version policy, lint, formatting, acceptance coverage,
  unit/DOM coverage, build, Storybook, path-filtered E2E, CodeQL, type coverage,
  file-size limits, and product invariants.
- [x] Recents persistence, `queueUpdatedAt` ordering, and Recall queue-producer
  boundaries have executable invariant checks.
- [x] Host access uses action-driven injection plus explicit optional-origin
  grants; broad install-time host access was removed in #57.
- [x] Changesets, synchronized package/manifest/lock versions, release build
  identity, and a rolling version PR were implemented in #387.
- [x] User-visible flows have an acceptance-coverage map and browser/manual test
  guidance.

## Remaining tracked work

- [x] #501 — v0.2.5 verified the automatic version-cut pipeline publishes a
  downloadable and Chrome Web Store-ready ZIP plus SHA-256 checksum.
- [ ] #502 — prepare Chrome Web Store listing assets, privacy/data-use answers,
  permission justifications, public support/privacy links, and reviewer steps.
- [ ] #503 — run the final clean-profile regression and recovery sweep and record
  exact evidence, known limitations, and recovery instructions.
- [ ] #13 — record the M10 React/Vite decision. Deferral is acceptable, but the
  decision gate cannot remain ambiguous when M11 closes.

Defects discovered by #502 or #503 receive focused blocker issues. They are not
fixed by silently expanding those evidence tickets.

## Final regression checklist

Issue #503 owns the execution record for one exact release-candidate commit:

- [ ] clean install and first action-driven injection in Brave/Chromium;
- [ ] upgrade and IndexedDB migration from the most recent practical prior
  version;
- [ ] encrypted export followed by clean-profile import/restore;
- [ ] delete, orphan cleanup, and bounded storage-growth behavior;
- [ ] permission denial, grant, retry, and least-privilege prompts;
- [ ] automation stop, throttling, cancellation, and interruption behavior;
- [ ] bookmarklet parity flows from the extension-port acceptance baseline;
- [ ] intentional behavior differences documented with their rationale;
- [ ] known limitations and actionable recovery steps published;
- [ ] required automated gates pass on the tested commit.

Each row must end as passed, intentionally changed, or blocked by a linked issue.
A chat summary or broad “tested manually” statement is not evidence.

## Store and distribution checklist

Issues #501 and #502 jointly own this boundary:

- [ ] version, manifest, lockfile, changelog, and release build identity agree;
- [ ] release ZIP has `manifest.json` at its root and matches its SHA-256 file;
- [ ] the GitHub Release is marked prerelease while repository status remains
  pre-release;
- [ ] single-purpose, permission, and data-use disclosures match shipped behavior;
- [ ] screenshots, icons, descriptions, category, support URL, and privacy URL are
  ready;
- [ ] reviewer steps require no private maintainer credentials;
- [ ] upload the exact #501 ZIP after the release-readiness checks pass; no
  separate submission approval is required.

Current release automation contains no Chrome Web Store credentials. Complete
store submission and rollout as the next operational steps after the checklist
passes, without a separate approval pause, until dedicated automation owns them.

## Close criteria

M11 and parent issue #14 can close only when:

1. #501, #502, and #503 are complete;
2. #13 records an adopt-or-defer decision;
3. every final checklist row has evidence or a resolved blocker;
4. no open blocker can cause data loss, plaintext key exposure, uncontrolled
   requests, misleading permissions, or unrecoverable migration failure;
5. the exact candidate commit passes required automated gates; and
6. the known-limitations/recovery record is reviewed before release status
   changes.

Server integration, mobile ingestion, photo-library replacement semantics,
vector search, and unrelated feature expansion remain out of scope.
