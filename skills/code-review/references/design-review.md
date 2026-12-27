# Design review

Use this page when a change's substance is an engineering design or a decision
record (SKILL.md Step 1 says when). It replaces parts of the code-review
procedure; everything this page doesn't change still applies: the ground rules,
context gathering in Step 2, re-reviews, posting, and the rule against invented
findings.

A design is cheapest to fix before anything is built on it. The review's job is
to find what will be expensive later: a weakness the design inherits, a threat
it never considered, a state nobody specified, a promise its own mechanics
break. In a design, the missing thing is often the finding.

## What changes from code review

- **Size (Step 1).** Docs-only changes get a light review; a design always gets
  a full one, and its risk is high.
- **What counts as a finding (Step 5 and the ground rules).** Instead of a
  failure on the current head, a finding needs a concrete scenario and the doc
  section it comes from. A missing protection against an attacker the design
  should cover (procedure step 2), or a threat model the doc never states, can
  be a finding; it isn't "speculative hardening". Style preferences and worries
  without a scenario still aren't findings.
- **Existing behaviour** (see [security.md](security.md), "Severity"). Behaviour
  the design extends or relies on is in scope: the design inherits its
  weaknesses.
- **Severity (Step 4).** High, Medium and Low, ranked by harm and by the cost to
  fix later (see "Ranking").
- **Fixes.** Instead of the smallest fix, each finding ends with a decision to
  make, with options and a recommendation.
- **Work already under way (Step 5).** Check the High and Medium findings. When
  a finding comes from existing code, look for a fix to that code, and recommend
  that the design name what has to be released before it ships.
- **Verdict and output (Steps 7 and 8).** Approve or revise. The output adds
  "What is solid", the threat model, what is left unspecified, and what was not
  verified.
- **Scope.** Adds usability: what people see and can do in each state.
- **How many findings.** A code review reports a few proven findings. A design
  review is exhaustive: it reports every finding it can prove, grouped by the
  decision that resolves them. A review that stops at a handful leaves the rest
  for the next run to find, one handful at a time (see "Coverage").
- **Tables are part of the output.** The role table, the stored-object table and
  the mechanism-pair table (steps 3, 4 and 6) are written out, not just
  consulted. Findings come from their empty and contradictory cells.
- **Re-reviews (Step 6).** A re-review updates the tables, not only the diff
  (see "Re-reviews").

## Procedure

Do Step 2 of SKILL.md first: the PR description, the spec or task behind the
design, the repository's guidance, earlier reviews, and the decision records.
Then work through these steps. In a full review with subagents, Track A takes
steps 2 to 6 and Track B takes steps 1 and 7 to 9; both read the existing code
(see [subagent-briefs.md](subagent-briefs.md), "Design mode"). A large design is
split by table instead (see "Coverage").

### 1. Check the design's claims against the code

Read the existing code the design builds on, not just the doc. List each factual
claim the doc makes about today's system ("uploads are already scanned", "the
client already retries", "this reuses the existing export job") and check it in
the code. A claim that's wrong is a finding when something in the design rests
on it.

Also follow each reused mechanism into the code: a store, endpoint, crypto
helper, sync path or UI flow the design extends. What it does today, including
its weaknesses, is what the design gets.

### 2. Walk the design once per attacker

For each attacker below, walk the design from their position and ask what they
can read, change, keep, or destroy, and for how long. Then state whether the
design covers them, covers them partly, or doesn't, and whether the doc says
which.

- **An outsider**, with no account: what they can reach, guess or flood without
  signing in.
- **A removed user or member**, including what stays on their devices (sessions,
  caches, offline copies, exports) and what they saw before removal.
- **An insider at each role**, lowest first: what the role can do that harms
  others, and what it can trigger that is above its own privilege.
- **A lost or stolen device**, unlocked and locked: what is readable, what keeps
  working, and how the person or an administrator shuts it off.
- **A database leak**: which fields are plaintext, and what the metadata alone
  reveals (names, counts, emails, timestamps).
