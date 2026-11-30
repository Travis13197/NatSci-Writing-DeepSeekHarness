# Paper-writing playbook: from a blank page to a submission without AI tone

This is the order of operations. Each stage produces one artefact and has one gate; do not start the next stage until the gate passes. The playbook assumes the evidence exists; when it does not, the gate says so instead of letting prose cover the gap.

## Stage 0 — the claim (one sentence)

Write one sentence with three parts: the object, the measure, the condition.

> The residue-level readout reaches 0.91 accuracy on 34 held-out families, against 0.78 for a composition-matched baseline.

If a part is missing, stop: the paper is not ready to be written. A claim without a measure becomes an adjective; a claim without a condition becomes a generalisation. Both read generated because they are unfalsifiable.

**Gate 0**: the sentence survives the question "how would a reviewer falsify this?".

## Stage 1 — the evidence map

A table with one row per claim: claim | figure/table | statistic (n, test, interval) | status (supported / not detected / superseded). Anything marked "not detected" is written as not detected.

**Gate 1**: no claim without a row; no row without a number.

## Stage 2 — the outline

Use the journal section order (section 18; Nature default). Then decide the **claim ladder**: which claim each display item carries, in the order the reader needs it. A figure that carries no claim is deleted or moved to Extended Data.

**Gate 2**: every display item maps to one claim; every claim maps to one display item.

## Stage 3 — paragraph contracts

Write each section as a sequence of paragraphs with a fixed function. One function per paragraph, first sentence carries it.

**Abstract (Nature, 150–200 words)**: context (one sentence) → gap (one) → what we did (one) → the strongest number (one or two) → what it changes (one). No citation, no limitation, no "here we".

**Introduction (4 moves)**: the specific unresolved question → what the best existing work does and why it does not answer it → what this paper measures and how → the one result that changes the picture. Keep related work to one paragraph per family, each ending on its limitation.

**Results (6 moves, in the order the evidence was actually obtained)**: existence → mechanism → diversity or generality → coverage or scale → origin or boundary condition → the failure mode. Each paragraph: question, design, observation with the number, interpretation one sentence, boundary one sentence.

**Discussion (3 moves)**: what the results mean mechanistically → where the claim stops (one paragraph, condition → scope → consequence) → what a reader can now do that they could not before. No recap of the abstract.

**Methods**: reproduce, do not narrate. Parameters, versions, thresholds, seeds, software. Past tense, passive acceptable.

**Conclusion**: one paragraph, the claim at its calibrated strength, no new limitation.

**Gate 3**: every paragraph's first sentence is a claim or a question, never a topic label.

## Stage 4 — the sentence pass

Now, and only now, run the language rules: register for the field (section 22), lexicon tiers, sentence shapes, and the prose gate.

- One claim per sentence; qualifier adjacent to what it limits.
- Verbs at the evidence ceiling: *measured, reduced by 12%, failed to replicate, is consistent with*.
- No adjective the data cannot carry.
- No template contrast, no tricolon rhythm, no recap tails, no meta-commentary (section 21).
- Repeat the exact technical noun; do not cycle synonyms.

**Gate 4**: `python tools/check_prose_style.py --gate draft.md` is clean; read the abstract aloud once.

## Stage 5 — assembly and format

Assemble into the journal template (section 18), then run the format checker. Fix the first failure before the next.

```bash
python tools/build_manuscript.py draft.md --journal nature --out build/draft.docx --report build/draft.json
python tools/check_journal_format.py build/draft.docx --journal nature
```

**Gate 5**: assembly reports no missing section; format checker reports no critical failure; every warning is written down.

## Stage 6 — the adversarial read

Read once as the reviewer who wants to reject it. For each of the twenty items below, write one line. Items that fail go back to the stage that owns them.

1. Is the claim in the title the claim in the abstract and the conclusion?
2. Does the abstract's strongest number appear in a figure?
3. Does each Results heading name a finding rather than a process?
4. Is there any sentence that reports what was run rather than what was found?
5. Does every causal verb have a perturbation behind it?
6. Is every comparison against a baseline, with its delta?
7. Is uncertainty stated once, where it matters?
8. Is there exactly one limitation paragraph?
9. Does the limitation paragraph change how a number must be read?
10. Is any limitation hidden in the supplement while the main text is silent?
11. Are there three examples where one would do?
12. Is any paragraph a restatement of the one before it?
13. Does any sentence survive being moved to another paper unchanged?
14. Is the related work a positioning paragraph or a tour?
15. Are the figures ordered by argument, not by the order you ran them?
16. Does the Methods section let a competent stranger reproduce the result?
17. Is the same object called by the same name everywhere?
18. Are the numbers in the text, the figures and the tables identical?
19. Is the strongest claim in the paper also the best-supported one?
20. Would you put your name on the boundary statement?

**Gate 6**: all twenty answered; anything unresolved is listed as a missing input, not smoothed over.

## Why LLM-drafted papers fail, and where

| Failure | What it looks like | Stage that owns it |
|---|---|---|
| Section-shaped text | Correct headings, no claim inside them | 0 and 2 |
| Claim laundering | A weak result repeated in stronger words each time | 1 and 4 |
| Evidence inflation | Three adjectives where one number belongs | 1 and 4 |
| Citation decoration | References that support the topic, not the sentence | 1 and 6 |
| Hedge fog | Every claim softened so nothing is asserted | 0 and 4 |
| Template symmetry | Every section the same length regardless of evidence | 2 and 3 |
| Process narration | "We first … then … finally …" | 3 |
| Recap prose | Each paragraph ends by restating itself | 3 and 4 |

## The director prompt

When one model must produce the whole paper, give it this sequence explicitly; do not ask for "a paper".

> Write in this order and stop at each gate. (1) One sentence: object, measure, condition. (2) Evidence table: claim, figure, statistic, status. (3) Outline: section order and claim ladder. (4) Paragraph contracts per section, one function per paragraph. (5) Sentence pass: field register, lexicon tiers, no template contrast or tricolon. (6) Assembly and format gates. (7) Twenty-item adversarial read. At every stage, if the evidence is missing, write "missing input" instead of prose.

## Sources

- Register and section rules: this skill's sections 17, 18, 21, 22.
- Community catalogues behind the failure modes: Wikipedia *Signs of AI writing*; ai-tells; humanise-text-skill; human-writing; lieflat-less-ai-tone.
