# Contributing

## Pull request titles

Pull requests are squash-merged, so the PR title becomes the commit message on
`main` and a line in the release notes. Titles follow
[Conventional Commits](https://www.conventionalcommits.org/):

```
type(scope): summary
```

The scope is optional, the summary is lowercase and in the imperative mood, and
a CI check rejects anything that does not match.

| Type | Use it for |
| --- | --- |
| `feat` | A new capability |
| `fix` | A bug fix |
| `perf` | A performance improvement |
| `revert` | Reverting an earlier change |
| `docs` | Documentation only |
| `refactor` | A change that alters no behavior |
| `test` | Tests only |
| `build` | Build or dependency changes |
| `ci` | Workflow changes |
| `style` | Formatting only |
| `chore` | Anything else |

Add `!` after the type or scope for a breaking change, as in
`feat(extract)!: reject computed property names`, and describe what breaks in the
PR body. The title does not publish anything; see [Releases](#releases).

## Releases

A release is a tag. Push a `vX.Y.Z` tag on a commit on `main`, and the `release`
job in `.github/workflows/release.yml` publishes that version to npm, creates the
GitHub release with generated notes, and attaches the system packages:

```
git tag v0.2.4 <commit on main>
git push origin v0.2.4
```

Here `origin` is `runtimeconditions/ts-rc-profiler`. Push one tag at a time:
GitHub starts no workflow when more than three tags are pushed at once.

Choose the version by [semantic versioning](https://semver.org/): a breaking
change bumps the major version (the minor version while it is `0.x`), a new
capability the minor version, and a fix the patch version. The version comes from
the tag, not from `package.json`. A tag that is not on `main`, or not of the form
`vX.Y.Z`, fails the release.

To retry a failed release, or to check one without publishing, run the workflow
by hand from the Actions tab and choose the tag under "Use workflow from". With
`dry_run` checked (the default), it builds the package and the system packages
and runs `npm publish --dry-run` (unless the version is already on npm), and
publishes nothing. A version already on npm
is not published again, and an existing GitHub release is reused, so a retry
only does what is missing.

Each release also attaches system packages to the GitHub release, built by
`scripts/release-package.py`: a `.deb` and an `.rpm` for each of amd64 and arm64, a
`tar.gz` for Homebrew, the Homebrew formula, and `SHA256SUMS`. The `.deb` and `.rpm` carry
the Node.js release pinned in `distribution/node.lock.json`, so they need nothing else
installed. Update that file when Node.js has a new release. The `packages` job builds
the packages on every pull request and installs them in clean Ubuntu, Debian, and Rocky
Linux containers. To do the same locally, with `nfpm` and Docker installed:

```
python3 scripts/release-package.py --version v0.0.0 --output /tmp/packages
scripts/check-packages.sh /tmp/packages
```

After the release, the `notify-homebrew` and `notify-linux-packages` jobs tell the
homebrew-tools and packages repositories. They need the `package-distribution`
environment and a `HOMEBREW_REPO_DISPATCH_TOKEN` secret, and skip with a notice when
the token is missing.

## Local checks

```
npm ci
npm test
npm run build
```

## Test fixtures

`test/fixtures/node_modules` holds the resources of two real generated binding
packages, `@runtimeconditions/common-integrations` and
`@runtimeconditions/env-configuration`, produced by `ci/generate-typescript.py` in
`runtimeconditions/extensions` against core profile schema 0.4.0. Only the files an
installed package carries are copied: `package.json`, the file manifest, and the
`runtimeconditions/` resources. Refresh them together, and the expected profiles under
`test/fixtures/expected` only after reviewing the change. Each workload under
`test/fixtures/workloads` either has an expected profile or is a named rejection in
`test/profiler.test.ts`.

## Maintainer setup

- The release job runs only in `runtimeconditions/ts-rc-profiler`, so a fork or a personal copy never tries to publish.
- Merge with "Squash and merge", using the PR title as the commit message, and
  require the `PR title` and `verify` checks on `main`.
- npm publishing uses trusted publishing, so no npm token is stored. On
  npmjs.com, the package's settings under "Trusted publishing" name GitHub Actions,
  organization `runtimeconditions`, repository `ts-rc-profiler`, and workflow
  `release.yml`. Renaming the workflow file breaks this. Once a release has gone
  through, set "Require two-factor authentication and disallow tokens" there,
  and delete the old `NPM_TOKEN` repository secret.
