# Discipline registers: AI/CS, life sciences, mathematics and physics

AI tone is not one thing across fields. The same sentence that reads as cautious and scholarly in a biology paper reads as empty in a mathematics paper, and as under-specified in a systems paper. This file gives the register each field actually uses, the AI-tone failure modes specific to it, and the rewrite. The general catalogue is in ai-tone-control.md; the end-to-end workflow is in paper-writing-playbook.md.

## 0. What a register is

A register is a contract about four things: **what counts as evidence**, **how strong a verb may be**, **what must be defined before use**, and **what the reader is assumed to know**. Get the register wrong and no amount of de-AI-tone editing helps: the text reads generated because it is answering a different question than the one the field asks.

| Field | Evidence unit | Verb ceiling | Definition duty | Assumed reader |
|---|---|---|---|---|
| AI / CS | benchmark, ablation, held-out set, complexity bound | “we show”, “improves by”, “reduces” | every metric, dataset split, baseline | knows the task, not your method |
| Life sciences | measurement with n, control, replicate, endpoint | “is associated with”, “is required for”, “we detected” | every assay, antibody, strain, threshold | knows the biology, not your system |
| Mathematics | proof, counterexample, construction | “we prove”, “it follows”, “there exists” | every symbol before first use; every hypothesis | knows the definitions you gave |
| Physics | measurement with uncertainty, model with assumptions | “we measure”, “is consistent with”, “we bound” | every apparatus, fit range, systematic | knows the formalism, not your setup |

## 1. AI / computer science

**Register.** Claim first, then the mechanism, then the number, then the ablation that makes the number attributable. Related work is a positioning device, not a literature review. Novelty is claimed by naming the delta, never by the word “novel”.

**Field-specific AI-tone failures:**

| Failure | Example | Fix |
|---|---|---|
| Capability adjective without a task | “a powerful framework for reasoning” | name the task, the split and the metric |
| Contribution list as abstraction | “Our contributions are threefold: we propose, we design, we evaluate” | one sentence per contribution with its evidence |
| Benchmark name as argument | “outperforms SOTA on three benchmarks” | name the baselines, the delta and the variance |
| Ablation narrated as process | “We first remove X, then we remove Y” | state what each removal establishes |
| Complexity claim without bound | “scales efficiently” | the asymptotic bound and the measured wall-clock |
| Related-work tour | “Recently, many works have explored …” | one sentence per competing family, and what it cannot do |

**Before / after.**
> AI: “We propose a novel and powerful framework that achieves state-of-the-art performance across a wide range of tasks.”
> Field: “The method keeps the alignment step and drops the extra parameters. On 34 held-out families it reaches 0.91 accuracy, against 0.78 for a composition-matched baseline; without the step, 0.74.”

## 2. Life sciences

**Register.** Observation before mechanism. For empirical comparisons, specify the system, the independent sample size and the control. Causal verbs are earned by perturbation, not by correlation. The figure does the argument; the text says what the figure shows and what it does not.

**Field-specific AI-tone failures:**

| Failure | Example | Fix |
|---|---|---|
| Mechanism leap | “X drives tumour progression” from an association | “X is associated with …; silencing X reduced … in 3 of 4 models” |
| Assay without parameters | “cells were analysed by western blot” | antibody, dilution, lysis buffer, replicate count |
| “Significantly” without a test | “significantly increased” | the test, n, correction and effect size |
| Model-organism overreach | “this pathway controls development” from one cell line | name the system and the boundary |
| Figure walkthrough | “As shown in Fig. 3A, …” repeated per panel | one sentence for the figure's claim; panels in the caption |
| Generic significance | “provides new insights into disease” | the specific inference a reader can now make |

**Before / after.**
> AI: “Our findings shed light on the intricate mechanisms underlying disease progression and open new avenues for therapy.”
> Field: “In the 34 held-out families, loss of the alignment step reduced accuracy from 0.91 to 0.74 (n = 400 domains, two-sided permutation test, p = 0.003). The step is required for the gain; the extra parameters are not.”

## 3. Mathematics

**Register.** Definition, statement, proof. Nothing is asserted before it is defined; nothing is claimed without its hypothesis; “clearly” and “obviously” are placeholders for a missing line. Beauty is not an argument.

**Field-specific AI-tone failures:**

| Failure | Example | Fix |
|---|---|---|
| Undefined symbol | “the operator T is bounded” with T introduced two pages later | define before use, in the same sentence |
| Missing hypothesis | “the minimum is attained” | state compactness or coercivity |
| Proof by assertion | “It is easy to see that …” | the actual line, or a citation |
| Promotional adjective | “an elegant and powerful technique” | delete; the theorem is the claim |
| Overgeneralised theorem | “for all graphs” after a proof for trees | the exact class, with the counterexample |
| AI-style roadmap | “The remainder of this paper is organised as follows” | delete; section titles carry it |