- **A compromised server or third party** that returns wrong data on purpose.
  Check what the client, or the next service, verifies and what it trusts. In an
  end-to-end encrypted design, this includes substituted public keys, extra
  recipients, and swapped or replayed ciphertexts.

A threat the design doesn't cover isn't automatically a finding, but leaving the
threat model unstated is one when customers or marketing will assume protection.
Say which threats the doc puts out of scope and whether it says so.

### 3. Build the role-by-action table

Build one table and write it out: roles down the side, actions across the top,
across **all phases**, not just the one under review. Roles include every state
a person or account can be in (pending, invited, suspended, removed, support,
mid-migration, mid-recovery, locked out), every client the design must serve (an
old build that stays signed in, a second device, a signed-out new device), and
the caller of every endpoint that needs no session. Fill each cell from the doc
and the earlier phases' docs with what happens and where the doc says so, or
mark it **unspecified** or **contradiction** (quote both sides). Then look for:

- A low role that can trigger a high-privilege result, directly or through
  automation on someone else's device ("a member files a request, and a
  scheduled job then runs it with an administrator's rights").
- Actions that are allowed in one phase's table and forbidden in another's.
- A session that can do something the design elsewhere requires the password, a
  second person or a higher role for.
- A state with no way out, or one the person can't see they are in.
- Cells the docs don't fill. Each is an unspecified case (step 9).

### 4. Follow every stored object through its life

List every object the design stores, on the server, on a device or at a third
party: records, files, credentials, tokens, keys, hashes, counters, state flags,
caches on a device, audit events, pending records, billing records. Then write a
table: one row per object, one column per **operation the design defines**, not
only create, change, delete, recover and purge. The operations are the design's
own verbs: a password change, a key rotation, each migration step, recovery, a
removal, a new device, an account deletion. Fill each cell with what happens to
the object and where the doc says so, or mark it **unspecified** or
**contradiction**. Note:

- Every derived or encrypted copy when the key or input above it changes. A copy
  nobody re-makes after a key rotation, or a hash nobody updates after a
  credential change, is a finding: the next operation that relies on it gets the
  old value.
- Every input a derivation or lookup needs (an ID, a salt, a version), and
  whether the device or caller that must compute it has that input at that
  moment. A signed-out device has no user ID; a background job has no session.
- Which version or key each stored object is under, when the design versions
  anything. "Under the current key" isn't enough once there are two.

- Whether a delete or overwrite can be undone, and by whom. A permanent delete
  any member can make is a finding when the design protects something else
  against the same mistake.
- Each personal field (emails, names, reasons, IP addresses), who can see it,
  and how long it is kept. A field with no retention, or a reason that discloses
  more than needed, is a privacy finding.
- Copies outside the main store: device caches, operating system stores, logs,
  exports. They need their own end of life.

### 5. Check failure and scale

- **Half-finished operations:** what happens when a multi-step operation stops
  partway (app closed, network lost, a write rejected). Is the state still
  valid, and is there a way to finish or undo it?
- **Races:** two people, or two devices, acting on the same object at once.
- **Derived values that can drift:** totals, flags and caches that something
  destructive trusts. If a stale one can set off a deletion, that's a finding.
- **Recovery:** forgotten passwords, lost devices, the last administrator
  leaving, a bad migration. Can each be recovered, and by whom?
- **Numbers at the design's own target size:** take the sizes the doc states
  ("thousands of projects per account") and work out writes per transaction,
  reads per app start, items to process, and time to first load. Use the
  platform's documented limits; if you can't confirm one, say so.

### 6. Walk the mechanisms in pairs

Most gaps in a design sit between two mechanisms that are each sound alone. List
every mechanism the design defines (sign-in, rotation, recovery, migration, a
removal, a background sweep, each new endpoint), including the existing flows it
leaves in place. Then, for every pair that can run at the same time, on two
devices or on a device and the server, or one right after the other, write what
happens: what the docs say, **unspecified**, or **contradiction**. Write "no
interaction" where two can't affect each other, so the table shows the pair was
considered. Look hardest at:

- A mechanism that changes a key, ID or schema while another still holds
  something that depends on the old one.
