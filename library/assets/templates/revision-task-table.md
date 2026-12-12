# Revision task table

One row per concern. Status is a claim about the manuscript, not about the letter.

| Id | Reviewer | Concern | Axis | Strategy | Status | Required input | Expected output | Blocks reply |
|---|---|---|---|---|---|---|---|---|
| T1 | | | | | | | | |

## Strategies

**Accept and add:** acknowledge_and_correct, clarify_existing_content, add_textual_explanation, add_reference, add_method_detail, add_statistical_analysis, add_robustness_analysis, add_control, add_experiment, add_validation_dataset, provide_data_or_code.

**Reduce the claim:** moderate_claim, change_terminology, restructure_figure, move_content_to_supplement, withdraw_claim.

**Disagree or delegate:** explain_infeasibility, respectfully_disagree, request_editor_adjudication, defer_to_future_work.

## Statuses

DONE (visible in the revised manuscript) · DRAFTED (response only) · TODO_TEXT · TODO_ANALYSIS · TODO_EXPERIMENT · TODO_AUTHOR_CONFIRM · NOT_FEASIBLE · PROPOSED_DISAGREEMENT.

## Rules

- Choose the smallest move that answers the objection.
- Mark blocking rows first; they decide the reply date.
- Every DONE row records where: section, figure, panel, sentence.
