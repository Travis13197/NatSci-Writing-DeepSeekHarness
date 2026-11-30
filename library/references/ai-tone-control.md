# AI tone in English academic prose: lexicon, shape and prompts

English AI tone is easier to name than Chinese AI tone and easier to machine-check at the word level, harder at the argument level. This file gives the working catalogue and the prompt patterns that prevent the tone at source. Chinese: ai-tone-control-zh.md. The whitelist discipline is shared: change what a rule names, not what merely feels generated.

## 0. Evidence standard

Three tiers are used, and they are not interchangeable:
- **Measured** — a frequency comparison in a named corpus (we cite the source).
- **Documented** — a publisher, editor or writing centre names the pattern as a problem, without a rate.
- **Consensus** — widely reported by reviewers and writing teachers but not measured; treat as a prompt to inspect, never as a gate.

Do not invent rates. If a claim has no measurement behind it, it is a judgement, and it belongs to the author, not to the checker.

## 1. Lexicon

**Tier 1 — default ban in scientific prose** (documented as overused in generated text; each has a plainer replacement):

| Ban | Use instead |
|---|---|
| delve into | examine, test, measure |
| underscore, highlight (figurative) | show, indicate (with the object) |
| pivotal, crucial, vital, paramount | (delete; state the consequence) |
| robust, seamless, holistic, comprehensive | (state the perturbation, the interface, the scope) |
| leverage (verb) | use, exploit |
| showcase, boast, garner | show, obtain, attract |
| landscape, realm, tapestry, testament | field, area, evidence of |
| nuanced, multifaceted, intricate | (say which factors) |
| meticulous, commendable | (delete) |
| foster, navigate (figurative) | support, resolve |
| paradigm, transformative, groundbreaking, unprecedented, state-of-the-art, cutting-edge | (name the prior state and the delta) |

**Tier 2 — keep only with an exact technical meaning**: significant (with a test), substantial (with a magnitude), robust (with the perturbation resisted), comprehensive (with the scope), novel (with the specific new relation), general (with the class it generalises over).

Chinese equivalents are listed in ai-tone-control-zh.md; the same tiering applies.

## 2. Sentence shapes

| Shape | Example | Why it reads generated | Fix |
|---|---|---|---|
| Template contrast | “This is not a benchmark problem but a data problem.” | The negation invents an objection, then answers it | State the positive claim: “The failure is in the data.” |
| Escalating negation | “It is not just faster; it is a new way of working.” | Inflation without a measure | Give the number and the consequence |
| Tricolon as default rhythm | “fast, reliable and scalable” | Three adjectives where one is evidenced | Keep the measured one |
| Recap tail | “Overall, these results demonstrate …” | The paragraph already demonstrated it | Delete; end on the number |
| Meta-commentary | “In this section, we will explore …” | Describes the text instead of doing the work | Start with the claim |
| Empty intensifier | “remarkably”, “truly”, “incredibly” | Intensity instead of magnitude | Replace with the magnitude |
| Em-dash reveal | “The answer is simple — focus.” | Suspense habit; often ungrammatical in formal prose | Full sentence |
| Signpost colon | “The key point is: …” | The label carries no information | Delete the label |
| Hedge stack | “may potentially suggest” | Two modalities where one is calibrated | One calibrated modal |
| Nominalised action | “performed an evaluation of” | Verb buried in a noun | “evaluated” |

## 3. Paragraph and section shapes

- **The template paragraph**: topic sentence, three supports, recap. Every paragraph the same length and order. Repair by rebuilding the paragraph around its claim, not by swapping synonyms.
- **Symmetric sections**: every Results subsection the same size regardless of evidential weight. Space follows argument (section 17).
- **Uniform sentence length**: generated prose clusters in a narrow band. Human scientific prose mixes a six-word verdict with a forty-word mechanism sentence. Target CV 0.30–0.65 (section 17).
- **Glue sentences**: “Building on this, we next examine …” with no object, number or mechanism. Delete or replace with the result.
- **Bullet-ification**: an argument delivered as a list where the venue expects prose. Lists are for parameters, not for reasoning.

