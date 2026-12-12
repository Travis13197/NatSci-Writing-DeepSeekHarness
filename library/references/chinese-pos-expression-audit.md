# Chinese POS-expression audit (词性—表达审计)

This file governs the grammar layer of Chinese scientific prose: part-of-speech misuse, verbs buried in nouns, redundant particles and preposition frames, broken clause structure, collocation errors and register slips. It sits below AI tone: the tone rules judge whether a paragraph sounds generated, this audit judges whether a sentence is well formed. Both gates run, in this order: grammar first, then argument, then tone.

## 0. Three rules

1. Change only what a listed trigger names; anything else stays word for word.
2. Information is conserved: no fact, number, qualifier or causal link is added or removed, and a part-of-speech fix never changes claim strength.
3. Structure is untouched: sections, paragraphs, figures, tables and citations keep their places.

## 1. The seven classes

| Class | Symptom | Machine-checkable | Priority |
|---|---|---|---|
| A POS misuse | noun as verb, adjective as noun, wrong measure word, adverb on a noun | partly | high |
| B Verb weakening | 进行/作出/给予/予以/加以 + noun; abstract nouns as subjects; 有着/存在着 | largely | highest |
| C Modifiers and particles | 的 chains, 地/得 confusion, 15+ character premodifiers, redundant 一个 | partly | high |
| D Preposition frames | 对于……来说, 在……方面, 通过……的方式, 由于……的原因 | largely | high |
| E Clause structure | passive overuse, missing subject or object, inverted order, stacked 把 | partly | medium |
| F Collocation | verb-object, modifier-head, measure-word mismatches | rarely | medium |
| G Register | colloquial words, coinages, hard translations, jargon | rarely | medium |

## 2. Verb weakening (the most common defect)

An action is packed into a noun and a generic verb is hung in front. The sentence loses its actor and its object.

| Trigger | Example | Rewrite |
|---|---|---|
| 进行/作出/给予/予以/加以 + noun | 对数据进行了分析 | 分析了数据 |
| 对……进行…… | 对模型进行了评估 | 评估了模型 |
| abstract noun as subject | 该方法的实现依赖于…… | 该方法依赖…… |
| 有着/存在着/具有 | 该体系存在着不足 | 该体系有不足 |
| 起到/发挥……作用 | 起到了促进作用 | 促进了 |
| stacked 是……的 | 这是由误差导致的 | 误差导致了这一现象 |

One repair only: restore the verb, demote the noun to object or adjunct, and keep any number that was there.

## 3. Modifiers and particles

| Trigger | Example | Rewrite |
|---|---|---|
| 的 chain of three or more | 一个能够满足多种场景需求的方法的实现的路径 | split the sentence; modifiers become predicates |
| premodifier over 15 characters | 一个能够在低资源条件下稳定运行的模型 | 该模型在低资源条件下仍能稳定运行 |
| 地/得 confusion | 显著的提高 / 运行的很好 | 显著地提高 / 运行得很好 |
| double quantity words | 一个关于用户增长的一套新方法 | 一套新的用户增长方法 |
| stacked adjectives | 重要关键的突出问题 | keep one; turn the rest into facts |
| redundant 所 | 我们所进行的研究 | 我们的研究 |

## 4. Preposition frames

Chinese borrowed these frames from translated English; deleting them moves the subject forward and shortens the sentence.

| Trigger | Example | Rewrite |
|---|---|---|
| 对于……来说 / 对……而言 | 对于早期团队来说，招人最难 | 早期团队最难的是招人 |
| 在……方面 / 就……而言 | 在精度方面，该方法更优 | 该方法精度更高 |
| 通过……的方式 | 通过采样的方式获得 | 采样获得 |
| 由于……的原因 | 由于样本量小的原因 | 样本量小，导致…… |
| 关于……的问题 | 关于收敛性的问题 | 收敛性问题 |
| paired 因为……所以…… | 因为噪声大，所以误差高 | keep one connector |

## 5. Clause structure and collocation

- Passive: use 被 only with an agent; otherwise state the fact directly (该结论被认为具有意义 → 该结论有意义).
- Missing subject or object: 通过实验，使误差下降 → 实验使误差下降.
- Inverted order: 进行了深入的对比分析 → 深入对比了…….
- Collocation: 提高 pairs with 水平/效率, 提升 pairs with 质量/能力; 数据 does not 表明, 结果 does; 一条 does not modify 方法, 一种 does.

Collocation has no general rule. Check a paper in the same field rather than trusting intuition.

## 6. Register

Colloquial words (搞, 弄, 特别, 挺), coinages (可解释性化), hard translations (进行一个……的操作) and business jargon (赋能, 抓手, 闭环) are replaced by plain written Chinese or deleted.

## 7. Audit procedure (twelve steps)

1. Read once, marking sentences whose predicate slot holds a noun.
2. Search 进行/作出/给予/予以/加以; restore the verb or drop the frame.
3. Search 有着/存在着/具有/起到/发挥; same.
4. Search 的 chains and premodifiers over fifteen characters.
5. Search 地 and 得; check the adverbial/complement split.
6. Search the preposition frames in section 4.
7. Search 被; keep it only where an agent acts.
8. Check every clause for a subject and an object.
9. Spot-check verb-object, modifier-head and measure-word collocations.
10. List colloquial words, coinages and hard translations.
11. Run the checker: python tools/check_prose_style.py --gate draft.md.
12. Re-read the rewritten paragraphs and confirm that no claim changed strength.

## 8. Machine versus judgement

| Machine-checkable | Human only |
|---|---|
| 进行/作出/给予/予以/加以 frames, 有着/存在着, preposition frames, 的 chains, long premodifiers, 地/得, colloquial lexicon, AI lexicon | collocation, measure words, whether a word is used in an accepted extended sense, register fit, whether a deletion changed the claim |

## 9. Relationship to AI tone

The POS audit asks whether a sentence is well formed; the AI-tone gate asks whether a paragraph is genuine. Order of work: grammar, then argument, then tone. Reversing it polishes a broken sentence into something that sounds even more generated.

## 10. Sources

- Modern Chinese grammar: 黄伯荣、廖序东《现代汉语》; 朱德熙《语法讲义》.
- Chinese technical-writing standards: GB/T 15834 (punctuation), GB/T 15835 (numbers), journal author guidelines.
- Community practice: lieflat-less-ai-tone (whitelist method), humanise-text-skill and ai-tells (structural markers).
- This file turns those frameworks into an executable audit table; the triggers and rewrites are ours.