- Two mechanisms that write the same record or credential without a shared
  version or lock.
- An existing flow, or an old build that is still signed in, running against the
  new state: what today's code would do to it, read in the code.
- A new format next to the old one: whether a client still accepts the old one,
  from whom, and until when. A protection the new format adds is only as strong
  as the refusal of the old.
- A mechanism that fixes an earlier finding. It is a new row and a new column.

### 7. Check consistency

Compare the design with the decision records it cites or touches, earlier and
sibling designs, and the project's hard rules (SKILL.md Step 2). Look for
promises one document makes that another's mechanics break, and for records
changed in ways the project's rules for them don't allow (for example, a
mechanism changed in a dated note instead of superseding the record).

### 8. Assess usability

For each flow the design adds, ask what the person sees and can do:

- In each state the design defines (pending, stale, lapsed, locked, offline),
  and how they learn they are in it. A state that only a background job or
  another person's device can resolve needs a prompt or notification.
- On each error and failure path from step 5, including how they recover without
  support.
- Where the design asks people for judgement (dismiss a warning, confirm a
  destructive action), whether the choice is granular enough that they'll make
  it honestly rather than dismiss everything.
- Internal terms ("stale", "pending", "tenant") that would leak into the UI.

A usability gap is a finding when it has a concrete cost: lost data, a security
decision made blind, a support case per customer, or a feature people can't
complete.

### 9. List what the design leaves unspecified

Collect the cases the design doesn't answer: unspecified cells in the three
tables, failure paths with no outcome, and numbers with no budget. Report them
as a list, separate from findings. An unspecified case that the build will have
to decide, and that is expensive to change later, is a finding in its own right.

## Coverage

A design review that reports its top few findings will report a different few on
the next run. Each fix then looks like it uncovered something new, and the
author can't tell when the design is done. So:

- **Read every document in scope in full**, not the diff and not excerpts, and
  say in the output if any wasn't.
- **Report every finding you can prove.** There is no limit on their number or
  on the length of the review. Rank them, and group findings that one decision
  resolves, so a long list is still short to act on.
- **Name the roots.** When several findings share a cause (nothing tells the
  server which client version is calling; a record has no version), say so at
  the top. Deciding a root often closes many findings at once.
- **Split a large design by table, not by document.** When the design runs past
  about 500 lines, spans several documents or defines more than about ten
  mechanisms, give each of the three tables (steps 3, 4 and 6) to its own
  reviewer, who reads everything and writes the complete table to a file. Gaps
  between documents are found by a reviewer who follows one object or one pair
  across all of them, not by one reviewer per document. See
  [subagent-briefs.md](subagent-briefs.md), "Design mode: table reviewers".
- **Give table reviewers the findings already open,** as a list to skip.
  Independence matters less here than not spending the review on what is known.
- **Say what was verified.** With many candidates, check every High in the
  documents and the code yourself. If the Mediums were merged and spot-checked
  but not each re-proved, say so, and keep each one's scenario and references in
  the tables.
- **Say when the design is too big.** A change that holds several designs is
  better reviewed, and accepted, one design at a time. Recommend splitting it;
  don't lower the bar.

## Re-reviews

A fix to a design is a change to its mechanics. A re-review that reads only the
diff checks that the old finding is closed and misses what the fix opened.

- Re-walk the rows and columns the change touches in all three tables, and add
  each new mechanism, state or stored object as its own row and column.
- If no earlier review of this design wrote the tables, this one is a first
  review: do the whole procedure, whatever the diff's size.
- Keep the tables with the review's local record, so the next re-review updates
  them instead of rebuilding them.
- List earlier findings as resolved or still open, as in
  [pr-comments.md](pr-comments.md).

## Ranking

Rank each finding by the harm if it ships as designed. Then raise it if it will
cost more to fix later; never lower it below its harm because the fix is cheap.

