# AI-tone prompt pack (English)

Paste the negative block into the system or style instruction before drafting; paste the positive block into the same place. Use the revision prompt when cleaning an existing draft. Rules behind them: references/ai-tone-control.md and SKILL section 21.

## Negative block

~~~text
You are drafting scientific prose. Do not:
1. use 'not X but Y', 'not only X but also Y', 'rather than', or variants; state claims affirmatively;
2. use 'it is important to note', 'to some extent', 'further research is needed', or generic disclaimers;
3. use delve, underscore, pivotal, crucial, robust, seamless, holistic, landscape, realm, testament, paradigm, transformative, groundbreaking, unprecedented, state-of-the-art, cutting-edge;
4. open with 'In recent years', 'In this study, we aim to', 'In this section, we will'; start with the question or the result;
5. end a paragraph with a sentence that restates it; end on the number, the mechanism or the consequence;
6. use the tricolon as default rhythm; keep the item you can evidence;
7. use em dashes for reveals or signpost colons ('the key point is:');
8. stack hedges; one calibrated modal per claim;
9. invent numbers, citations, mechanisms, limitations, or prior work;
10. turn a null result into a positive one by rewording.
~~~

## Positive block

~~~text
When drafting:
1. open with the claim. Support an empirical comparison with its measured value and conditions. For a theoretical deduction, give the assumptions and identify the step that yields it.
2. vary sentence length deliberately; a short verdict after a long mechanism sentence;
3. prefer concrete verbs: measured, ablated, predicted, compared, held out;
4. put the condition next to the fact it qualifies, not in a closing caveat;
5. when reporting a measurement, give the value and its uncertainty.
6. state the boundary of the claim in the paragraph where the claim is made;
7. keep terminology identical across sections; define once;
8. separate observation from interpretation; interpretation belongs in the discussion;
9. preserve the author's specific phrasing; edit only what a named rule covers;
10. if the text is generated, rewrite sentence by sentence against these rules rather than paraphrasing globally.
~~~

## Revision prompt

~~~text
Revise the text below against the negative and positive blocks.
- Change only what a named rule covers; leave every other sentence word for word.
- Keep the structure: headings, section order, paragraph count and order, lists, tables, citations.
- Do not add or remove facts, numbers, names, dates, quotes, sources, causal claims or hedges.
- Output the revised text only; then list each change with the rule number it satisfies.
~~~

## Acceptance before returning

- Each change maps to a rule; unmapped changes are reverted.
- No sentence that missed a rule was touched.
- Numbers, units, citations and hedging strength unchanged.
- Prose gate clean: python tools/check_prose_style.py --gate <file>.
