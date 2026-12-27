---
title: BPP 属于多项式层次。
---

我们知道$\mathrm{RP} \subseteq \mathrm{NP}$：硬币的接受词是一个证书。对于$\mathrm{BPP}$，一个接受词无法证明任何内容，因为非成员也可能拥有类似的词。截至2026年12月25日，$\mathrm{BPP} \subseteq \mathrm{NP}$是否成立尚不清楚。但两个量词就足够了。

::: theorem thm:bppr-sigma-two (斯皮瑟、加斯、劳滕曼) {lean="none: Mathlib has no classes defined by coins and no polynomial hierarchy"}
$\mathrm{BPP} \subseteq \Sigma_2^p \cap \Pi_2^p$.
:::

兰兰证明了$\mathrm{BPP}$属于该层次，本发现了第@sipser1983层。此处的简短证明由克·劳滕曼给出@lautemann1983。有关该层次各类的详情见@def:phie-hierarchy。

想法：设$S_x \subseteq \{0, 1\}^m$为接受$x$的硬币词的集合。若$x \in A$，则$S_x$几乎包含一切。若$x \notin A$，则它仅是极小部分。对于$u \in \{0, 1\}^m$设
$$ S_x \oplus u = \{ s \oplus u : s \in S_x \} $$
设集合*平移*为 $u$，其中 $\oplus$ 在每一位上加上字母并取模 $2$。一个大集合的若干次平移可以覆盖整个空间（@fig:bppr-shifts）。而小集合的相同次数的平移无法覆盖整个空间。 “存在平移能覆盖每个点” 的形式是 $\exists \forall$。

::: figure fig:bppr-shifts {fig=d14-bppr-shifts width=0.95}
$16$个长度为$4$的词作为单元格。左图是一个包含$14$个词的集合，以及它平移一个词$u$后的结果：它们共同覆盖所有单元格。右图是一个包含$2$个词的集合及其四个平移结果：它们最多覆盖$8$个单元格。
:::

::: example ex:bppr-shifts (十六个词中有十四个词)
设$m = 4$，设$S$有$14$个词，除$a$和$b$（@fig:bppr-shifts）外。集合$S \oplus u_1$仅缺少$a \oplus u_1$和$b \oplus u_1$，而$S \oplus u_2$仅缺少$a \oplus u_2$和$b \oplus u_2$。存在一个共同缺失词当且仅当$u_1 \oplus u_2$是$0$或$a \oplus b$。因此，对每个$u_1$，$14$个$16$个词中的$u_2$给出两种移位，覆盖所有内容。

一个仅包含$2$个词的集合，经四次平移最多覆盖$4 \cdot 2 = 8$个词。
:::

会有 $m$ 次转移，因此误差必须小于 $\frac1m$。@sec:bppr-amplify 的投票使 $m$ 乘以因子 $k$，但误差在 $k$ 中呈指数下降。

::: proof
一台误差很小的机器。设$M$为处理$A \in \mathrm{BPP}$问题的机器，对长度为$n$的输入使用$p = p(n) \geq 1$枚硬币。运行$M$共$k = 90p$次，并取多数结果。这需要$m = 90 p^2$枚硬币。如同@thm:bppr-amplification，具有优势$\frac16$，其误差至多为
$$ e^{-2k/36} = e^{-5p} < \frac{1}{90 p^2} = \frac1m . $$
对于不等式，$90 p^2 e^{-5p}$是$0.606\ldots$对于$p = 1$。从$p$到$p + 1$，它乘以因子$\bigl( 1 + \frac1p \bigr)^2 e^{-5} \leq 4 e^{-5} < 1$。

设$S_x \subseteq \{0, 1\}^m$是新机器接受$x$时所用的硬币串的集合。我们断言
$$ x \in A \iff \exists u_1, \dots, u_m \; \forall r \; \; r \oplus u_i \in S_x \text{ for some } i , $$ {#eq:bppr-shifts}
其中所有词的长度都是$m$。注意，$r \oplus u_i \in S_x$与$r \in S_x \oplus u_i$意思相同。

*成员。* 设 $x \in A$。独立且均匀地选择 $u_1, \dots, u_m$。固定 $r$。则每个词 $r \oplus u_i$ 均匀分布，因此它不在 $S_x$ 中的概率小于 $\frac1m$。这 $m$ 个词相互独立，所以它们全部都不在 $S_x$ 中的概率小于 $m^{-m}$。由并集界限可知，存在某个 $r$ 没有被覆盖的概率小于
$$ 2^m \cdot m^{-m} = \Bigl( \frac2m \Bigr)^m < 1 . $$
所以存在一种$u_1, \dots, u_m$的选择，能覆盖所有$r$。

非会员。设 $x \notin A$。则 $|S_x| < \frac{2^m}{m}$。$m$个集合 $S_x \oplus u_i$ 共计少于 $2^m$ 个元素。因此，对于每种平移的选择，总有一些 $r$ 未被覆盖。

*水平。* 给定 $x$、$u_1, \dots, u_m$ 和 $r$，一台确定性机器计算出 $m$ 个单词 $r \oplus u_i$，并以这些单词为硬币运行新机器。这一过程耗时多项式。第一个块有 $m^2$ 个字母。我们给出 $r$；它也有 $m^2$ 个字母，我们只保留前 $m$ 个。因此 @eq:bppr-shifts 的形式与 @def:phie-hierarchy 相同，取 $k = 2$，且 $A \in \Sigma_2^p$。

*另一类。* 补集$\overline{A}$也在$\mathrm{BPP}$中：把$M$的回答反过来即可。所以$\overline{A} \in \Sigma_2^p$，也就是说$A \in \Pi_2^p$。
:::

关于量词的定理现在给出了关于硬币的定理。

::: corollary cor:bppr-p-np (如果 P = NP，那么硬币帮不上忙) {lean="none: Mathlib has no such classes"}
如果 $\mathrm{P} = \mathrm{NP}$，那么 $\mathrm{BPP} = \mathrm{P}$。
:::

::: proof
若$\mathrm{P} = \mathrm{NP}$，则$\mathrm{NP}$对取补封闭，因此$\Sigma_1^p \subseteq \Pi_1^p$。由@thm:phie-collapse取$k = 1$可知，整个层次结构是$\mathrm{NP}$，即$\mathrm{P}$。由该定理，$\mathrm{BPP} \subseteq \mathrm{P}$。
:::

@fig:bppr-classes汇总了我们已经证明的关于这些类别的结论。对大多数类别对，我们不知道包含关系是否严格。例如，截至 2026 年 12 月 25 日，$\mathrm{BPP} = \mathrm{NEXP}$是否成立仍然是未解决的问题。

::: figure fig:bppr-classes {fig=d14-bppr-classes width=0.8}
随机化类别及其相邻类别。一条线从某个类别向上连到更大的类别。阴影类别是用硬币定义的类别。
:::

::: check chk:bppr-sigma-two
1. 设$S$包含$15$个长度为$4$的单词（是从全部$16$个这样的单词中选出的）。有多少对$(u_1, u_2)$不能覆盖所有单词？
2. 在证明中，对属于该集合的输入，我们在哪里用到误差小于$\frac1m$？对不属于的输入呢？
3. 利用该定理证明：若$\mathrm{NP} \subseteq \mathrm{BPP}$，则$\mathrm{NP} \subseteq \Pi_2^p$。为什么这不算新结果？
:::
