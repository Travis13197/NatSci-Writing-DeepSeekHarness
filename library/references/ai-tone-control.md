# AI tone in English academic prose: lexicon, shape and prompts

English AI tone is easier to name than Chinese AI tone and easier to machine-check at the word level, harder at the argument level. This file gives the working catalogue and the prompt patterns that prevent the tone at source. Chinese: ai-tone-control-zh.md. The whitelist discipline is shared: change what a rule names, not what merely feels generated.

## 0. Evidence standard

Three tiers are used, and they are not interchangeable:
- **Measured** — a frequency comparison in a named corpus (we cite the source).
- **Documented** — a publisher, editor or writing centre names the pattern as a problem, without a rate.
- **Consensus** — widely reported by reviewers and writing teachers but not measured; treat as a prompt to inspect, never as a gate.

Do not invent rates. If a claim has no measurement behind it, it is a judgement, and it belongs to the author, not to the checker.

**The one large measurement we do have, in our own genre.** Kobak and colleagues compared 15.1 million PubMed abstracts (2010–2024) against counterfactual word-frequency expectations. In 2024, at least 13.5% of abstracts show LLM assistance (up to 40% in some sub-corpora). Excess-frequency words are dominated by a small set: *delves* (r = 28.0), *underscores* (13.8), *showcasing* (10.7); excess prevalence gaps for *potential* 0.052, *findings* 0.041, *crucial* 0.037. The ten most discriminative words are *across, additionally, comprehensive, crucial, enhancing, exhibited, insights, notably, particularly, within* (Δ = 0.134). The number of excess words grew from 190 (2021) to 454 (2024), and 66% of the excess style words are verbs. Two consequences follow: this is a *biomedical abstract* measurement, not a universal law; and the signal is a distribution shift, so a single occurrence proves nothing.

**The lexicon drifts by model generation.** Wikipedia's catalogue is dated by period: 2023–mid-2024 (delve, boast, garner, intricate, interplay, landscape, meticulous, pivotal, tapestry, testament, vibrant, valuable), mid-2024–2025 (align with, bolster, crucial, emphasizing, enhance, enduring, fostering, highlighting, showcasing, underscore), 2025–2026 (leveraging, multifaceted, prioritize, foster, steadily, universally), mid-2026 onward (challenge, clearer, dependable, echoed). A 2026 manuscript stuffed with *delve* reads like a human imitating a 2023 model; **the absence of a word is not evidence of human writing**, and a synonym of an overused word is not automatically safe.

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
| Dangling -ing clause | “… , highlighting its role as a hub” | Trailing elevation with no evidence | Delete the clause; give the measurement |
| Synonym cycling | the model, the system, the framework, the approach | Elegant variation where one term is correct | Repeat the exact term |
| Unsourced attribution | “experts argue”, “it is widely regarded” | Authority without a citation | Name the study or delete |
| Era filler | “in today's rapidly evolving landscape” | Zero-information opening | The year, the dataset, the number |
| Sentence-initial additive chain | Additionally … Moreover … Furthermore … | Scaffolding instead of argument | Delete or move inside the sentence |

## 3. Paragraph and section shapes

- **The template paragraph**: topic sentence, three supports, recap. Every paragraph the same length and order. Repair by rebuilding the paragraph around its claim, not by swapping synonyms.
- **Symmetric sections**: every Results subsection the same size regardless of evidential weight. Space follows argument (section 17).
- **Uniform sentence length**: generated prose clusters in a narrow band. Human scientific prose mixes a six-word verdict with a forty-word mechanism sentence. Target CV 0.30–0.65 (section 17).
- **Glue sentences**: “Building on this, we next examine …” with no object, number or mechanism. Delete or replace with the result.
- **Bullet-ification**: an argument delivered as a list where the venue expects prose. Lists are for parameters, not for reasoning.

## 3A. Additional community-documented tells

