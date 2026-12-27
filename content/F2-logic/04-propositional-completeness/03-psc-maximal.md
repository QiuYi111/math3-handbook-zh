---
title: 最大一致集
---

一个赋值决定每一个公式。在本节中，我们寻找一组公式，它们具有相同的效果：这组公式是一致的，并且对每个$\varphi$都包含$\varphi$或$\neg \varphi$。这样的集合行为就像某个赋值下为真的一组公式，而林德鲍姆引理说明每个一致集合都属于某一个这样的集合。

## 最大一致集

::: definition def:psc-maximal-consistent (最大一致集)
一组公式$\Gamma$称为**最大一致集**，如果$\Gamma$是一致的，且对于每个公式$\varphi \notin \Gamma$，集合$\Gamma \cup \{\varphi\}$是不一致的。
:::

::: lean def:psc-maximal-consistent
:::

所以，无法向$\Gamma$中添加任何公式而不破坏一致性。一个例子来自赋值。设$v$为一个赋值，设$\Gamma_v$为满足$\overline{v}(\varphi) = 1$的公式$\varphi$的集合。则$\Gamma_v$由@cor:psc-satisfiable-consistent可知是一致的，因为$v$满足它。若$\varphi \notin \Gamma_v$，则$\overline{v}(\neg \varphi) = 1$，因此$\neg \varphi \in \Gamma_v$，且$\Gamma_v \cup \{\varphi\}$包含$\varphi$和$\neg \varphi$，它们推出$\bot$。所以$\Gamma_v$是极大一致集。@sec:psc-completeness的真值引理表明，每个极大一致集都具有这种形式（@exr:psc-maximal-is-assignment）。

::: proposition prop:psc-maximal-properties (最大一致集的性质)
设$\Gamma$是一个极大一致集。对所有公式$\varphi$和$\psi$：

1. 如果 $\Gamma \vdash \varphi$，那么 $\varphi \in \Gamma$；
2. $\bot \notin \Gamma$;
3. $\varphi$与$\neg \varphi$中恰好有一个在$\Gamma$内；
4. 当且仅当$\varphi \wedge \psi \in \Gamma$且$\varphi \in \Gamma$和$\psi \in \Gamma$；
5. $\varphi \vee \psi \in \Gamma$当且仅当 $\varphi \in \Gamma$或 $\psi \in \Gamma$；
6. 当且仅当 $\varphi \to \psi \in \Gamma$ 或 $\varphi \notin \Gamma$ 或 $\psi \in \Gamma$。
:::

::: proof
1. 假设$\Gamma \vdash \varphi$和$\varphi \notin \Gamma$。则由极大性得$\Gamma \cup \{\varphi\} \vdash \bot$，而消去（@prop:pnd-cut）可得$\Gamma \vdash \bot$，与一致性矛盾。
2. 如果 $\bot \in \Gamma$，那么 $\Gamma \vdash \bot$。
3. 并非两者皆然：$\varphi$与$\neg \varphi$通过${\to}\mathrm{E}$导出$\bot$。至少有一者成立：若$\varphi \notin \Gamma$，则$\Gamma \cup \{\varphi\}$不一致，因此由@prop:psc-consistent-iff的第3部分得$\Gamma \vdash \neg \varphi$，并由第1部分得$\neg \varphi \in \Gamma$。
4. 若$\varphi \wedge \psi \in \Gamma$，则${\wedge}\mathrm{E}$得出$\Gamma \vdash \varphi$和$\Gamma \vdash \psi$，且第一部分将二者置于$\Gamma$。反之，${\wedge}\mathrm{I}$得出$\Gamma \vdash \varphi \wedge \psi$。
5. 若$\varphi \in \Gamma$或$\psi \in \Gamma$，则${\vee}\mathrm{I}$推出$\Gamma \vdash \varphi \vee \psi$。反之，设$\varphi \vee \psi \in \Gamma$，且假设$\varphi \notin \Gamma$和$\psi \notin \Gamma$。由第3部分知$\neg \varphi \in \Gamma$和$\neg \psi \in \Gamma$。将${\vee}\mathrm{E}$应用于$\varphi \vee \psi$：在情形$[\varphi]^1$下，${\to}\mathrm{E}$与$\neg \varphi$得出$\bot$；在情形$[\psi]^2$下，${\to}\mathrm{E}$与$\neg \psi$得出$\bot$。因此得$\Gamma \vdash \bot$，这为假。
6. 若$\psi \in \Gamma$，则${\to}\mathrm{I}$无退化叶可得$\Gamma \vdash \varphi \to \psi$。若$\varphi \notin \Gamma$，则由第3条得$\neg \varphi \in \Gamma$。由$[\varphi]^1$与$\neg \varphi$，${\to}\mathrm{E}$得$\bot$，${\bot}\mathrm{E}$得$\psi$，${\to}\mathrm{I}^1$得$\varphi \to \psi$。反之，若$\varphi \to \psi \in \Gamma$且$\varphi \in \Gamma$，则${\to}\mathrm{E}$得$\Gamma \vdash \psi$，故$\psi \in \Gamma$。
:::

::: lean prop:psc-maximal-properties
:::

将第3至第6部分与真值表进行比较。将“$\varphi \in \Gamma$”读作“$\varphi$为真”。则第3部分是$\neg$的真值表，第4部分是$\wedge$的真值表，第5部分是$\vee$的真值表，第6部分是$\to$的真值表。第5部分一般情况下对一致集合不成立：$\{p \vee q\}$包含一个析取式，且其两个组成部分均不成立。

## 兰兰引理

我们现在将一个相容的集合扩展为一个极大相容的集合。想法是逐个遍历所有公式，当某个公式保持集合相容时，就将其加入集合中。为此我们需要将公式列成一个列表。

