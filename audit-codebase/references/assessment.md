# Assessing findings

Read this reference before assessing the first finding. Assess strength of evidence, severity, and fix priority independently. Cite sources for material conditions and identify any that remain unknown.

## Type of finding

- Classify a finding as a defect when the evidence establishes a violation of expected behavior in a supported scenario. Identify what establishes the expectation, such as a requirement, contract, documentation, agreed behavior, or justified invariant.
- If the conclusion depends on a material unverified assumption, keep it as a hypothesis and state how to test it.
- Classify an opportunity to simplify code or increase performance headroom as an improvement when no violation has been established. Record an accepted limitation together with the basis for accepting it.
- Duplication, a cache, implicit state, a repeated request, or a background task alone does not establish a defect.

## Strength of evidence

| Level | Criterion | What to record |
| --- | --- | --- |
| **Reproduced** | A check in an available environment demonstrated the violation in a reachable scenario. | Conditions, actions, expected and actual results, revision, environment, level at which the check ran, and any material dependency substitutions. |
| **Established from code** | The analysis traces a reachable causal chain from the triggering conditions to the violation and accounts for the relevant safeguards. | Code locations, the basis for the expectation, necessary conditions, and why the safeguards fail to prevent the problem. |
| **Hypothesis** | A material prerequisite or link in the causal chain remains unverified. | Available evidence, the specific gap, and the next step that could confirm or rule out the suspicion. |

Sufficient code analysis can establish a defect without a reproduction or a recorded incident.

Once the causal chain is established, uncertainty about how often the scenario occurs or how important it is affects priority. Rate the strength of the evidence from what is known about the violation itself.

Synthetic tests and mocks establish only the properties they exercise. If a test substitutes for a material prerequisite, establish separately that the condition is reachable in the product. When a check ran on a different revision, explain why its result applies to the selected snapshot.

## Severity

Assess the harm **if the failure occurs**. Identify the affected scenario, data, or users, the extent of the impact, and whether recovery is possible. Consider frequency separately when assigning priority.

| Severity | Criterion |
| --- | --- |
| **High** | Substantial data loss or disclosure, significant harm, or prolonged disruption of a key scenario. |
| **Medium** | Disruption of a limited scenario, an incorrect result, or a lost action for which recovery is available. |
| **Low** | A local inconvenience, impaired diagnostics, or minor resource consumption with limited consequences. |
| **Undetermined** | Information about the nature or extent of the impact is missing. Identify what is missing. A conditional assessment is acceptable. |

For hypotheses, describe the impact as possible. Distinguish established effects from further consequences that are still conjectural. State the scope precisely. Failure of one feature alone does not establish failure of the entire product.

## Fix priority

Use the available material to establish the conditions relevant to the finding.

1. In which supported scenario does the failure occur, and how important is that scenario to users?
2. Can the necessary conditions arise in the usage under consideration? What evidence is there about frequency or recurrence?
3. How extensive are the effects, how long do they last, and are they reversible?
4. Is there a verified workaround or recovery procedure acceptable for this use?
5. Which unknown conditions could change the decision to fix the issue?

Avoid numerical probabilities without data and arbitrary scoring formulas. Briefly explain the priority in terms of the scenario, impact, and recovery options.

| Priority | Criterion |
| --- | --- |
| **P0 — immediate** | Ongoing critical harm or a halt to the product's core operation has been confirmed. Immediate intervention is necessary. |
| **P1 — next up** | Serious harm is reachable in current use and there is no acceptable workaround or recovery. |
| **P2 — planned** | A significant failure affects a limited scenario, or its effects can be acceptably contained or recovered from. |
| **P3 — low** | The impact in current scenarios is minor and the fix can be deferred. |
| **Undetermined** | Material information needed to choose a priority is missing. List the conditions on which the decision depends. |

High severity alone does not determine priority. A hypothesis backed by limited evidence can still require urgent verification.

Account for product maturity through specific scenarios, volumes, requirements, and recovery options. Labels such as “MVP,” “pilot,” or “production” alone do not determine priority.

For performance and storage growth, establish a violation through measurements or sufficient analysis of costs and supported volumes. If a violation remains unproven, classify the risk as a hypothesis or an improvement. Once a violation is established, uncertainty about current load affects its priority and applicability to current use.

## Missing information and conditional assessments

Proceed with the checks you can perform without requiring a preliminary product questionnaire. Use evidence from code, configuration, documentation, and the provided environment, stating where it applies. Distinguish supported capabilities, the known current configuration, and planned modes of operation.

When conditions materially affect the decision, give a conditional assessment.

> Provisionally P1 under condition X, or P3 under condition Y. Z is unknown. Check Z to resolve the priority.

Supply concrete conditions and reasons. If you cannot state them, leave the priority undetermined. For a confirmed future mode of operation, state the readiness condition, for example “fix before enabling X.”

For a hypothesis, state how urgently it needs **verification** (immediately, next up, or as planned work) and why. Leave the **fix** priority undetermined or conditional until the necessary prerequisites have been verified. Exclude hypotheses from the confirmed defect count.

When further context or evidence becomes available, reassess the affected findings. Preserve each finding's ID and state briefly which new information changed the conclusion.