**Before / after.**
> AI: “We present a novel and elegant approach that provides deep insights into the structure of the problem.”
> Field: “Theorem 2. For every finite connected graph G with n ≥ 3, the quantity R(G) is at most n − 1, with equality if and only if G is a tree.”

## 4. Physics

**Register.** Measurement, uncertainty, model, assumption. The number is never alone: it carries its systematic, its fit range and its convention. “Consistent with” is a quantitative statement, not a hedge.

**Field-specific AI-tone failures:**

| Failure | Example | Fix |
|---|---|---|
| Number without uncertainty | “we measure 3.14” | value ± statistical ± systematic, with the fit range |
| Model-free claim | “the data prove the mechanism” | the model, its assumptions and the alternative it excludes |
| Unit or convention drift | mixing eV and meV across sections | one unit system, stated once |
| Grandiose framing | “reshapes our understanding of the universe” | the measured quantity and its implication, one sentence |
| Citation as authority | “as is well known” | the reference, or the derivation |
| Simulation presented as observation | “we observe” for a simulated run | “the simulation yields”, with the code and seeds |

**Before / after.**
> AI: “Our groundbreaking results provide unprecedented insight into the fundamental nature of the phenomenon.”
> Field: “Across the three runs we measure κ = 0.42 ± 0.03 (stat) ± 0.05 (syst), consistent with the prediction of 0.45 within 1σ.”

## 5. Cross-field rules that prevent most AI tone

1. **One claim per paragraph.** Open with the relation. Support empirical comparisons with the effect size, system and conditions. For a theoretical deduction, identify the objects, assumptions and domain.
2. **Define before use**, whether a symbol, an assay or a metric.
3. **Verb ceiling**: use the strongest verb the evidence allows and no stronger; state uncertainty once, next to the claim.
4. **No adjective that the data cannot carry**: elegant, powerful, novel, robust, comprehensive, unprecedented.
5. **Figures carry the argument**; the text says what each figure establishes and what it does not.
6. **Related work positions, does not tour**; one sentence per family, with its limitation.
7. **Limitations are one paragraph**, condition → scope → consequence (section 17).
8. **The reader is a specialist in the field, not in your method**; never explain the field, always define the method.

## 6. Synthetic biology: switches, assembly and system design

For a synthetic-biology Perspective, start with the design goal of building a biological system with a specified function. Modular parts, standard interfaces and quantitative characterisation support reusable design. State how the proposed framework addresses a specific decision across the levels actually in scope. If the authors name it **SynBioMath**, preserve that name and define its range at first use; do not infer universal coverage from the label.

Follow the manuscript's objects from gene-switch states through interactions between parts to the functions of circuits and devices. Boolean logic represents discrete input–output relationships. Dynamical reachability requires initial states and update rules. ODEs describe how defined molecular quantities change with time given kinetic assumptions. Show which biological quantity connects two levels and which decision depends on it. See §13 of nature-perspective-production.md for a worked example.

Do not use one expression curve as a stand-in for the field-level problem. “Response” may be retained after it is tied to a measurable quantity or state; it must not blur fluorescence, transcript abundance, protein concentration, state switching and DNA orientation. Keep scientifically supported causal predicates and necessary-condition statements when their derivation or mechanism warrants them.

> **Counterexample:** “We combine Boolean networks and ODEs into SynBioMath, a unified framework for switches, circuits and systems.” This names tools and levels but gives no biological relation, scope, assumptions or design consequence.
>
> **Replacement scaffold:** “SynBioMath connects [defined switch state] to [part-assembly relation] within [specified circuit/system scope]. Boolean logic determines [discrete design choice]; ODEs describe [molecular quantity over time]. Under [assumptions], [mechanistic relation] implies [design consequence or falsifiable prediction] for [target decision].” Replace every bracket with an author-sourced definition or derivation. In a pure theory abstract, state this relation, its assumptions, scope and supported design decision; a single case or percentage across selected windows can illustrate an application but does not by itself define the theory's contribution.

## 7. Sources

- Community catalogues used for the failure modes: Wikipedia *Signs of AI writing* (revision 1385842594, November 2026, via the deslop checklist); ai-tells; humanise-text-skill; human-writing; lieflat-less-ai-tone (Chinese).
- Field registers are drawn from the target journals' author guidelines and from the reference style of the fields themselves (NeurIPS/ACL, Nature/Cell, Annals/Inventiones, PRL); verify against the current guide at submission.