## 4. Academic-specific tells

- **Methods boilerplate**: “Data were preprocessed using standard procedures.” Name the procedure, version and parameters.
- **Introduction ritual**: “In recent years, X has attracted increasing attention.” Replace with the specific unresolved question and the measured gap.
- **Aim sentence**: “In this study, we aim to investigate …” State what was measured and what was found.
- **Novelty inflation**: “for the first time” without a search date and comparator; “to the best of our knowledge” as a shield rather than a search record.
- **Hedged result**: “appears to suggest a trend towards improvement.” Give the estimate and interval; calibrate once, where it matters.
- **Discussion recap**: a paragraph that restates the abstract. Replace with the mechanism, the boundary and the consequence.
- **Conclusion promise**: “opens new avenues for future research.” End on what was established, not on what might follow.

## 5. Prompts

**Negative prompt (paste into the system or style instruction):**

1. Do not use “not X but Y”, “not only X but also Y”, “rather than”, or their variants; state the claim affirmatively.
2. Do not use “it is important to note”, “to some extent”, “further research is needed”, or any generic disclaimer.
3. Do not use delve, underscore, pivotal, robust, seamless, holistic, landscape, realm, testament, paradigm, transformative, groundbreaking, unprecedented, state-of-the-art, cutting-edge.
4. Do not open with “In recent years …”, “In this study, we aim to …”, or “In this section, we will …”. Start with the question or the result.
5. Do not end a paragraph with a sentence that restates it; end on the number, the mechanism or the consequence.
6. Do not use the tricolon as a default rhythm; keep the item you can evidence.
7. Do not use em dashes for reveals or signpost colons (“the key point is:”).
8. Do not stack hedges; one calibrated modal per claim.
9. Never invent numbers, citations, mechanisms or limitations.
10. Do not convert a null result into a positive one by rewording.

**Positive prompt:**

1. Every paragraph opens with its claim; the rest carries evidence (number, condition, comparator).
2. Vary sentence length deliberately: a short verdict after a long mechanism sentence.
3. Prefer the concrete verb: measured, ablated, predicted, compared, held out.
4. Put the condition next to the fact it qualifies, not in a closing caveat.
5. Name the measure and its uncertainty; one number with an interval beats three adjectives.
6. State the boundary of the claim in the same paragraph where the claim is made.
7. Keep terminology identical across sections; define once.
8. Separate observation from interpretation; interpretation belongs in the discussion.
9. Preserve the author's own phrasing where it is already specific; edit only what a rule names.
10. When a draft is generated, rewrite sentence by sentence against rules 1–10 rather than paraphrasing globally.

## 6. Machine-checkable versus judgement

| Machine-checkable | Human judgement |
|---|---|
| Tier-1 lexicon density; template-contrast regexes; dash/colon counts; recap-tail density; sentence-length CV; nominalisation ratio; citation superscript placement | Whether a paragraph argues; whether an adjective is evidenced; whether a boundary is honestly placed; whether the tone matches the venue |

Tools: python tools/check_prose_style.py --metrics and --gate (section 17); journal assembly gates in section 18.

## 7. Sources

- Wikipedia, Signs of AI writing: https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing
- AI Smells field guide: https://github.com/williamsmithedward/pyvbaanalysis/blob/main/docs/AI-Smells-Agents-Avoid.md
- Publisher and writing-centre guidance on AI-assisted text (Nature Portfolio, Science/AAAS, ICMJE, COPE); see ai-use-and-writing-integrity.md.
- Chinese counterpart and its measured corpus: https://github.com/linhucong814-cyber/lieflat-less-ai-tone (see ai-tone-control-zh.md).
- The two prompt lists above are written for this skill; they encode the rules in sections 1–4 and section 17 of SKILL.md rather than quoting any single source.
