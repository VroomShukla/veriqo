# Releasing Veriqo

This guide is for maintainers. It covers versioning, changelog maintenance, Git tags, GitHub Releases, and npm publication.

## Current release status

Veriqo 0.1.0 is the first public release, planned for 2026-12-29.

Completed:

- Release preparation is complete.
- Release-blocking repository settings are configured: the `Protect main` ruleset with pull-request, deletion, force-push, and strict required status checks; the `Protect release tags` ruleset; and private vulnerability reporting.
- `package.json` and `package-lock.json` use version 0.1.0, and `CHANGELOG.md` has the dated release entry.
- User-facing release-status documentation and `test/docs.test.js` are updated for the planned release.
- PR #5 has been merged into `main` as merge commit `20cf5d9902538be7ec6855e2458a6c20ea6c58cc`.
- All required CI checks passed on PR #5.

Pending release gates:

- Complete the post-merge verification and package inspection steps in the release checklist on `main`.
- Create and push the annotated `v0.1.0` tag on the release commit.
- Create a draft GitHub Release from that tag.
- Publish Veriqo 0.1.0 to npm.
- Publish the final GitHub Release.

The release is not complete until the post-merge verification, package inspection, annotated tag, draft GitHub Release, npm publication, and final GitHub Release publication are done. Do not tag, create the GitHub Release, or publish to npm before the post-merge verification and package inspection pass.

## Versioning policy

- Use Semantic Versioning.
- Before 1.0.0, bump the minor version for new features and breaking changes, and bump the patch version for backward-compatible fixes.
- Declare 1.0.0 only when CLI commands, JSON shapes, error codes, configuration schema, and local storage formats are considered stable.
- After 1.0.0, use standard Semantic Versioning.
- Use prerelease versions such as `0.2.0-rc.1` for release candidates. Publish prereleases under the npm `next` channel. Publish stable versions under `latest`.
- Keep `HOOK_RUNTIME_VERSION` separate from the package version. Increment it only when generated hooks must refresh, as [Contributing](CONTRIBUTING.md) requires.

## Changelog rules

- Follow Keep a Changelog categories: Added, Changed, Fixed, Security, Deprecated, Removed.
- Use ISO dates in release headings.
- Keep entries user-facing. Do not include internal-only refactors, secrets, or machine-specific paths.
- The release PR sets the planned release date in the current `CHANGELOG.md` heading. The 0.1.0 entry uses `## 0.1.0 - 2026-12-29`.
- After the release, add an empty `## Unreleased` section at the top for future changes.
- Do not claim that a version is published before its npm package and GitHub Release are published.

## Tags, GitHub Releases, and npm versions

- Use the same version everywhere: `package.json` `X.Y.Z`, `package-lock.json` `X.Y.Z`, `CHANGELOG.md` `## X.Y.Z - YYYY-MM-DD`, npm `veriqo@X.Y.Z`, Git tag `vX.Y.Z`, and GitHub Release tag `vX.Y.Z`.
- The tag and npm package must come from the same reviewed commit on `main`.
- Do not move or reuse a tag or an npm version. npm versions are immutable.
- Publish stable versions with the npm `latest` channel. Use `next` only for prereleases.
- Mark prerelease GitHub Releases as pre-release.
- Keep release publishing manual until a separate approved task adds trusted publishing. Do not store an npm token in the repository.

## Release documentation

The release PR must update release-status wording in user-facing documentation and the tests that check it. The documentation must state that Veriqo 0.1.0 is the first public release, planned for 2026-12-29, without claiming that npm publication or the GitHub Release has happened.

User-facing release-status files updated for 0.1.0:

- `README.md`: release status and install instructions for the upcoming npm release.
- `docs/quickstart.md`: release status and install instructions for the upcoming npm release.
- `docs/upgrading.md`: release status and update instructions for the upcoming npm release.
- `CHANGELOG.md`: release heading and current release-status wording.
- `SECURITY.md`: supported-version status for the upcoming release.
- `SUPPORT.md`: publication status and source-checkout instructions before publication.
- `CONTRIBUTING.md`: publication status. Keep the standing rule that contributors do not create tags, GitHub Releases, or npm publications.
- `RELEASING.md`: the "Current release status" section and release checklist.
- `test/docs.test.js`: assertions for release documentation.

Historical release documentation must be preserved. This includes changelog entries and dated headings for released versions, published release notes, and conditional guidance for future releases, such as the rollback steps in this guide. Do not remove or rewrite those statements when you update release-status documentation.

