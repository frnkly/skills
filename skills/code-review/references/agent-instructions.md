# Agent instructions, prompts and automation

Read this when a change touches anything an AI agent follows as instructions, or
anything that runs automatically in an agent or developer session. Examples:

- `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.github/copilot-instructions.md`
- Skills, commands and agent configs: `.agents/`, `.claude/`, `.cursor/`,
  `*.prompt.md`
- Prompts stored anywhere else, such as scheduled-agent or routine prompts kept
  in docs
- Session hooks, setup scripts, and package `install`/`postinstall` scripts

These files are code: an agent executes them. Review them for the ways they
fail, not for writing style.

## 1. Can the instructions be followed?

- **Contradictions.** Two rules, in the same file or across files, that can't
  both be obeyed (for example "never modify files" and a step that edits a
  file). Check new rules against the files they sit alongside, not just against
  the diff.
- **Missing fallbacks.** A step that depends on a tool, permission, network
  access or file that some agents or environments won't have, with no "if you
  can't, do this instead". Check against the repo's own rule on keeping skills
  agent-neutral, if it has one.
- **Failure paths.** What happens when a step fails halfway: is there a way to
  undo it or stop safely, or does the agent carry on in a broken state?
- **Ambiguity with real consequences.** Wording that two careful readers would
  act on differently, where the difference matters (posting versus not posting,
  deleting versus moving).
- **Unbounded loops.** Instructions to repeat until something is true, with no
  limit or way out.

## 2. Do the docs match what actually happens?

- Claims in the instructions about behaviour ("reviews resume from the next
  push", "this only runs on drafts") checked against how the platform, tool or
  trigger really behaves. Look up the platform's official documentation when the
  repo can't answer it.
- Examples and code snippets that agents or people will copy: review them as
  code. A wrong "good" example teaches the wrong thing.
- File paths, commands, labels and names referenced by the instructions exist
  and are spelled the same everywhere.

## 3. Who can steer the agent, and with what access?

This is the security section, and the most important one.

An **outside party** here means anyone other than the person whose access the
agent uses. In a private repo that includes every collaborator who can open a
PR, comment, or push a branch: they can write text or code the agent reads, but
they shouldn't gain that person's identity, connectors or secrets.

- **Untrusted input reaching a privileged agent.** PR titles, descriptions,
  comments, branch names, issue text, file contents or web pages that an agent
  reads while it holds write access, secrets or connectors. Could an outside
  party make it post, push, approve, delete or leak something? The instructions
  should treat that input as data, and say so.
- **Code that runs before or outside review.** Session hooks, setup scripts and
  install scripts run with the session's access as soon as a branch is checked
  out. If an agent or developer opens a session on someone else's branch, that
  branch's hooks and install scripts run first. Flag new or changed automation
  that runs code from a branch the person hasn't reviewed.
- **Self-modifying rules.** A change that lets a PR alter the instructions used
  to review or act on that same PR, for example an automated reviewer that reads
  its rules from the PR branch.
- **Identity and scope.** Actions an agent takes appear as whoever owns its
  credentials. Check that the access granted (repositories, connectors, write
  permissions) is no wider than the instructions need, and that actions taken in
  someone's name are visible as automated.
- **Unsafe examples.** Code snippets in instructions, checklists or docs that
  agents and people will copy, especially ones labelled "good" or "safe". Check
  them against the security checklist as if they were real code.
- **Secrets in prompts.** Keys, tokens or personal data written into
  instructions, prompts, examples or logs the agent produces.

For GitHub Actions workflows, also use the CI section of
[dependencies-and-ci.md](dependencies-and-ci.md).

## 4. Severity guide

- **Critical:** an outside party can make an agent act with someone's access
  (post, push, run code, leak secrets), or an instruction would destroy data.
- **Major:** instructions that contradict each other on something that matters,
  a missing fallback that makes the procedure fail in an environment it's meant
  to support (for example, a required command the environment blocks), or a
  documented behaviour that's wrong in a way users will rely on.
- **Minor:** small inconsistencies (a stale path, a name spelled two ways) with
  a concrete cost.
