# Review checklists

Prompts for what to look for, not a list to tick through. Only report an item
when it passes the proof standard in SKILL.md Step 5. The repository's own
documented standards override anything here.

Code examples in docs, READMEs and guides count as code: people and agents copy
them, so review them with the same checklists.

## 1. Security

- **Authorization at the point of change.** Every action that reads or changes
  someone's data checks who is asking, at the boundary where the change happens,
  not only in the UI or an earlier step. Watch for IDs taken from the request
  and used without an ownership check (IDOR).
- **Authentication.** Session and token handling, expiry, logout and reset
  flows, password and secret comparison in constant time.
- **Injection.** Untrusted input reaching SQL, shell commands, HTML, templates,
  file paths, regexes, LDAP, or code evaluation. Validation must fit the actual
  destination: escaping for HTML doesn't make a string safe for a shell.
- **Option injection.** Avoiding the shell isn't enough: a program that parses
  options (`git`, `curl`, `tar`, `ssh`) can be steered by an untrusted argument
  starting with `-` (for example `--output=/path` to `git log`). The value
  should be validated and passed after an end-of-options marker
  (`--end-of-options` for git, `--` for most others).
- **Web-specific.** XSS (output encoding), CSRF on state-changing requests, open
  redirects, CORS that's wider than needed, missing security headers on new
  endpoints.
- **Server-side request forgery.** User-supplied URLs fetched by the server,
  including webhooks and image or link previews.
