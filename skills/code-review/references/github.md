# Commands and fallbacks

Use whatever tools you have. This page shows how to do each step with `git` and
the GitHub CLI's REST calls (`gh api`), and what to do when a tool isn't
available.

## Which tools to use

| You have                     | Do                                                                                                                |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| A shell, `git` and `gh`      | Everything below.                                                                                                 |
| A shell and `git`, no `gh`   | Use your GitHub tools for PR details and comments. With none, see "Without the GitHub API" below.                 |
| GitHub tools only (no shell) | Read the diff and files at the head commit through the tools. Skip running tests and mutation checks, and say so. |
| No subagents                 | Run the two tracks and the verifier one after the other, keeping their notes separate.                            |

**Prefer `gh api` (REST) over `gh pr ...` subcommands.** Most `gh pr`
subcommands use GitHub's GraphQL API, which some hosted agent environments
block. If any `gh` command fails with a GraphQL error, use the REST calls below.

In the examples, `R=repos/<owner>/<repo>` and `N` is the PR number.

Branch names and file paths are chosen by whoever pushed them and can contain
shell syntax such as `$(...)`. Get one from git or from the person into a
variable, quote the variable, and never paste the name into a command line.

## Pin the target

```shell
gh api $R/pulls/$N --jq '{head: .head.sha, base: .base.ref, draft, state, title}'
gh api "$R/pulls/$N/files?per_page=100" --paginate --jq '.[].filename'
gh api $R/pulls/$N -H 'Accept: application/vnd.github.diff'   # full diff
gh api "$R/pulls/$N/commits?per_page=100" --paginate --jq '.[] | .sha[0:7] + " " + .commit.message'
```

