# maintainability-review skill

A code-review skill for Claude Code that audits a scope through **both** of Franco's other skills at once: the [`coding`](https://github.com/fgilio/coding-skill) skill and the [`polish`](https://github.com/fgilio/polish-skill) skill. It checks the scope against the `coding` rules and runs the `polish` panel over it in parallel, merges the findings into one deduplicated, prioritized list, and verifies each one against the cited lines.

The review covers style, naming, structure, ownership, and long-term maintenance. It does not look for bugs.

Everything lives in [SKILL.md](skills/maintainability-review/SKILL.md). The `fgilio-review` skill next to it is another name for the same skill, for callers that ask for it by that name.

## Modes

One skill, three modes, selected by the first argument:

- **report (default)**: `/maintainability-review` presents the merged findings. Writes no code.
- **address**: `/maintainability-review address` applies the confirmed fixes and the checklist in dependency order, then runs the repo's checks and reverts any fix that breaks them. In a non-interactive routine it applies the checklist alone and leaves the findings that need confirmation on the PR, or in the report when there is no PR.
- **comment**: `/maintainability-review comment` posts the findings as a single PR review, with one inline comment per finding at the relevant lines where possible.

Optionally scope the review (without `--scope` it is inferred from context: uncommitted changes, the branch, or the whole project when the request covers it or there is no diff):

```text
/maintainability-review --scope=changes
/maintainability-review address --scope=branch
/maintainability-review comment 65  # target a specific PR
```

The commands above assume a skills-directory install. Installed as a plugin, skills are namespaced as `/<plugin>:<skill>`, so the command becomes `/maintainability-review:maintainability-review`.

## Requirements

The `coding` and `polish` skills must be available in the session, since this skill orchestrates them. Both ship from the same [fgilio marketplace](https://github.com/fgilio/claude-plugins). `comment` mode needs whatever GitHub tooling the session provides for posting PR review comments.

## Installation

### As a plugin

Installs through the [fgilio marketplace](https://github.com/fgilio/claude-plugins) and receives updates as the skill evolves. The manifest declares `coding` and `polish` as [plugin dependencies](https://code.claude.com/docs/en/plugin-dependencies), so the install pulls them in:

```text
/plugin marketplace add fgilio/claude-plugins
/plugin install maintainability-review@fgilio
```

### Manual clone

Install the [coding skill](https://github.com/fgilio/coding-skill#manual-clone) and the [polish skill](https://github.com/fgilio/polish-skill#manual-clone) first. Manual clones do not resolve plugin dependencies.

Clone and symlink both skills into your Claude Code skills directory:

```bash
git clone https://github.com/fgilio/maintainability-review-skill.git ~/dev/skills/maintainability-review-skill
ln -s ~/dev/skills/maintainability-review-skill/skills/maintainability-review ~/.claude/skills/maintainability-review
ln -s ~/dev/skills/maintainability-review-skill/skills/fgilio-review ~/.claude/skills/fgilio-review
```

The `fgilio-review` link serves callers that ask for that name. It reads the skill through the `maintainability-review` link next to it, so an install that has the first link needs the second.

This path also works with any agent that supports the open [Agent Skills](https://agentskills.io) format. Updates require a manual `git pull`.

## Development

```bash
bun install
bun run check
```

`bun install` installs the pinned tools from `bun.lock` and the pre-commit hook, which formats and lints the staged Markdown, JSON and YAML. `bun run check` runs the format and Markdown gates. CI also runs the prose and plugin checks. [fleet/README.md](https://github.com/fgilio/claude-plugins/blob/main/fleet/README.md) in the marketplace repository describes the standard and the shared workflow that checks it.

## License

[MIT](LICENSE)