- **Path traversal.** File paths built from input, archive extraction ("zip
  slip"), uploads saved with user-chosen names.
- **Unsafe deserialization.** Pickle, YAML loaders, Java or PHP object
  deserialization of untrusted data.
- **Secrets.** Keys, tokens or passwords in code, config, tests, logs, error
  messages, prompts or command lines. New secrets should be scoped to the
  minimum needed.
- **Cryptography.** Home-grown crypto, weak algorithms, predictable randomness
  for tokens, missing TLS verification.
- **Untrusted external data.** Responses from APIs, webhooks, queues, LLMs and
  config files are validated before they drive logic or are rendered.

## 2. Privacy and personal data

- **Collection.** New personal data collected: is it needed for the feature? Is
  the minimum collected?
- **Logging and telemetry.** Personal data, tokens or full request bodies
  written to logs, analytics, error trackers or traces.
- **Exposure.** API responses returning more fields than the client needs
  (email, phone, internal IDs, other users' data). Error messages that reveal
  whether an account exists.
- **Sharing.** Personal data sent to a new third party, SDK or AI service.
- **Retention and deletion.** New stores of personal data that aren't covered by
  existing deletion, export or expiry processes.
- **Access.** Admin or support tools that widen who can see personal data,
  without audit logging.

## 3. Correctness

- Edge cases: empty, null or missing values, zero, negative, very large,
  duplicates, unicode, time zones and daylight saving, leap days.
- Off-by-one and boundary errors, inclusive versus exclusive ranges.
- Error handling: errors swallowed, logged and ignored, or turned into success;
  the unhappy path leaves state half-written; retries that repeat side effects.
- Type safety: casts, `any`, optional chaining or default values that hide a
  broken assumption instead of handling it.
- Fallbacks that swallow bad input: `value or default` (`||` in JavaScript) also
  replaces an explicit null, zero, false or empty value. Check whether each one
  should be kept or refused rather than quietly replaced.
- Side effects: behaviour changes for other callers of shared code that the PR
  didn't mean to change.
- Data flow: a new field that's added in one place but not passed through every
  layer, or dropped during a transformation.

## 4. Data and compatibility

- Public APIs, CLI flags, event formats, config keys, file formats and stored
  data keep their promised behaviour, or use the repo's deprecation and
  migration process.
- Database migrations: safe to run on a live system (locking, long backfills),
  reversible or with a rollback plan, compatible with old code during a rolling
  deploy.
- Defaults that change silently for existing users.
- Behaviour during partial rollout, with feature flags off and on, and after
  rollback.

## 5. Concurrency and lifecycle

- Shared state protected by locks or transactions; check-then-act races; two
  actors able to apply the same transition twice.
- Idempotency of retried jobs, webhooks and requests.
- Cancellation actually stops the underlying work.
- Resources (connections, files, processes, timers, subscriptions, leases)
  released on success, failure, timeout and cancellation.
- Timeouts on network calls; ordering assumptions about async work or message
  queues.

## 6. Performance

- N+1 queries (a query per item inside a loop); missing eager loading or
  batching.
- Unbounded queries, loops or fetches; list endpoints without pagination;
  reading whole files or tables into memory.
- Queries filtering or sorting on columns with no index, on tables that will be
  large.
- O(n²) or worse work in hot paths or on user-controlled sizes.
- Synchronous or blocking calls on request paths or the UI thread that should be
  async.
- Unnecessary re-renders or large objects recreated in hot paths in UI code.
- Memory and resource leaks: growing caches without limits, listeners never
  removed.

When you report a performance problem, estimate the cost where you can (queries
per request, time per item, memory per user).

## 7. Maintainability (judgement calls)

Report these only when you can point to a concrete way the code will cause bugs
or slow down future changes, and only with high confidence (see SKILL.md Step
5). They are Minor unless the damage is significant. Skip anything a linter,
formatter or type checker already enforces. For named smells, see section 8.

**Structure**

- Code for one feature placed in a module everything else shares.
- An unrelated path that now has to branch for this change.
- A new helper that repeats one the repository already has (a repeat within the
  diff is Duplicated Code in section 8).
- A reorganisation that leaves a reader tracking as many ideas as before.
- A file that has grown past what one person can hold (roughly 1,000 lines) and
  keeps growing.
- A type so loose (`any`, a cast, an optional that is never really optional)
  that it hides what the code assumes.

**Readability**

- Code that takes puzzling out where a plain version exists.
- Leftovers: unused functions, flags or shims, and commented-out code. List
  them, and don't ask for removal of anything you aren't sure is unused.
- A surprising choice with no comment saying why.

**Change shape** (for information, never blocking)

- A change too large to review well (roughly 1,000 changed lines, not counting
  generated files and deletions). Suggest how to split it.
- A refactor and a behaviour change in the same pull request.

Say what to do about a structural problem, not only that it exists, and prefer
the fix that leaves fewer moving parts: reuse what exists, move code to its
owner, name a type, or delete a layer that only forwards calls.

## 8. Code smells (judgement calls)

A fixed baseline of code smells from Martin Fowler's _Refactoring_ (chapter 3)
that applies even when a repo documents no standards. The list is adapted from
Matt Pocock's code-review skill (see [NOTICE.md](../NOTICE.md)). Three rules
bind it:

- **The repo wins.** Where a documented repo standard or existing, deliberate
  pattern endorses something a smell would flag, don't flag it.
- **Always a judgement call.** Label each one as possible ("Possible Feature
  Envy"), never as a hard violation, and always Minor.
- **High confidence only.** Report a smell only when it appears in code this PR
  adds or changes, you can quote the lines, and you can say what it will cost (a
  bug it invites, or a future change it makes harder). Otherwise drop it. Skip
  anything tooling already enforces.

Each smell reads: what it is → how to fix it.

- **Mysterious Name**: a function, variable or type whose name doesn't say what
  it does or holds. → Rename it. If no honest name comes to mind, the design is
  muddled.
- **Duplicated Code**: the same logic shape in more than one hunk or file of the
  change. → Extract the shared shape and call it from both places.
- **Feature Envy**: a function that uses another object's data more than its
  own. → Move it next to the data it uses.
- **Data Clumps**: the same few fields or parameters keep travelling together. →
  Bundle them into one type and pass that.
- **Primitive Obsession**: a string or number standing in for a domain concept
  that deserves its own type (an ID, a currency amount, a status). → Give the
  concept a small type of its own.
- **Repeated Switches**: the same `switch` or `if` chain on the same value
  appears in several places. → Replace it with polymorphism or one shared
  lookup.
- **Shotgun Surgery**: one logical change forces small edits scattered across
  many files. → Gather what changes together into one module.
- **Divergent Change**: one file or module is edited for several unrelated
  reasons. → Split it so each part changes for one reason.
- **Speculative Generality**: abstractions, parameters or hooks added for needs
  the spec doesn't have. → Delete them and inline back until a real need
  appears.
- **Message Chains**: long `a.b().c().d()` navigation the caller shouldn't
  depend on. → Hide the walk behind one method on the first object.
- **Middle Man**: a class or function that mostly just passes calls on. → Remove
  it and call the real target directly.
- **Refused Bequest**: a subclass or implementation that ignores or overrides
  most of what it inherits. → Drop the inheritance and use composition.

## Common patterns by language

Illustrations of the sections above, not extra rules; they aren't passed to the
review subagents. Apply the same idea in whatever language the repo uses.

```python
# One query per row
for invoice in invoices:
    send(invoice.customer.email)
# Fetch the related rows up front (Django)
invoices = Invoice.objects.select_related("customer")

# SQL built from input
db.execute("DELETE FROM notes WHERE owner = '" + name + "'")  # bad
db.execute("DELETE FROM notes WHERE owner = %s", [name])      # good
```

```typescript
// A promise nobody awaits: the failure is lost and the caller sees success
items.forEach(async (item) => save(item)); // bad
await Promise.all(items.map((item) => save(item))); // good

// Command and option injection (Node). `branch` comes from a request.
exec(`git log ${branch}`); // bad: the shell runs anything in `branch`
execFile('git', ['log', branch]); // still bad: "--output=/etc/x" is an option
if (!/^[\w./-]+$/.test(branch)) throw new Error('invalid branch'); // good:
execFile('git', ['log', '--end-of-options', branch]); // validate, then end options
```
