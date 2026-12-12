# Peer review and response (Nature style)

This file turns a manuscript into a review, and a review into a revision. It covers both sides: reviewing someone else's paper with the structure Nature actually uses, and answering reviews with a task table that an editor can audit. The taxonomy and the frequencies below are distilled from the published description of the nature-review-studio project (mumdark), itself distilled from 1,287 Nature Peer Review Files published in 2025-2026; the prose, templates and tool here are ours.

## 1. The twelve concern axes

Every review comment belongs to one axis. Naming the axis makes the comment actionable and prevents the same objection being raised three times in different words.

| Axis | What it questions | Hits in 1,287 PRFs | Default severity |
|---|---|---:|---|
| experimental-design | controls, replicates, model systems, dose or time points | 6776 | major |
| figures-and-tables | what a panel shows, axes, statistics, caption completeness | 6379 | minor |
| claim-moderation | whether the claim is stronger than the data | 3824 | minor-major |
| novelty-significance | what is new relative to the literature | 3185 | major |
| reproducibility | protocols, code, data, versions, seeds | 2751 | major |
| writing-clarity | structure, length, terminology, readability | 2513 | minor |
| data-resource-quality | annotation, completeness, accession, provenance | 1153 | minor-major |
| clinical-validity | cohort, endpoint, generalisability | 1149 | major |
| mechanism-evidence | whether the mechanism is demonstrated, not assumed | 875 | major |
| mechanistic-vs-correlative | correlation presented as causation | 516 | major |
| statistical-rigor | n, power, test, correction, multiplicity | 465 | major |
| ethical-governance | approvals, consent, dual use, biosafety | 83 | major |

Read the frequency column as how often reviewers raise it, not how important it is. Experimental design is the most common complaint and is usually minor; ethical governance is rare and almost always major.

## 2. Severity

Three levels, assigned per manuscript rather than per axis:

| Level | Criterion |
|---|---|
| major | the claim cannot stand without it: a missing control, an unsupported conclusion, an unreproducible method |
| minor-major | it changes the reading for part of the paper: a missing subgroup, an overstated sentence, an incomplete annotation set |
| minor | presentation: axis limits, wording, an added reference |

Same axis, different manuscript: incomplete annotation files are major for a data-resource paper and minor for a mechanism paper. Say which, and say why in one clause.

## 3. Reviewer sets

A review is not one voice. Match the number of reviewers and their roles to the paper's fingerprint.

| Fingerprint | Reviewers | Roles |
|---|---|---|
| wet-lab mechanism | 3 | mechanism, experimental design, figures |
| cohort + machine learning (clinical) | 5 | clinical validity, ML, statistics, ethics, figures |
| observation + theory | 3 | mechanism, statistics, writing |
| large-scale data + tool | 4 | data quality, reproducibility, experimental design, figures |
| review or Perspective | 2 | novelty and significance, writing clarity |
| mixed multi-method | 4-5 | combine as needed |

Method families observed across the same corpus (a paper can carry several): review-theory 1177, data-resource 778, machine learning 588, wet-lab 492, omics 457, imaging 424, clinical 413, simulation 146, unspecified 20.

## 4. The review report

Four parts, in this order:

1. **Editor letter** - the decision (accept, minor revision, major revision, reject) and, in two or three sentences, the one or two reasons that decide it. No new information that is absent from the reviews.
2. **Reviewers** - one block per reviewer: a two-to-four sentence overall assessment that names the paper's strength, then major points, then minor points. Each reviewer has a role in the header (mechanism, statistics, clinical validity, ...) and ends with a confidence level (high, medium, low).
3. **Synthesis** - the concerns raised by more than one reviewer, each with the reviewers who raised it, its axis and its severity. This is what the editor reads first.
4. **Revision task table** - one row per concern: id, reviewer, concern, strategy, status, required input, expected output, blocking yes/no.

**Evidence anchoring.** Every major point names where it bites: the section, the figure, the panel, the sentence. A point that cannot be located is not yet a review point; it is a feeling.

