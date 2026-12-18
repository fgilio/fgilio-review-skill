---
name: fgilio-review
description: >
  Another name for the `maintainability-review` skill.
  Use when: a caller asks for `fgilio-review` by name.
argument-hint: "[report|address|comment] [--scope=changes|branch|project] [<PR number or URL>]"
user-invocable: true
disable-model-invocation: true
---

# fgilio-review

`fgilio-review` is another name for the `maintainability-review` skill, for callers that ask for it by this name.

Read [../maintainability-review/SKILL.md](../maintainability-review/SKILL.md), relative to this file, and follow it as the skill to run. Pass it the arguments of this invocation unchanged: the mode, the scope, and the PR. Where that file says "this skill" or "this skill's directory", it means `maintainability-review`.

When that file is missing, the install is incomplete: stop and say that the `maintainability-review` skill must be installed next to this one. Never run another review under this name.
