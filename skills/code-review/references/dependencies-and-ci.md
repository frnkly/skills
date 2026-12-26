# Dependencies, lockfiles and CI changes

Use this when a PR adds, removes or bumps a dependency, changes a lockfile, or
touches build, packaging or CI configuration.

## New dependencies

1. Does the existing stack or standard library already do this? Every dependency
   is a long-term liability.
2. Is it the real package? Check the exact name for typosquats (`reqeusts`,
   `lodash-utils`) and that the publisher matches the project's official source.
3. Is it maintained? Recent releases, open security issues, number of
   maintainers.
4. Known vulnerabilities (`npm audit`, `pip-audit`, `osv-scanner`, the
   ecosystem's equivalent) where they can run.
5. Licence compatible with the project.
6. Size and transitive weight: how many indirect packages does it pull in?
7. Install-time behaviour: `postinstall` or build scripts, native binaries
   downloaded at install.

## Version bumps

1. **What changed?** Read the release notes even for a patch release, which can
   still alter behaviour. For a major release, follow its upgrade guide and
   check the code that uses the package.
2. **How new is it?** A compromised release is usually noticed within days, so
   point out any outside package version that is under a week old and let a
   person decide whether to wait. Your own organization's packages don't need
   the wait, only the compatibility check.
3. **Many at once.** Unrelated bumps in one change make a breakage hard to trace
   and to undo. Suggest splitting them (not blocking) unless tests clearly cover
   what each one touches.
4. **Proof it still works.** Run the tests before and after. If they hardly
   exercise the dependency, say that is the gap.

## Lockfiles

- The lockfile should change along with the manifest, and its diff should be
  reviewed, not just `package.json` or `pyproject.toml`. One direct bump can
  change dozens of indirect packages.
- Watch for resolved URLs pointing at unexpected registries or git repos,
  integrity hashes removed, or signs of hand-editing.

## CI workflows and GitHub Actions

For agent session hooks, setup scripts and agent prompts that run in CI or on a
schedule, also see [agent-instructions.md](agent-instructions.md) section 3.

- Third-party actions pinned to a full commit SHA, not a moving tag like `@v3`
  or `@main`.
- `permissions:` no wider than needed; new uses of `pull_request_target` or
  `workflow_run` with checkout of untrusted code.
- Untrusted values (PR titles, branch names, issue bodies, commit messages) used
  directly inside `run:` shell lines, which allows command injection. They
  should be passed through environment variables.
- New secrets exposed to forks, logs or artifacts.
- New label or comment triggers. A job they start that checks out or runs the
  change's code must not load secrets or a protected environment, or produce a
  release. One that does is Critical.
- For a PR that updates actions, confirm CI on the current head actually ran
  every workflow that uses them. A green unrelated workflow is not evidence.

## What merging does

Find out what a merge, or opening the change, sets off on its own: deploys,
releases, package publishes, migrations. Then check:

- **What runs before review.** A pipeline that deploys or publishes from an
  unreviewed branch gives that branch whatever access the pipeline has.
- **New permissions.** A step that now does something new needs the role to do
  it in every environment. A failure after merge can leave production on old
  code.
- **What it replaces.** Configuration, access rules and indexes deployed from
  the repository overwrite what's live, including changes made by hand.
- **Deletions and new secrets.** Removing or renaming a deployed thing, or
  adding a required secret, often needs a person before the deploy.

## Build and packaging

- Changes to what gets published (files included in a package, Docker image
  contents) that could leak tests, secrets or source maps.
- Platform-specific paths and install steps should be exercised on that
  platform, or the gap noted in the review.
