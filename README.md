# Bug Pattern Audit

A skill for **Codex and Claude Code** that checks a codebase for recurring bug patterns. It works through the selected [audit categories](bug-pattern-audit/references/categories.md) in turn, investigates suspected defects, and reports the evidence, impact, and fix priority for its findings.

The catalog covers 12 categories, from **implicit state machines** and data consistency to access control, concurrency, and cancellation of asynchronous tasks. The skill assesses strength of evidence, severity, and fix priority separately. The report records which conditions remain unknown.

## Install and invoke the skill

Copy the entire `bug-pattern-audit` folder, including `references`, to one of the following locations.

| Agent | For one project | For all local projects |
| --- | --- | --- |
| Codex | `<project>/.agents/skills/bug-pattern-audit/` | `~/.agents/skills/bug-pattern-audit/` |
| Claude Code | `<project>/.claude/skills/bug-pattern-audit/` | `~/.claude/skills/bug-pattern-audit/` |

Clone the repository and enter the checkout.

```sh
gh repo clone ruslanovich/bug-pattern-audit
cd bug-pattern-audit
```

Choose the installation directory for your agent. For a project-only installation, use its absolute skills directory from the table above.

```sh
skills_dir=~/.agents/skills   # Codex
```

```sh
skills_dir=~/.claude/skills   # Claude Code
```

From the checkout, copy the package, then start a new session in the project you want to audit.

```sh
mkdir -p "$skills_dir/bug-pattern-audit" && cp -R bug-pattern-audit/. "$skills_dir/bug-pattern-audit/"
```

If you installed the earlier version under its previous name, move that copy out of your skills directory once the new name is available.

**Codex**

```text
$bug-pattern-audit Audit the current repository at commit <SHA>.
```

**Claude Code**

```text
/bug-pattern-audit Audit the current repository at commit <SHA>.
```

Both agents use the same skill folder and the [Agent Skills format](https://agentskills.io/specification). For installation paths and invocation details, see the [Codex documentation](https://learn.chatgpt.com/docs/build-skills) and the [Claude Code documentation](https://code.claude.com/docs/en/skills).

## What to specify

Supply information the agent does not already have and specify any choices that differ from the defaults.

| Parameter | What you can specify | Default |
| --- | --- | --- |
| **Repository** | URL or local directory. | The repository where the agent is working. |
| **Revision** | Commit SHA, merge request or pull request (MR/PR), branch, tag, or working tree with local changes. | The current working tree. The agent records the base SHA and local changes. |
| **Audit scope** | The entire snapshot, selected modules or directories, or changes relative to another revision. | The entire repository at the selected revision. |
| **Audit categories** | Entries from the [catalog](bug-pattern-audit/references/categories.md) or checks of your own. | All applicable categories in the catalog. |
| **Available environments and constraints** (optional) | A development or test environment and the permitted checks, such as functional checks on test data with load testing excluded. | Static analysis and available isolated local checks. |

**An MR/PR selects the revision to audit.** To limit the audit to its changes, explicitly request “only the diff of this MR/PR.” The agent records the exact revisions and comparison scope in the report.

## How the audit works

The agent establishes the scope, selects the categories, and examines the full scope one category at a time. For each suspected defect, it checks the expected behavior, the conditions needed for failure, and any mechanisms that could prevent it. It runs isolated checks in an available environment when needed. Fixing product code is a separate task.

[SKILL.md](bug-pattern-audit/SKILL.md) defines the workflow. The agent consults each reference when it needs it.

| File | When to use it |
| --- | --- |
| [categories.md](bug-pattern-audit/references/categories.md) | When choosing categories and planning coverage. |
| [assessment.md](bug-pattern-audit/references/assessment.md) | Before assessing the first finding. |
| [report-format.md](bug-pattern-audit/references/report-format.md) | When preparing the report. |

## What you get

The report presents defects with supporting evidence, lists hypotheses and improvements separately, and gives severity, fix priority, and next steps. It records actual coverage and limitations for each category.

When the available information is insufficient to prioritize a fix, the agent gives a conditional assessment or leaves the priority undetermined. After reading the report, you can clarify how the product is used and ask the agent to revisit the affected assessments.
