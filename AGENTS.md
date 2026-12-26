# Working in this repository

This repository holds agent skills meant for use in any project.

## It is public

- Never add anything from a private project: names, code, rules, internal links,
  issue or pull request numbers, or examples modelled on unreleased work. A
  detail can identify a product without naming it, so invent examples.
- Don't import history from another repository.

## Layout

- One folder per skill under `skills/<name>/`, with a `SKILL.md` and optional
  `references/`.
- `.claude-plugin/` holds the plugin and marketplace manifests. The plugin has
  no `version`, so installs follow the latest commit.

## Writing skills

- Keep them agent-neutral: don't assume one agent's tools or CLI without a
  fallback.
- Keep them general. A project's own rules belong in that project's files.
- Write the `description` as a "use when…" trigger.
- When a skill borrows from other work, say so in `CREDITS.md` and keep the
  licence notice it requires.

## Checking a change

```shell
claude plugin validate .
npx prettier@3 --prose-wrap always --check '**/*.md'
```
