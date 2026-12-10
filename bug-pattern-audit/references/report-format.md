# Report format

Read this reference before preparing the report. Write in the user's language. Use the assessments already established and preserve uncertainty where evidence is insufficient. Fill in the template with substantive results. Remove the angle-bracketed prompts and any empty optional subsections.

## Reporting rules

- Include findings under **Defects** when reproduced in a reachable scenario or established from code. List hypotheses and improvements separately and exclude them from the defect count.
- Use one entry per underlying cause. Merge duplicates across categories and separate independent causes and fixes. Preserve finding IDs when revising the report.
- For each finding, state the expected behavior and its basis, the failure conditions, the observed or inferred result, and the impact on the user or system. Cite sources for material conditions or mark them as unknown.
- Link to exact code locations at the recorded commit SHA. When web links are unavailable, give the path, lines, and snapshot identifier. For local changes, explain that a commit link shows only the base revision.
- For a reproduction, state the environment, revision tested, check performed, and result. Identify material mocks and limitations. Explain why a synthetic scenario or a result from a different revision applies to the code under review.
- Justify priority briefly using specific conditions. For a hypothesis, distinguish verification urgency from fix priority. For an improvement with no established defect, write “No defect established” and explain the expected benefit. Severity of harm may be inapplicable.
- Under **Next step**, give the smallest action that will verify a missing prerequisite or fix the cause, together with a criterion for checking the result. Add a detail block after the table only when the causal chain needs more explanation than the table provides.
- Report actual coverage. Use **Checked** when you have examined a category throughout the selected scope. Use **Partial** for sampling, inaccessible code, or material gaps. Otherwise, use **Unchecked** or **Not applicable** and give the reason. A statement that no defects were found applies only to the coverage reported.
- For a diff audit, present findings attributable to the selected changes. Use related code to verify their behavior. Identify any significant out-of-scope issue separately and state that it falls outside the completed audit.
- When new information becomes available, update affected conclusions and priorities and explain why they changed. Repeat checks whose results depend on that information.

## Template

```markdown
# Bug Pattern Audit

## 1. Audit scope

- Repository and revision: <repository, SHA, and local changes if any>.
- Scope: <entire snapshot, modules, or diff with comparison base>.
- Categories: <selected categories, with exclusions and reasons listed under coverage>.
- Environments: <static analysis, local checks, and any provided environments with their revisions>.
- Material conditions and limitations: <confirmed conditions with references, unknown prerequisites, and limits of the checks>.

## 2. Defects

<Briefly state the number of defects and the most significant impacts. If none were found, qualify that conclusion by the coverage achieved.>

| ID | Finding and evidence | Strength of evidence | Impact and severity | Fix priority and conditions | Next step |
| --- | --- | --- | --- | --- | --- |
| <ID> | <violation, conditions, basis for the expectation, and references> | <evidence level> | <impact and severity rating> | <priority, rationale, and unknown conditions> | <action and criterion for checking the result> |

## 3. Hypotheses and improvements

### Hypotheses

| ID | Finding and evidence | Strength of evidence | Impact and severity | Fix priority and conditions | Next step |
| --- | --- | --- | --- | --- | --- |
| <ID> | <suspicion, evidence, and missing prerequisite> | Hypothesis | <conditional impact and severity rating> | <conditional priority or “Undetermined”> | <check, urgency, and criterion for checking the result> |

### Improvements

| ID | Finding and evidence | Strength of evidence | Impact and severity | Fix priority and conditions | Next step |
| --- | --- | --- | --- | --- | --- |
| <ID> | <proposal and basis for the expected benefit> | No defect established | <expected benefit and severity of harm if applicable> | <justified priority or “Undetermined”> | <action and criterion for checking the benefit> |

## 4. Coverage and limitations

| Category | Status | Scope examined and verification method | Gaps or reason the category is inapplicable |
| --- | --- | --- | --- |
| <category> | <Checked / Partial / Unchecked / Not applicable> | <modules, execution paths, analysis, or checks> | <what remains and why> |

<Briefly list the checks performed and their results. Identify checks that could not start or finish because of environment issues and explain how this limits the conclusions.>

<If relevant, briefly record significant suspicions that were ruled out or confirmed acceptable limitations, together with the reasoning.>

## 5. Questions for clarification

<Ask up to three questions if needed. For each, state which finding, assessment, or next step the answer would change.>
```
