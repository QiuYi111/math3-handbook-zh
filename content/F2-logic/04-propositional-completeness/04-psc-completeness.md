---
title: 完备性定理
---

现在，我们从一个极大一致集读出一个赋值，并证明它恰好使该集合中的公式为真。结合林德鲍姆引理，这就证明每个一致集都是可满足的；再由@prop:psc-completeness-form即得完备性。

## 真值引理

设$\Gamma^*$为一个极大一致集。定义在所有变量上的赋值$v$为
$$ v(p) = \begin{cases} 1 & \text{if } p \in \Gamma^*, \\ 0 & \text{if } p \notin \Gamma^*. \end{cases} $$
这个定义仅考察变量。下一个引理说明公式成立。

::: lemma lem:psc-truth-lemma (真理引理)
设$\Gamma^*$为一个极大一致集，$v$是上述赋值。对每个公式$\varphi$：$\overline{v}(\varphi) = 1$当且仅当$\varphi \in \Gamma^*$。
:::

::: proof
对公式作归纳（@thm:plf-induction-formulas）。与@sec:psc-soundness中一样，$\neg \psi$表示$\psi \to \bot$，$\psi \leftrightarrow \chi$表示两个蕴涵式的合取，因此我们处理变量、$\bot$、$\wedge$、$\vee$和$\to$。我们使用@prop:psc-maximal-properties中的各部分。

1. 对于一个变量$p$，该命题是$v$的定义。
2. $\overline{v}(\bot) = 0$，以及$\bot \notin \Gamma^*$由第二部分得出。
3. $\overline{v}(\psi \wedge \chi) = 1$当且仅当$\overline{v}(\psi) = 1$且$\overline{v}(\chi) = 1$。由归纳假设，这当且仅当$\psi \in \Gamma^*$且$\chi \in \Gamma^*$；再由第4部分，这当且仅当$\psi \wedge \chi \in \Gamma^*$。
4. $\overline{v}(\psi \vee \chi) = 1$当且仅当$\overline{v}(\psi) = 1$或$\overline{v}(\chi) = 1$，又当且仅当$\psi \in \Gamma^*$或$\chi \in \Gamma^*$，再由第5部分，当且仅当$\psi \vee \chi \in \Gamma^*$。
5. $\overline{v}(\psi \to \chi) = 1$当且仅当$\overline{v}(\psi) = 0$或$\overline{v}(\chi) = 1$，又当且仅当$\psi \notin \Gamma^*$或$\chi \in \Gamma^*$，再由第6部分，当且仅当$\psi \to \chi \in \Gamma^*$。
:::

::: lean lem:psc-truth-lemma
:::

真值引理是推导与真值相遇之处。@prop:psc-maximal-properties中的每一部分都用一个联结词的规则来证明，而归纳的每种情形都使用同一联结词的真值表。@fig:psc-truth-lemma沿对一个公式的归纳展开。

::: figure fig:psc-truth-lemma {fig=f2-psc-truth-lemma width=0.8}
对极大一致集$\Gamma^*$（满足$p \in \Gamma^*$、$q \notin \Gamma^*$和$r \notin \Gamma^*$）在$(p \wedge \neg q) \to (q \vee r)$的形成树上应用真值引理。叶节点的值来自$v$。每个上层节点属于$\Gamma^*$（已标记），当且仅当它的值为$1$；这由@prop:psc-maximal-properties中其联结词对应的部分得出。根节点不在$\Gamma^*$中，其值为$0$。
:::

## 完备性

::: theorem thm:psc-completeness (完备性)
1. 每一个公式的相容集合都是可满足的。
2. 对于每组公式$\Gamma$及每个公式$\varphi$：若$\Gamma \models \varphi$，则$\Gamma \vdash \varphi$。
:::

