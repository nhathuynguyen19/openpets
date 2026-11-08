# Agent Guidelines

Commits should use conventional commits.

Examples:

```text
feat: add pet adoption search
fix: handle empty pet profile response
docs: add agent contribution guidelines
style: format Swift files with swift-format
refactor: split pet loading logic into PetService
test: add adoption flow unit tests
chore: update Swift package dependencies
build: require Swift 6 toolchain
ci: run swift test on pull requests
perf: cache rendered pet thumbnails
feat(auth): add Sign in with Apple
fix(api): retry transient network failures
feat(api)!: replace legacy pet response model
```

## Linux Debian Package Workflow

When asked to build or build-and-install the Linux `.deb`, use the current
checkout/worktree as the source; do not switch branches or use a stale package.

1. Check the installed version with `dpkg-query -W -f='${Version}\n' openpets`
   and choose a Debian-compatible package version that sorts newer than it.
2. Build outside the repository so artifacts do not dirty the checkout:
   `bash scripts/package-linux.sh VERSION /tmp/opencode/openpets-debs`.
3. Inspect the resulting package with `dpkg-deb -I PACKAGE.deb` and simulate
   installation with `apt-get -s install PACKAGE.deb` before installing.
4. Before running any `sudo apt install PACKAGE.deb`, show the exact package and
   command and obtain explicit user confirmation. Do not install, publish, or
   upload the package without that authorization.
5. After installation, verify the installed version with `dpkg-query` and check
   the launcher with `openpets --help`. Do not change user settings or stop an
   already-running OpenPets process as part of installation.

For build-only requests, stop after package inspection; do not ask to install.

## Approved Main and Linux Release Workflow

The single source of truth for Linux CI and `.deb` releases is
`.github/workflows/linux.yml`. Do not add a separate Linux release workflow.
It runs tests and builds/inspects the Debian package on pull requests, pushes to
`main`, manual dispatches, and `linux-v*` tag pushes. Only a `linux-v*` tag run
publishes a GitHub Release: `publish-release` depends on the successful
`test-and-package` job, downloads that job's tested artifact, verifies the tag
and package metadata, and uploads the `.deb`. The publish job alone has
`contents: write`; ordinary CI remains read-only. `.github/workflows/release.yml`
is a separate macOS release workflow, not the Linux release source.

Run a release only after the user explicitly approves the feature and asks to
commit/push it to `main` and publish a tagged release. Never commit, push, tag,
or publish merely because implementation or local tests are complete.

1. Review `git status` and the complete diff. Include only approved changes and
   preserve unrelated or untracked work. Run relevant project tests and the
   Linux/GTK checks used by `linux.yml`.
2. Check the installed Debian version (when available) and existing Linux
   releases/tags. Choose a unique Debian-compatible version that sorts newer
   than the installed package and intended upgrade target. The tag format is
   `linux-vX.Y.Z` (for example, `linux-v0.1.4`); the workflow strips
   `linux-v` from a tag and uses the remainder as the `.deb` version for that
   tag run. Manual dispatch uses its input version and does not publish a
   release. Never reuse an existing release version or overwrite/force-move a
   tag.
3. Confirm `linux.yml` has the tag trigger and conditional publish job, derives
   the package version from the tag, and verifies the package before publishing.
   Keep build/test and publish in this workflow; do not create another Linux
   release workflow. Validate workflow syntax and package configuration.
4. Commit only the approved changes with a Conventional Commit message and push
   to `origin/main` without force-pushing. Wait for the Linux workflow run on
   that exact main commit to finish successfully before creating the release tag.
5. Create an annotated `linux-vX.Y.Z` tag at the green commit and push it. Wait
   for the tag-triggered `Linux` workflow; both `test-and-package` and
   `publish-release` must succeed. A successful build job alone does not mean
   the release has been published.
6. Verify the GitHub Release for that exact tag is not a draft and contains the
   expected asset `openpets_X.Y.Z_all.deb`. Download or inspect the asset and
   confirm `dpkg-deb -f` reports `Package: openpets`, the exact tag version, and
   `Architecture: all` before reporting success.
7. If a workflow fails, inspect its job/log and fix the root cause. For a
   main-branch failure, commit/push the fix and wait for green CI before tagging.
   For a tag-run infrastructure failure, rerun that run; do not blindly rerun
   deterministic failures. Never move an existing tag. If a tag-run code or
   workflow defect requires a different commit, fix and validate on `main`,
   then use a new, unused version/tag rather than force-updating the old tag.
   If blocked by permissions, unavailable secrets, or an external outage,
   report the blocker instead of claiming success.

This project uses Swift 6.

## Coding Style

We use Swift 6.x:

- All code should be modern Swift 6 friendly.
- Respect separation of concerns. Prefer dedicated classes for business logic, UI, and other responsibilities.
- Create new files when needed. We prefer more small files over a few large files.
- Respect the DRY principle and avoid code duplication.
- Use actors when appropriate.
- Avoid `Timer`, DispatchQueue-based concurrency models, and `NSLock`. Prefer async/await, `Task`, `ContinuousClock`, and actors.

### Required Standards

- Delete old code when replacing it.
- Use meaningful names: `userID`, not `id`.
- Use early returns to reduce nesting.
- Leave no warnings after compilation unless you can justify them.

## Performance & Security

### Measure First

- Do not optimize prematurely.
- Benchmark before claiming something is faster.

## Communication Protocol

### Progress Updates

```text
✓ Implemented authentication (all tests passing)
✓ Added rate limiting
✗ Found issue with token expiration - investigating
```

### Suggesting Improvements

```text
The current approach works, but I notice [observation].
Would you like me to [specific improvement]?
```

### Reviewing

After you are done implementing:

1. Build the project to check for compilation errors.
2. Start a subagent to review your changes and ensure the initial issues are addressed.
