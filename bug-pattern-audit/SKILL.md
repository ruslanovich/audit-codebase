---
name: bug-pattern-audit
description: Audit a codebase for recurring bug patterns at a user-selected revision or scope, investigate candidate defects, and report evidence, impact, and conditional fix priorities. Use for repository audits, checks such as implicit state machines, or re-evaluating audit findings. The workflow produces an audit report without implementing product fixes.
---

# Bug Pattern Audit

Examine the full selected scope for each selected category, investigate the basis for each finding, and prepare a report. Write in the user's language.

When asked to reassess existing findings, use the original report, new information, and targeted checks to define the scope. Perform a full audit when the request calls for one. If you have only the report, describe your work as a review of the reasoning behind its findings.

## General rules

- Work as an auditor. Inspect the code and use isolated checks where appropriate. Product fixes are a separate task. The audit can run in any suitable agent interface mode.
- Use the tools available to you and follow the applicable project instructions. Reading and searching the source is sufficient for a static audit. Use commands, a browser, connectors, or additional agents according to need and availability.
- Isolate checks. Temporary verification files and test data are acceptable. Preserve the user's changes. On a provided development or test environment, respect the permitted operations and isolate data and external effects. Deploying, running migrations, or reconfiguring shared environments requires separate authorization unless already granted.
- Treat catalog patterns as leads. Establish the violation of expected behavior and show that the necessary conditions are reachable. Check the relevant safeguards.
- Assess strength of evidence, severity, and fix priority separately. State unknown conditions explicitly. Priority can be conditional or undetermined.
- Investigate one category at a time across the entire selected scope. Do not stop at a sample or a preset number of findings. An audit may yield no findings. Record unexamined areas in the coverage report.

## 1. Establish the scope

Use the request and the existing context. Ask for more information only when it is essential to identify what to audit or to carry out a necessary action.

| Parameter | Default if the user does not specify |
| --- | --- |
| Repository | Use the repository where you are already working. |
| Revision (SHA, MR/PR, branch, tag, or working tree) | Audit the current working tree. Record the base SHA and whether there are local changes, including what they contain. |
| Scope (entire snapshot, modules or directories, or diff) | Audit the entire repository at the selected revision. |
| Audit categories | Select every applicable category from the catalog. |
| Available environments and constraints (optional) | Use static analysis and available isolated local checks. |

Resolve a selected branch, tag, or MR/PR to a specific SHA at the start. Record which revision of the MR/PR you are auditing. By default, use its source branch at the recorded head SHA. Keep the snapshot the user specified even if a newer revision becomes available.

An MR/PR selects the code revision. Auditing only its changes requires an explicit request to review the diff. Record the base and head revisions and the comparison method. Read related code to understand the behavior of the changes and tie findings to the selected scope.

For local changes, account separately for staged changes, unstaged changes, and relevant untracked files. A base SHA alone cannot identify them. Work from a stable snapshot. If the source changes during the audit, identify which checks are affected and whether their results still apply.

Use the available material to establish briefly what the product does and how the selected revision is expected to behave. Investigate load, the importance of a scenario, and recovery options as specific findings warrant. Proceed without requiring the user to fill out a product usage description.

For a provided environment, establish its revision, purpose, and available checks. Report results from a different or unknown revision separately and justify their applicability to the selected code. Record an unavailable environment as a limitation and continue with the analysis you can perform.

## 2. Select categories and plan coverage

Read the [category catalog](references/categories.md). Investigate the categories the user requested, including custom checks. If the user supplied no list, select all applicable catalog categories. Explain why any category is inapplicable.

Identify the parts of the codebase and execution paths relevant to each selected category. Include related source, configuration, data schemas, and existing tests according to their effect on the behavior under review. Use search matches to navigate, then inspect the implementation before drawing conclusions.

Record the category order and track what remains to be checked, what has been checked, and what is inaccessible. Mark coverage as partial where material gaps remain. Limit any claim of exhaustive coverage to the work actually completed.

## 3. Investigate one category and verify candidate findings

Trace the implementations relevant to the category throughout the selected scope. For each possible violation:

1. **Explain the suspicion.** What behavior is expected, what establishes that expectation, what could go wrong, and under which conditions?
2. **Look for counterevidence.** Check related code and mechanisms that could prevent the failure or explain why the behavior is acceptable.
3. **Resolve the specific uncertainty.** Choose sufficient code analysis or a targeted check in an available environment.
4. **Conclude the investigation** once the evidence supports a determination. If a material prerequisite cannot be verified with the available means, keep the finding as a hypothesis and identify the missing evidence and the next step.

Choose checks that answer the question at hand. A causal chain established by the code can be sufficient without running tests. Distinguish environment setup failures from product defects.

Assess each candidate using the next section. Move on to the next category once you have examined the accessible scope of the current one and recorded results and gaps. Continue the rest of the audit if an individual check is blocked.

## 4. Assess the finding

Read the [assessment rules](references/assessment.md) before classifying the first candidate. Distinguish defects, hypotheses, improvements, and ruled-out suspicions. Apply the evidence, severity, and priority criteria in that reference.

Cite the source for each material prerequisite. Where context is missing, give a conditional or undetermined priority and a concrete way to resolve the uncertainty. For hypotheses, state the urgency of verification separately. Account for product maturity through specific use cases, volumes, requirements, and recovery options.

## 5. Prepare the report

Read the [report format](references/report-format.md). Consolidate duplicates, separate independent causes, and check that the conclusions match the actual coverage. State the exact snapshot, evidence, limitations, and next actions.

If the user later clarifies the context, reassess affected findings and preserve their IDs. Repeat any checks whose results depend on the new information.

## Working notes and resuming the audit

Keep progress in the agent's working context or in a temporary file outside the installable skill directory. Record:

- The repository, snapshot, scope, environments, selected categories, and coverage status for each.
- For each candidate, its ID and categories, code location, expected behavior and its source, conditions, consequences, evidence, safeguards checked, unknown prerequisites, assessment, and next step.
- Checks performed and their results, blockers, and remaining work.

When resuming, recover these notes, verify the revision, and continue where you left off. Read the references at the points indicated above. Reopen a reference when its rules are no longer available in context.
