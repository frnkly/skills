# Security and privacy checks

Use this with [checklists.md](checklists.md) sections 1 and 2. It adds a way to
rate what you find, cheap searches, and experiments. The project's own rules
come first: its invariants, severity ladder and high-risk areas override this
page.

## Severity

Rate by what reaches the wrong place. Use this before the general ladder in
SKILL.md Step 4. Where two lines seem to apply, the more specific one wins.

**Critical**

- A password, key, token or other secret, or sensitive personal data, reaches
  somewhere it must not: logs, error reports, analytics, an AI model, a third
  party or another user.
- One user can read, change or delete another user's data, or act as them.
- Cryptography is weakened: a predictable random source for anything that guards
  access, a reused nonce, an unchecked authentication tag or signature, or
  weaker key or password-hashing settings.
- Stored data, key formats or hashing settings change with no migration, so
  people lose access to what they already have.

**Major**

- Metadata leaks: who uses the product, what they store or visit, or who they
  work with reaches a place it didn't before.
- A sensitive value now lives somewhere new, such as a clipboard, notification,
  cache, local file or debug log.
- A consent step, rate limit or other safety control is skipped or weakened,
  while access control still holds.

Behaviour that already exists doesn't count against a code change: report it as
pre-existing. A change that sends the same value somewhere new is a new finding.
A design that builds on existing behaviour inherits its weaknesses, so a design
review counts them.

## Sweeps

Cheap searches that catch what reading tends to miss. Adapt the patterns to the
project's languages. A hit is a candidate to prove (SKILL.md Step 5), not a
finding, and a clean sweep doesn't show the change is safe.

```shell
cd "$(git rev-parse --show-toplevel)"   # paths below are relative to here

# What to compare. For a working-tree review use the merge-base SHA alone, and
# search the untracked files too (git ls-files --others --exclude-standard).
RANGE='<base>...<head>'

# Lines the change adds, outside tests. Arguments are git pathspecs. Adjust the
# exclusions to how the project names its tests.
added() {
  git diff --no-ext-diff --no-color "$RANGE" -U0 -- "$@" ':(exclude)*.test.*' ':(exclude)*_test.*' \
    ':(exclude)*.spec.[jt]s' ':(exclude)*.spec.[jt]sx' \
    ':(exclude,glob)**/test_*.py' |
    grep '^+' | grep -v '^+++'
}

# Predictable randomness
added . | grep -nE 'Math\.random|random\.(random|randint|choice)|math/rand|\brand\(\)'

# Secret-like values near logging or telemetry
added . | grep -iE 'log|print|console\.|report|track|capture' |
  grep -iE 'password|passphrase|secret|token|api.?key|private.?key|plaintext'

# Checks switched off
added . | grep -nE 'verify *[=:] *[Ff]alse|rejectUnauthorized|InsecureSkipVerify|--no-verify'

# New network hosts, and new dependencies
added . | grep -oE 'https?://[a-zA-Z0-9.-]+' | sort -u
git diff --no-ext-diff --no-color "$RANGE" -- '*package.json' '*requirements*.txt' \
  '*pyproject.toml' '*go.mod' '*Cargo.toml' '*Gemfile'
```

Also search for the project's own equivalents, such as the wrapper every
endpoint is meant to use, and list the entry points that skip it.

## Sibling implementations

Security code often exists more than once, and a fix to one copy leaves the
others open. When a change touches security behaviour, look for its siblings and
confirm they still behave the same, or that the difference is deliberate:

- platform variants of one module (web, iOS, Android, desktop)
- several implementations of one interface, including test fakes
- the client and server checks of the same rule
- two parsers or readers of the same input, in different languages

A gap between siblings is rated like the behaviour itself.

## Experiments

Where running code from the change is allowed (SKILL.md Ground rules), break one
thing on purpose and run the tests. A run that still passes means a test is
missing; rate it by the risk left untested.

- Remove an ownership or role check.
- Return an extra field, or a sensitive one, from an endpoint.
- Skip a step that revokes, rotates or deletes access.
- Replace the random source with a constant.
- Flip an environment or build gate so the development path runs in production.
- Widen an access rule, or change the identity it compares with.
