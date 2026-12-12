# POS-expression audit worksheet

Manuscript: ____________  Date: ____________  Auditor: ____________

Rules: references/chinese-pos-expression-audit.md. Change only what a trigger names; keep information and structure.

| # | Class | Trigger | Location (line / sentence) | Rewrite | Done |
|---|---|---|---|---|---|
| 1 | A POS misuse | noun in the predicate slot, adjective as object, wrong measure word | | | ☐ |
| 2 | B Verb weakening | 进行/作出/给予/予以/加以 + noun | | | ☐ |
| 3 | B Nominalised subject | abstract noun (实现/进行/开展) as subject | | | ☐ |
| 4 | B Empty verbs | 有着/存在着/具有/起到/发挥 | | | ☐ |
| 5 | C Particles | 的 chain of three or more, premodifier over 15 characters | | | ☐ |
| 6 | C 地/得 | adverbial or complement marked with 的 | | | ☐ |
| 7 | D Preposition frames | 对于……来说, 在……方面, 通过……的方式, 由于……的原因 | | | ☐ |
| 8 | E Clause structure | passive overuse, missing subject or object, inverted order | | | ☐ |
| 9 | F Collocation | verb-object, modifier-head, measure word | | | ☐ |
| 10 | G Register | colloquial, coinage, hard translation, jargon | | | ☐ |

## Machine pass

~~~bash
python tools/check_prose_style.py draft.md --gate
~~~

The checker reports locatable items; collocation, extended word senses and register fit stay with this worksheet.

## Before returning

- Every change maps to a row above; unmapped changes are reverted.
- Numbers, units, qualifiers and claim strength unchanged.
- Sentences that missed a rule are word for word.