**Ordering.** Within a reviewer, major points come before minor ones, and both are ordered by what the paper most needs, not by the order the reviewer noticed them.

## 5. Reviewing responsibly

- Judge the paper that was submitted, not the paper you would have written. A request for a new field, a new cohort or a new model system is a rejection in disguise; say so plainly instead.
- Separate wrong from would-be-stronger. A missing control is wrong; an extra analysis is stronger.
- Do not demand a citation of your own work as a condition.
- State uncertainty: I could not tell from Methods §2.3 whether ... beats the authors failed to ...
- Confidential comments to the editor exist for ethics, misconduct and conflicts; do not hide scientific objections there.
- A review of a theory or Perspective has no new data to check: judge the argument, the definitions, the scope and the falsifiable consequences.
- A review of a data or tool paper checks the schema, the licence, the versioning and the one-command reproduction path.

## 6. Twenty-one response strategies

Every response is one of three moves: accept and add, reduce the claim, or disagree and delegate.

**A. Accept and add** - acknowledge_and_correct; clarify_existing_content; add_textual_explanation; add_reference; add_method_detail; add_statistical_analysis; add_robustness_analysis; add_control; add_experiment; add_validation_dataset; provide_data_or_code.

**B. Reduce the claim** - moderate_claim; change_terminology; restructure_figure; move_content_to_supplement; withdraw_claim.

**C. Disagree or delegate** - explain_infeasibility; respectfully_disagree; request_editor_adjudication; defer_to_future_work.

Choose the smallest move that answers the objection. Adding an experiment when moderating one sentence would do is as bad as the reverse: it inflates the paper and hides the real issue.

## 7. Eight statuses

| Status | Meaning |
|---|---|
| DONE | changed, and the change is visible in the revised manuscript |
| DRAFTED | changed in the response only, not yet in the manuscript |
| TODO_TEXT | a text edit is owed |
| TODO_ANALYSIS | an analysis is owed |
| TODO_EXPERIMENT | an experiment is owed |
| TODO_AUTHOR_CONFIRM | a change is recommended but the author must decide |
| NOT_FEASIBLE | cannot be done, with a reason |
| PROPOSED_DISAGREEMENT | a polite rebuttal is recommended |

The status is a claim about the manuscript, not about the letter. DRAFTED is the state that gets revision letters rejected.

## 8. The revision loop

1. Run the review yourself before submitting: assign the reviewer set, write the three reviews, and fix what a hostile but competent reader would find (self-review mode).
2. When the real reviews arrive, map every comment to an axis and a severity; merge duplicates into synthesis concerns.
3. Choose a strategy per concern, write the task table, and mark blocking rows first.
4. Revise the manuscript; after each change, move the row to DONE and record the location (section, figure, panel).
5. Re-run the gates: prose (section 17), POS audit for Chinese (section 23), format (section 18).
6. Write the response letter from the task table, not from memory: point, action, location, and the evidence that it worked.

## 9. The polish loop

Polishing is the last pass, not the first: revise the argument, then the sentences, then the surfaces.

- Argument: one limitation paragraph, no abstract caveat, every claim with its measure and condition (section 17).
- Grammar: the seven POS classes, verb weakening first (section 23).
- Tone: lexicon tiers, sentence shapes, the measured gate (section 21).
- Format: template assembly and the format checker (section 18).

Each pass has its own gate; do not merge them into one reading, and do not let a polish pass change a number.

## 10. Sources

- Taxonomy, frequencies and status list: distilled from the published description of nature-review-studio (https://github.com/mumdark/nature-review-studio), itself distilled from 1,287 Nature Peer Review Files (2025-2026). No text or code from that project is copied; the prose, templates and tool here are ours.
- Review ethics: COPE Ethical Guidelines for Peer Reviewers; ICMJE reviewer responsibilities; Nature Portfolio peer-review policy.
- Section and gate rules: this skill, sections 17, 18, 21, 23.