- **High:** must be decided before the design is approved. Any of:
  - a broken hard rule (or anything on the Critical rung in
    [security.md](security.md)), or a security or privacy hole against an
    attacker in scope, including what a removed member or a lost device keeps
    after access ends;
  - a wrong claim about existing code (step 1) that a protection in the design
    rests on;
  - a low role, or automation on someone else's device, that can produce a
    high-privilege result (step 3);
  - loss of data, or of access to it, with no recovery path, in a case people
    will hit in normal use (a forgotten password, a mistaken delete);
  - a promise the design or its decision records make that its own mechanics
    break;
  - anything whose fix changes the data model, stored formats or an
    already-approved phase.
- **Medium:** a real gap that should be decided before the affected part is
  built: a missing failure path, a destructive action that trusts a value that
  can drift, a scale limit at the stated target size, a privacy or retention
  gap, a usability gap with a concrete cost.
- **Low:** worth recording: a smaller inconsistency between documents, a missing
  notification, a scope question the doc should answer.

Raise a finding one level when fixing it later would change stored data, key
formats or a cross-phase contract, or would rework an already-approved phase. A
cheap fix lowers the cost of a decision, not the harm, so it never lowers the
rank.

A design that lists a harm as out of scope or as an accepted risk hasn't removed
it. Keep the finding at its harm level and say the doc chose it; the decision is
whether that choice still stands once the harm is spelled out.

## Proving a finding

Every finding needs:

1. **A concrete scenario:** who does what, in which state, and what goes wrong.
   "A viewer schedules a report, an admin approves it, and the job then runs
   with the admin's access to every project" is a scenario; "the scheduling flow
   seems risky" isn't.
2. **The doc section it comes from**, quoted or named, and the code location
   when it relies on existing behaviour.
3. **Evidence that nothing else in the design or code already handles it.**
   Search the whole doc and its siblings before claiming a gap; designs often
   answer a question in a later section.

A scenario that starts with a bug, a crash or a hostile member in a part the
design specifies (a counter that drifts, a client that sends a bad value, a
request retried twice) is real when the design has no check that stops the harm.
Confidence is about whether the design prevents the outcome, not about how
likely the bug is.

The verifier (brief in [subagent-briefs.md](subagent-briefs.md), "Design mode")
checks each candidate against the doc and the code, and uses the same confidence
levels as Step 5. Keep a High at high or medium confidence (noting what couldn't
be confirmed), turn a Medium at medium into a Question, and keep a Low only at
high confidence. A High security or privacy candidate at low confidence is named
in the Risk line, as in Step 5.

Merge two findings only when one decision resolves both. Findings with a shared
cause but different harms or different fixes (a forged token and an expired one
both lock a user out) stay separate, and each says which others it relates to.

## Recommendations

Write each recommendation as a decision for the design's owner: the options,
what each costs and when, and which you recommend. Say which phase the change
lands in. When a cheap option exists only before data exists ("add an owner
field before any records are written"), say so: that is often the reason to
decide now.

## Output

```
Verdict: approve | revise
Risk: high. Why, in one sentence. Who should look.
Reviewed: <head SHA>, <files>, design review. [Gaps: ...]

Roots
- Causes that several findings share, each with the findings it would close.

High
- H1. Title. Scenario, with the doc section (and code location). Why it ranks
  High. Decision: option A, option B; recommended: A. [Fix under way: ...] (track)
Medium
- M1. ... [Fix under way: ...] (track)
Low
- ...
Questions
- ...
What is solid
- Design choices that hold up under the walks above, in one line each.
Left unspecified
- Cases the design doesn't answer (step 9) that aren't findings above.
Threat model
- Each attacker from step 2: covered, partly, or not, and whether the doc says.
Not verified
- Claims you couldn't check, platform limits you couldn't confirm, code you
  didn't read, and searches that found nothing (an absence isn't proof).
Tables
- The role, stored-object and mechanism-pair tables, in full or as linked files.
Spec: <n> of <m> requirements met | no spec available
```

**Revise** if any High finding is open; otherwise **approve**, with the Medium
and Low findings for the owner to schedule. Leave out empty sections, except
Tables: a design review without its tables isn't complete. When posting to a PR,
put the tables in a collapsed section of the summary or a linked file.

For a PR that mixes a design with code, give both reviews under one verdict line
(request changes if either review would), with the design findings first.