These come from the audited community catalogues (Wikipedia's Signs of AI writing as summarised by the deslop checklist, ai-tells, humanise-text-skill, human-writing). Each is real in general prose; in journal prose, apply them only where the trigger is locatable.

| Tell | Example | Fix |
|---|---|---|
| False range | “from data collection to deployment” | Name the two ends only if they are the real scope; otherwise one item |
| Correlative overuse | “both accurate and efficient” | One predicate with its measure |
| Equivocation seesaw | “While X is true, Y is also true” as a paragraph shape | Take a position; put the counter-case where it belongs |
| Treadmill | A sentence that restates the previous one in new words | Delete |
| Uniform paragraph length | Every paragraph 4–5 sentences | Allowed to vary; space follows evidence |
| Five-paragraph essay | Intro, three points, conclusion, symmetrical | Section order follows the argument (section 18) |
| Puffery / legacy framing | “stands as a testament”, “marks a turning point” | The measured fact |
| Generic placeholder nouns | “the company”, “the user”, “the system” with no referent | The actual object, named once |
| Absence of specifics | No year, dataset, version or number | Add them; if unknown, mark as missing |

## 3B. Signals that are not tells here — do not “fix” them

De-AI-tone editing goes wrong when it repairs things that were never broken. In journal prose these are not evidence of generation, and changing them makes the text worse:

- **Curly quotation marks, Oxford-comma consistency, title case, emoji.** Markup habits, not authorship evidence; journals reformat anyway.
- **Perfect grammar and spelling.** Correctness is not a tell; deliberately introducing errors is not an edit.
- **Sentence-length variance on its own.** Measured comparisons find no stable difference; rhythm is a target only in the loose band of section 17.
- **Passive voice, nominalisation, long sentences.** Normal scientific register; repair only the specific nominalised action that hides a verb.
- **“Firstly / Secondly” in a venue that uses them**, and numbered equations, theorems or steps.
- **Repetition of a technical term.** Correct terminology beats elegant variation.
- **A single em dash, a single colon, a single metaphor.** Cluster evidence, not single instances.

## 4. Academic-specific tells

- **Methods boilerplate**: “Data were preprocessed using standard procedures.” Name the procedure, version and parameters.
- **Introduction ritual**: “In recent years, X has attracted increasing attention.” Replace with the specific unresolved question and the measured gap.
- **Aim sentence.** Replace “In this study, we aim to investigate …” with the contribution. An empirical abstract gives the main observation and comparison. A theory Perspective names the proposed relation, the assumptions it requires and the decision or test it informs.
- **Novelty inflation**: “for the first time” without a search date and comparator; “to the best of our knowledge” as a shield rather than a search record.
- **Hedged result**: “appears to suggest a trend towards improvement.” Give the estimate and interval; calibrate once, where it matters.
- **Discussion recap**: a paragraph that restates the abstract. Replace with the mechanism, the boundary and the consequence.
- **Conclusion promise.** Replace “opens new avenues for future research” with a scientific consequence. In a theory Perspective, name the application or test the argument motivates and its applicable conditions.

## 5. Prompts

**Negative prompt (paste into the system or style instruction):**

1. No “not X but Y”, “not only X but also Y”, “rather than”; state the claim affirmatively, and let X be a real alternative.
2. No “it is important to note”, “to some extent”, “further research is needed”, or generic disclaimers.
3. No delve, tapestry, testament, pivotal, intricate, showcase, boast, garner, vibrant, landscape, realm, nuanced, multifaceted, seamless, holistic, comprehensive, paradigm, transformative, groundbreaking, unprecedented, state-of-the-art, cutting-edge.
4. No “In recent years …”, “In this study, we aim to …”, “In this article, we will …”, “In summary/Overall”; start with the question or the result.
5. No trailing “, highlighting / underscoring / reflecting …” clauses; delete the clause and give the measurement.
6. No sentence-initial chains of “Additionally / Moreover / Furthermore”; move the connector inside or delete it.
7. No tricolon as default rhythm; vary list length and keep the item you can evidence.
8. No em-dash punchlines, no signpost colons, no bulletising a causal argument.
9. No stacked hedges (“may potentially suggest”); one calibrated modal per claim, with its source.
10. No era filler (“in today's rapidly evolving landscape”); give the year, dataset or number.
11. No synonym cycling for the same entity; repeat the exact technical noun.
12. No unsourced “experts argue”, “it is widely regarded”, “studies have shown”. When a draft is generated, never invent numbers, citations, mechanisms or limitations, and never convert a null result into a positive one by rewording.

**Positive prompt:**

1. Open the paragraph with its claim. Give the underlying measurement, figure, citation or derivation and the conditions needed to interpret it.
2. Vary sentence length deliberately: a short verdict beside a long qualified mechanism sentence; allow paragraphs of two and of eight sentences.
3. Name the mechanism, not its benefit: “the alignment step”, not “the advantage”.
4. One claim per sentence; put the qualifier next to what it limits, not in a closing caveat.
5. Prefer exact verbs: measured, reduced by 12%, failed to replicate, held out — over evaluative adjectives.
6. State uncertainty once, with its source (n, interval, assumption).
7. Prefer repeating the correct technical noun over elegant variation.
8. Keep observation and interpretation apart; interpretation belongs in the discussion, with its own evidence.
9. Include one limitation the data actually show, in one sentence, where it changes the reading.
10. Match journal register: past tense for what was done, present for established fact.
11. Preserve the author's specific phrasing; edit only what a named rule covers.
12. Leave one sentence slightly awkward but precise rather than smooth and empty; in a generated draft, rewrite sentence by sentence instead of paraphrasing globally.

## 6. Machine-checkable versus judgement

| Machine-checkable | Human judgement |
|---|---|
| Tier-1 lexicon density; template-contrast regexes; dash/colon counts; recap-tail density; sentence-length CV; nominalisation ratio; citation superscript placement | Whether a paragraph argues; whether an adjective is evidenced; whether a boundary is honestly placed; whether the tone matches the venue |

Tools: python tools/check_prose_style.py --metrics and --gate (section 17); journal assembly gates in section 18.

## 7. Sources

- Wikipedia, Signs of AI writing: https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing (period-dated catalogue; revision 1385842594)
- Kobak, González-Márquez, Horvát & Lause, *Delving into LLM-assisted writing in biomedical publications through excess vocabulary*: https://arxiv.org/abs/2406.07016 ; Science Advances version https://doi.org/10.1126/sciadv.adt3813
- Juzek & Ward, *Why Does ChatGPT "Delve" So Much?*, COLING 2025: https://aclanthology.org/2025.coling-main.426/
- AI Smells field guide: https://github.com/williamsmithedward/pyvbaanalysis/blob/main/docs/AI-Smells-Agents-Avoid.md
- Publisher and writing-centre guidance on AI-assisted text (Nature Portfolio, Science/AAAS, ICMJE, COPE); see ai-use-and-writing-integrity.md.
- Chinese counterpart and its measured corpus: https://github.com/linhucong814-cyber/lieflat-less-ai-tone (see ai-tone-control-zh.md).
- The two prompt lists above are written for this skill; they encode the rules in sections 1–4 and section 17 of SKILL.md rather than quoting any single source.