::: lemma lem:psc-formulas-countable (公式是可数的)
所有公式的集合是可数无穷的。因此存在一个列表$\varphi_0, \varphi_1, \varphi_2, \dots$，其中每个公式都出现一次。
:::

::: proof
给每个符号赋予一个自然数：$\bot$、$\neg$、$\wedge$、$\vee$、$\to$、$\leftrightarrow$、$($和$)$分别得到$0$到$7$，变量$p_i$得到$8 + i$。这个从符号到$\mathbb{N}$的映射是单射的。于是，每一个公式——即一组符号——变成一个有限的自然数列表，不同的公式对应不同的列表。由@prop:card-finite-sequences可知，这些列表的集合是可数的，因此公式的集合也是可数的。它无限，因为它包含每一个$p_i$。
:::

::: lean lem:psc-formulas-countable
:::

::: theorem thm:psc-lindenbaum (兰兰引理)
每一个一致的公式集合都包含在一个极大一致集合中。
:::

::: proof
设$\Gamma$一致，设$\varphi_0, \varphi_1, \dots$为@lem:psc-formulas-countable的列表。通过递归定义集合$\Gamma_n$：
$$ \Gamma_0 = \Gamma, \qquad \Gamma_{n + 1} = \begin{cases} \Gamma_n \cup \{\varphi_n\} & \text{if } \Gamma_n \cup \{\varphi_n\} \text{ is consistent}, \\ \Gamma_n & \text{otherwise}. \end{cases} $$
设$\Gamma^*$为所有$\Gamma_n$的并集。每个$\Gamma_n$由$n$上的归纳法可知是一致的：$\Gamma_0$是一致的，而$\Gamma_{n + 1}$是$\Gamma_n$或一个一致的集合，根据定义。

$\Gamma^*$是一致的。否则，由@prop:psc-consistent-iff的第 4 部分，有$\Gamma^*$的一个有限子集$\Delta$推出$\bot$。$\Delta$中的每个公式都属于某个$\Gamma_n$，并且集合$\Gamma_n$随$n$增大。所以对最大的这样的$n$，有$\Delta \subseteq \Gamma_N$，记它为$N$。于是，由弱化可得$\Gamma_N \vdash \bot$，这是假的。

$\Gamma^*$是极大的。设$\varphi \notin \Gamma^*$。则$\varphi = \varphi_n$对某个$n$成立，且$\varphi_n \notin \Gamma_{n + 1}$。因此$\Gamma_n \cup \{\varphi_n\}$不一致，而更大的集合$\Gamma^* \cup \{\varphi\}$也不一致，由弱化可得。
:::

::: lean thm:psc-lindenbaum
:::

**兰兰引理**是从小范围“一致”到“判定每个公式”的关键步骤。@fig:psc-lindenbaum以一个实例展示了其初步进展。

::: example ex:psc-lindenbaum-steps (第一步)
设$\Gamma = \{p \vee q, \neg p\}$，数列从$p$、$\neg p$、$q$、$\neg q$、$q \to p$、$r$开始。要判断$\Gamma_n \cup \{\varphi_n\}$是否一致，使用@cor:psc-satisfiable-consistent表示“一致”，使用$\bot$的推导表示“不一致”。

1. $\Gamma \cup \{p\}$包含$p$和$\neg p$，因此是不一致的；跳过了$p$。
2. $\neg p$已经存在于集合中，保持一致。
3. $\Gamma \cup \{q\}$式成立于$p = 0$、$q = 1$；加入$q$。
4. $\neg q$被跳过，因为该集合包含$q$。
5. $q \to p$被跳过：用$q$时得到$p$，用$\neg p$时得到$\bot$。
6. 加入$r$，因为$p = 0$、$q = 1$、$r = 1$满足该集合。

经过这些步骤，该集合包含$q$和$r$，并排除$p$。这三个变量的赋值@sec:psc-completeness已经确定：$v(p) = 0$、$v(q) = 1$、$v(r) = 1$。
:::

::: figure fig:psc-lindenbaum {fig=f2-psc-lindenbaum width=0.95}
Lindenbaum 引理证明的前六步（$\Gamma = \{p \vee q, \neg p\}$）。每列对应列表中的一个公式。新增的公式会被标记，并加入其下方正在增长的集合中。被跳过的公式会被划掉，并在下方注明原因。集合 $\Gamma_0 \subseteq \Gamma_1 \subseteq \dots$ 构成底部的条带。
:::

证明定义了$\Gamma^*$，但并未给出计算它的方法。要判断$\Gamma_n \cup \{\varphi_n\}$是否一致，我们需要知道是否存在$\bot$的一个推导。对于有限的$\Gamma$，下一节的@cor:psc-decidable表明，真值表可以决定这一点，然后每一步都可以被计算出来。对于无限的$\Gamma$，没有单一的计算过程能够考察全部的$\Gamma$。但这对完备性没有影响：证明只需要$\Gamma^*$的存在即可。

证明使用了所有公式的列表，因此它依赖于变量可数。@sec:psc-zorn用A2中的佐恩引理，证明了对任意变量集合的该引理。第二章以同样方式，用一个判定列表构造了可数布尔代数的超滤子（@lem:bool-ultrafilter-exists）。

::: check chk:psc-maximal
1. 设$\Gamma$与$p \in \Gamma$及$q \notin \Gamma$相容且最大。下列哪些项$p \to q$、$q \to p$、$\neg q$、$p \wedge \neg q$属于$\Gamma$？
2. 一个极大一致集可以是有限的吗？
3. 在@ex:psc-lindenbaum-steps中，第7步对公式$q \wedge r$做了什么？
:::