::: proof
1. 设$\Gamma$一致。由林德鲍姆引理（@thm:psc-lindenbaum），存在一个极大一致集$\Gamma^*$，使得$\Gamma \subseteq \Gamma^*$成立。设$v$是从$\Gamma^*$定义的赋值。由@lem:psc-truth-lemma知，对每个$\varphi \in \Gamma^*$，有$\overline{v}(\varphi) = 1$，特别地，对每个$\varphi \in \Gamma$也成立。因此$v$满足$\Gamma$。
2. 这由第1部分结合@prop:psc-consistent-iff和@prop:psc-completeness-form得出。
:::

::: lean thm:psc-completeness
:::

**完备性定理**和可靠性定理合起来，就得到本章要证明的结论。

::: corollary cor:psc-strong-completeness (正确性与完备性)
对于每组公式$\Gamma$和每个公式$\varphi$，$\Gamma \vdash \varphi$当且仅当$\Gamma \models \varphi$。一组公式相容，当且仅当它是可满足的。特别地，$\vdash \varphi$当且仅当$\varphi$是重言式。
:::

::: proof
第一个结论是@thm:psc-soundness与@thm:psc-completeness的第2部分。第二个结论是@cor:psc-satisfiable-consistent与@thm:psc-completeness的第1部分。最后一个结论是$\Gamma = \varnothing$的情形，因为$\models \varphi$表示$\varphi$是重言式。
:::

::: lean cor:psc-strong-completeness
:::

情形$\Gamma = \varnothing$称为「弱完备性」。对每个集合$\Gamma$都成立的形式，即使是无限集合，称为「强完备性」；它给出@sec:psc-compactness中的紧致性。E. Post 在1921年证明，命题逻辑的一个公理系统的可证公式恰好是重言式 [@post1921]。

完备性的证明不给出推导。它表明：如果从$\Gamma$到$\varphi$没有推导，那么存在反模型；因此它只说明推导存在，却不找出推导。对于含$n$个变量的重言式$\varphi$，可依据真值表的$2^n$行直接构造出一个推导（@exr:psc-rows）。还有一种简单方法，对有限$\Gamma$总是有效：按长度列出所有推导，逐一用@alg:pnd-check检验，直到某个推导从$\Gamma$推出$\varphi$。由完备性，当$\Gamma \models \varphi$时，搜索必定停止。

## 判定可导性

::: corollary cor:psc-decidable (可导性是可判定的)
存在一个算法，对有限公式集$\Gamma$和公式$\varphi$，判定是否有$\Gamma \vdash \varphi$。
:::

::: proof
由@cor:psc-strong-completeness，$\Gamma \vdash \varphi$成立当且仅当$\Gamma \models \varphi$成立。由$\Gamma$和$\varphi$中公式的真值表可判定$\Gamma \models \varphi$（@alg:plf-truth-table）：只需检查$\Gamma$和$\varphi$中变量的有限多行。
:::

::: lean cor:psc-decidable
:::

这回答了第三章仅凭规则无法回答的问题。当不存在推导时，搜索推导可能永远不停。搜索反模型则在$2^n$行后停止。两种搜索合起来可判定问题，仅用真值表也可以。程序`Countermodel`（`Countermodel`）在@sec:psc-soundness中，在许多输入上更快地给出相同答案。同样，有限集的相容性是可判定的：$\Gamma$相容当且仅当其公式的合取可满足。

表的复杂度与变量个数呈指数关系。目前尚无已知算法能在多项式时间内判断可导性。问题$\vdash \varphi$询问$\varphi$是否为重言式，即$\neg \varphi$是否不可满足。这正是第二章的SAT问题，只是答案方向相反。

::: check chk:psc-completeness
1. 设$\Gamma^*$包含$p$、$\neg q$和$r$。它是否包含$(p \to q) \vee r$？请用真值引理回答，不做推导。
2. 真值引理中$\to$的情形使用@prop:psc-maximal-properties的哪一部分？该部分用了自然演绎的哪些规则？
3. 由@cor:psc-strong-completeness，能否推出$p \to (q \to p)$？能否推出$(p \to q) \to p$？
:::
