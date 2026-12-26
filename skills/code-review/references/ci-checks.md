# Checks that don't run on every push

Some repositories keep expensive checks behind a label, a comment command, a
manual run or a branch name. Recommend one when the change needs it, at a moment
it will still be useful, and not otherwise. The workflow files and the
repository's guidance say which checks exist and what each one covers.

## Find them

Look in the CI configuration (`.github/workflows/` or its equivalent) for jobs
triggered by `labeled`, `workflow_dispatch`, comments, schedules, paths or
branch filters. Note what each one runs, what it costs relative to the usual
checks, and whether it loads secrets.

## When to recommend one

- **The change touches something only that check verifies**, such as another
  operating system, a native build, or an end-to-end flow.
- **After the last expected push.** A run triggered once, by a label or by hand,
  doesn't repeat on later pushes. With a **request changes** verdict, recommend
  it once the fixes are in.
- **Cheap checks first.** Don't recommend an expensive one while the checks that
  run on every push are failing on the head.
- **Not as a substitute.** If a cheaper check answers the same question, name
  that one.

## Has it already run?

A run on an older commit still counts if nothing it covers has changed since.

```shell
# The branch name is chosen by the change's author and can contain shell syntax,
# so read it into a variable and let gh encode it; never paste it in.
HEAD_BRANCH=$(gh api "$R/pulls/$N" --jq .head.ref)
gh api -X GET "$R/actions/workflows/<workflow file>/runs" \
  -f branch="$HEAD_BRANCH" -F per_page=30 \
  --jq '.workflow_runs[] | {id, event, head_sha, conclusion, created_at}'
gh api "$R/actions/runs/<run id>/jobs?per_page=100" --paginate --jq '.jobs[] | {name, conclusion}'
# Anything it covers changed since that run?
git diff --name-only <run head_sha> <head> -- <paths it covers>
```

- Runs started by a comment or a schedule are recorded against the default
  branch, so the branch filter misses them. Look in the PR's comments and commit
  statuses before calling such a check not run.
- A passing run with no changes since: it counts. Say which commit it ran on.
- Changes since, or no run: list it under "Checks to run".
- A failing run on the current code: a CI failure, handled like any other.
- No API access: recommend by the files changed, and say you couldn't see
  whether it has run.

## In the review

- A needed check that hasn't run goes under **Checks to run** and in the
  `Reviewed:` gaps. It isn't a finding and doesn't change the verdict by itself,
  but don't call a change safe if only that check can verify it.
- **Never start a check yourself** unless the person asks: no adding or removing
  labels, no dispatching workflows. It spends money and runs the change's code
  on CI runners. Say exactly how to start it, and why.