## Release checklist

### Completed in the release PR

1. Code of Conduct enforcement contact is filled in. Release-blocking repository settings are configured: the `Protect main` ruleset with pull-request, deletion, force-push, and strict required status checks; the `Protect release tags` ruleset; and private vulnerability reporting.
2. `package.json` and `package-lock.json` are at version `0.1.0`.
3. `CHANGELOG.md` has the dated heading `## 0.1.0 - 2026-12-29`. Existing release notes and historical entries are preserved.
4. User-facing release-status documentation is updated in `README.md`, `docs/quickstart.md`, `docs/upgrading.md`, `CHANGELOG.md`, `SECURITY.md`, `SUPPORT.md`, and `CONTRIBUTING.md`, with no claim that npm publication or the GitHub Release has happened. `RELEASING.md` and `test/docs.test.js` are updated to match.
5. Local validation passes: `npm run build`, `npm test`, `npm run test:offline`, `npm run test:package`, `git diff --check`, and `npm pack --dry-run --json` package review.

### Completed merge gates

6. The prepared changes were committed on the `release-0.1.0` branch, and release PR #5 was opened. All required CI checks passed on the release commit. The release PR was reviewed and merged into `main` as merge commit `20cf5d9902538be7ec6855e2458a6c20ea6c58cc` only after those checks passed.

### Pending after merge

7. From a clean checkout of the release commit on `main`, confirm `git status` is clean and the required CI checks for that commit passed.
8. Run `npm pack --json` and inspect the tarball. Confirm it excludes `test/`, `.github/`, `.agent-qa/`, `sources/`, local state, lockfiles, and secrets. Confirm a clean install reports the expected version.
9. Create an annotated tag on the release commit:

   ```sh
   git tag -a vX.Y.Z -m "Veriqo vX.Y.Z"
   git push origin vX.Y.Z
   ```

10. Create a draft GitHub Release from that tag. Use title `Veriqo X.Y.Z` and write notes from the changelog. Keep the release as a draft while npm is verified.
11. Log in to npm with two-factor authentication. Two-factor authentication is required at this npm publishing stage. Publish from the clean tagged checkout:

    ```sh
    npm publish --access public
    ```

    Do not publish from a dirty tree or another commit. Do not store npm credentials in the repository.
12. Verify the registry entry and a clean install:

    ```sh
    npm view veriqo@X.Y.Z version dist.tarball dist-tags
    ```

    Confirm the installed `veriqo --version` output matches `X.Y.Z`.
13. Publish the GitHub Release draft. Confirm the tag, notes, and release status.
14. After successful npm and GitHub Release publication, remove or update all future-release wording. Update `README.md`, `docs/quickstart.md`, `docs/upgrading.md`, `SECURITY.md`, `SUPPORT.md`, and `CONTRIBUTING.md` to describe the published release. Add an empty `## Unreleased` section at the top of `CHANGELOG.md` and update its release-status wording. Update the "Current release status" section and release-documentation guidance in `RELEASING.md`. Update the release-status assertions in `test/docs.test.js`.
15. Run a final repository-wide search across all tracked documentation, community-policy files, and documentation tests, including `RELEASING.md`, for remaining future-release wording. Search for `planned for 2026-12-29`, `Until publication`, `Until npm publication`, `after npm publication`, `after publication`, `not yet`, `not published`, `not tagged`, `not released`, `unpublished`, and `planned first public release`. Confirm no outdated user-facing release-status notices remain. Do not treat matches in this checklist or other intentional maintainer instructions as user-facing notices. Ignore matches in historical release documentation and conditional guidance for future releases. Update the tests that check release status.

## Release notes

Each GitHub Release should contain:

- A short summary of user-visible changes.
- Highlights and notable fixes.
- Install and upgrade notes, including hook refresh steps when needed.
- Breaking changes and migration notes.
- Security notes when relevant.
- Known limitations.
- A link to the full changelog and npm package.

Start from `CHANGELOG.md`. The `.github/release.yml` file categories help shape generated draft notes, but final notes stay manually edited. Do not publish raw commit lists unchanged.

## Rollback

- If a published npm version is faulty, deprecate it with `npm deprecate` and publish a patch version.
- Do not delete or move a published tag.
- If a draft release has not been published and npm has not been published, correct the draft before release.
- Add a GitHub Release note or a new patch release that explains the fix.
