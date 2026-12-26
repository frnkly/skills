# skills

Agent skills for my own projects.

| Skill                                        | Use it to                                                                                                                                                          |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [`code-review`](skills/code-review/SKILL.md) | Review a pull request, branch, local change, design doc or ADR. It reports only findings it can prove, with a verdict and a risk level, and never edits your code. |

## Install

**Claude Code, on your computer**

```shell
claude plugin marketplace add frnkly/skills
claude plugin install frnkly@frnkly
```

Then run `/frnkly:code-review`, or ask for a review.

**Claude Code in the cloud, and claude.ai**

Add this repository as a marketplace at
[claude.ai/customize/plugins](https://claude.ai/customize/plugins), turn on the
`frnkly` plugin, and start a new session.

**Other agents**

```shell
npx skills add frnkly/skills
```

A plugin install follows this repository's latest commit once you update it. A
copy made with `npx skills` is updated with `npx skills update`.

## How `code-review` learns a project

It needs no setup. It reads the project's own `AGENTS.md` or `CLAUDE.md`,
contributing guide, docs and decision records. Anything they say must never
happen to security, privacy or data is treated as a hard rule, and breaking it
is Critical. When a change edits those files, the review takes its rules from
the base branch.

A project with its own code review skill keeps using that one: this skill steps
aside.

## Licence

[MIT](LICENSE). See [CREDITS.md](CREDITS.md) for the work it builds on.