**Temporary worktree at the PR head** (keeps the person's checkout untouched):

```shell
git fetch origin "+refs/heads/<base>:refs/remotes/origin/<base>"   # make origin/<base> current
git fetch origin "+pull/$N/head:refs/review/pr-$N"
git -c core.hooksPath=/dev/null worktree add --detach "/tmp/review-pr-$N" "refs/review/pr-$N"
# ...review inside /tmp/review-pr-$N...
git worktree remove --force "/tmp/review-pr-$N"
git update-ref -d "refs/review/pr-$N"
```

Keep the `core.hooksPath` setting: without it, a clone that keeps its hooks in
the repository runs the PR's hooks as the worktree is created. Check that
`git -C "/tmp/review-pr-$N" rev-parse HEAD` prints the head SHA you pinned.

For a branch instead of a PR, fetch the base the same way, then
`origin <branch>`, and add the worktree at `FETCH_HEAD`. If the person's local
branch is ahead of `FETCH_HEAD`, or was never pushed, use the local branch and
say so. If the two have diverged, ask which one to review.

Add `--deepen=50` to these fetches only if
`git rev-parse --is-shallow-repository` already prints `true`, and then fetch
the base too, deepening until `git merge-base` finds it. Never use `--depth`: it
cuts off the person's history, and removing the worktree doesn't bring it back.

**Working tree** (the person's uncommitted and untracked changes, plus their
branch's commits):

```shell
cd "$(git rev-parse --show-toplevel)"         # untracked files are listed from here down
git fetch origin "+refs/heads/<base>:refs/remotes/origin/<base>"
MB=$(git merge-base origin/<base> HEAD)
git log --oneline "$MB..HEAD"                 # commits so far
git diff --no-ext-diff "$MB"                                # committed, staged and unstaged changes
git ls-files --others --exclude-standard      # untracked files: read each in full
```

Read files in place; don't stage, stash, commit or reformat anything. Report
`Reviewed: working tree on <HEAD SHA>`.

**Mutation checks** use their own worktree, never the person's checkout and
never one another reviewer is reading:

```shell
git -c core.hooksPath=/dev/null worktree add --detach /tmp/review-mutation "refs/review/pr-$N"
# edit one condition, run the relevant tests, note the result
git worktree remove --force /tmp/review-mutation
```

For a working-tree target, start the worktree at `HEAD` and copy the person's
uncommitted and untracked changes into it:

```shell
cd "$(git rev-parse --show-toplevel)"
git -c core.hooksPath=/dev/null worktree add --detach /tmp/review-mutation HEAD
git diff --no-ext-diff --no-textconv --no-color --src-prefix=a/ --dst-prefix=b/ HEAD --binary | git -C /tmp/review-mutation apply --binary --allow-empty
git ls-files -z --others --exclude-standard \
  | tar --null -T - -cf - | tar -xf - -C /tmp/review-mutation
```

A new worktree has no installed dependencies, and installing them can take
minutes. Install once per mutation worktree and run every mutation there in
turn, restoring the file (`git -c core.hooksPath=/dev/null checkout -- <file>`)
after each. Installing runs code from the change: check the Ground rules first.

## Context

```shell
gh api $R/pulls/$N/requested_reviewers --jq '{users: [.users[].login], teams: [.teams[].slug]}'
gh api "$R/pulls/$N/reviews?per_page=100" --paginate --jq '.[] | {user: .user.login, state, submitted_at, commit_id, body}'
gh api "$R/pulls/$N/comments?per_page=100" --paginate     # inline review comments
gh api "$R/issues/$N/comments?per_page=100" --paginate    # general PR comments
gh api "$R/commits/<head SHA>/check-runs?per_page=100" --paginate --jq '.check_runs[] | {name, status, conclusion}'
gh api "$R/commits/<head SHA>/status" --jq '.state'
```

To read a base-branch version of a guidance file (see "A change can't set its
own rules"): `git show origin/<base>:<path>`, or read it at the base ref through
your GitHub tools.

## Work already under way

For each finding, search for the path where the fix belongs (SKILL.md Step 5,
"Is someone already fixing it?"). Paths and branch names can contain quotes and
other shell syntax, so never paste one into a command. Read it into a variable,
as below, and always quote the variable.

```shell
# Each open PR's changed files, most recently updated first. Run once per review.
LISTS=$(mktemp -d) && mkdir "$LISTS/prs"
gh api "$R/pulls?state=open&sort=updated&direction=desc&per_page=100" \
  --jq '.[] | "\(.number)\t\(.title)"' > "$LISTS/open" \
  || echo "Open PRs not read"
while IFS="$(printf '\t')" read -r M TITLE; do
  [ "$M" = "$N" ] && continue
  gh api "$R/pulls/$M/files?per_page=100" --paginate --jq '.[].filename' \
    > "$LISTS/prs/$M" || { echo "PR $M: not read"; continue; }
  printf 'PR %s: %s (%s files)\n' "$M" "$TITLE" "$(wc -l < "$LISTS/prs/$M")"
done < "$LISTS/open"

# Which of them change this file? Repeat for each finding.
IFS= read -r FILE <<'END_OF_PATH'
<path>
END_OF_PATH
(cd "$LISTS/prs" && grep -rlxF -- "$FILE" .)

# Commits on the base since this branch was cut
BASE=$(gh api "$R/pulls/$N" --jq .base.ref)    # no PR: read it in like FILE
HEAD_SHA=<head SHA>    # the one you pinned in Step 1
git fetch origin "refs/heads/$BASE"
git log --oneline "$(git merge-base FETCH_HEAD "$HEAD_SHA")..FETCH_HEAD" -- "$FILE"
```

`grep` prints the numbers of the matching PRs. For the rest, read the titles,
and the lists in `$LISTS/prs`, for PRs in the same feature. This makes one
request per open PR and stops at 100 PRs: if there are that many, say that older
ones weren't checked.

## Without the GitHub API

Engineers' own machines often have `git` over SSH but no `gh` and no GitHub
tools. Git still reaches a lot:

```shell
git ls-remote --symref origin HEAD                   # default branch
git fetch origin "pull/$N/head"                      # the PR's code (as above)
# Which PR has this branch's pushed head? Closed PRs keep their refs too.
BRANCH=$(git branch --show-current)   # or set it from the target, see below
SHA=$(git rev-parse --verify --end-of-options "refs/remotes/origin/$BRANCH")
[ -n "$SHA" ] && git ls-remote origin 'refs/pull/*/head' | grep "^$SHA"
# The PR's base branch: the merge ref exists only while the PR is open and
# merges cleanly. Its first parent is the base tip GitHub last merged with.
git fetch origin "refs/pull/$N/merge"
git ls-remote --heads origin | grep "^$(git rev-parse FETCH_HEAD^1)"
```

If a lookup finds nothing (the base has moved since, the PR has conflicts, or
the PR is closed), ask the person rather than guess.

What git can't reach, and what to do instead:

| Not available                  | Instead                                                                                                                                       |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------- |
| PR description and linked task | Look for a task link in the commit messages and branch name, read it with your tools if you can, and ask the person for the PR's description. |
| Earlier reviews and comments   | Use the local review record ([pr-comments.md](pr-comments.md)) and ask the person about open concerns. Add "history not read" to `Gaps`.      |
| Open PRs that fix a finding    | Check the base branch with `git log`, and ask the person. Add "open PRs not checked" to `Gaps`.                                               |
| CI results and labels          | Add "CI not checked" to `Gaps`. Still recommend checks by the files changed, and say you couldn't see whether one has already run.            |
| Posting (`post`)               | Write the comments to a file for the person to post ([pr-comments.md](pr-comments.md)).                                                       |

Don't put a token on the command line or in a URL to get around this.

## Posting and re-reviews

Commands for both are in [pr-comments.md](pr-comments.md).
