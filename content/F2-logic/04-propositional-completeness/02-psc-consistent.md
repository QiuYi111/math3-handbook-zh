---
title: 一致集合
---

完备性说的是：若$\Gamma \models \varphi$，则$\Gamma \vdash \varphi$。我们证明它的逆否命题。若$\Gamma \nvdash \varphi$，则必须找到一个满足$\Gamma$但不满足$\varphi$的赋值，也就是满足$\Gamma \cup \{\neg \varphi\}$的赋值。本节把假设$\Gamma \nvdash \varphi$转化为关于集合$\Gamma \cup \{\neg \varphi\}$的一条性质，即一致性。

## 一致性

::: definition def:psc-consistent (一致集合)
**一致集合**是满足$\Gamma$的集合$\Gamma \nvdash \bot$。若集合$\Gamma$满足$\Gamma \vdash \bot$，则它是不一致的。
:::

::: lean def:psc-consistent
:::

一致性是推导的性质，而可满足性（@def:plf-satisfiable）是赋值的性质。集合$\{p, p \to q, \neg q\}$是不一致的：${\to}\mathrm{E}$由前两个公式得出$q$，${\to}\mathrm{E}$结合$\neg q = q \to \bot$得出$\bot$。空集是一致的，因为$\bot$在每个赋值下都取值为$0$，由可靠性可得$\nvdash \bot$。下面的命题汇集了联系一致性与可推导性的事实。

::: proposition prop:psc-consistent-iff (一致性与可推导性)
对于每组公式$\Gamma$及每个公式$\varphi$：

1. $\Gamma$不一致当且仅当$\Gamma \vdash \psi$对每个公式$\psi$；
2. $\Gamma \nvdash \varphi$当且仅当$\Gamma \cup \{\neg \varphi\}$一致；
3. $\Gamma \cup \{\varphi\}$不一致当且仅当$\Gamma \vdash \neg \varphi$；
4. $\Gamma$一致，当且仅当$\Gamma$的每个有限子集都一致。
:::

::: proof
1. 若$\Gamma \vdash \bot$，则${\bot}\mathrm{E}$对每个$\psi$都给出$\Gamma \vdash \psi$。逆命题是$\psi = \bot$这一情形。
2. 假设 $\Gamma \cup \{\neg \varphi\} \vdash \bot$。给开放分支 $\neg \varphi$ 一个新的标签 $n$，如同证明 @prop:pnd-move-assumption 中所示，并应用 $\mathrm{RAA}^n$：这得到 $\Gamma \vdash \varphi$。反过来，设 $\Gamma \vdash \varphi$。从 $\varphi$ 的一个推导和分支 $\neg \varphi$，其为 $\varphi \to \bot$，应用规则 ${\to}\mathrm{E}$ 得到 $\bot$。因此 $\Gamma \cup \{\neg \varphi\} \vdash \bot$。
3. 由@prop:pnd-move-assumption可知，$\Gamma \cup \{\varphi\} \vdash \bot$当且仅当$\Gamma \vdash \varphi \to \bot$，而$\varphi \to \bot$是$\neg \varphi$。
4. 若$\Gamma \vdash \bot$，则对有限$\Gamma_0 \subseteq \Gamma$有$\Gamma_0 \vdash \bot$，由@prop:pnd-finite-assumptions得之。反之，若有限子集导出$\bot$，则$\Gamma$也由弱化（@prop:pnd-weakening）得出。
:::

::: lean prop:psc-consistent-iff
:::

第二部分是完备性证明中唯一使用RAA规则的地方。它是归谬法的形式化表达：为了推出$\varphi$，需证明$\neg \varphi$会导致$\bot$。没有RAA，第二部分将失效，因此对值$0$和$1$的完备性也将失效。由@prop:psc-peirce-not-intuitionistic可知，永真式$p \vee \neg p$在直觉主义推理中无推导。

## 可满足且一致

::: corollary cor:psc-satisfiable-consistent (可满足的集合是一致的)
每一个可满足的公式集合都是相容的。
:::

::: proof
设$v$满足$\Gamma$。若$\Gamma \vdash \bot$，则$\Gamma \models \bot$由@thm:psc-soundness得，故$\overline{v}(\bot) = 1$。但$\overline{v}(\bot) = 0$。
:::

::: lean cor:psc-satisfiable-consistent
:::

所以集合$\{p_n \to p_{n + 1} : n \in \mathbb{N}\}$是一致的：在每个变量上取值为$1$的赋值满足它。无限集合不会造成麻烦，因为一个赋值可以同时满足其所有公式。@cor:psc-satisfiable-consistent的逆命题是困难的方向，也是完备性的核心。

::: proposition prop:psc-completeness-form (完备性的两种形式)
假设每个一致的公式集合都是可满足的。那么$\Gamma \models \varphi$蕴含$\Gamma \vdash \varphi$，对每个集合$\Gamma$和每个公式$\varphi$成立。
:::

::: proof
假设 $\Gamma \nvdash \varphi$。由 @prop:psc-consistent-iff的第2部分可知，$\Gamma \cup \{\neg \varphi\}$是一致的，因此根据假设，存在某个 $v$ 满足它。这个 $v$ 满足 $\Gamma$，并使 $\varphi$ 取值为 $0$，所以 $\Gamma \not\models \varphi$。
:::

::: lean prop:psc-completeness-form
:::

其余部分的完备性证明是为一致集合构造一个满足赋值$\Gamma$。一个赋值决定每个变量，因此也决定每个公式：对于每个$\varphi$，它使$\varphi$或$\neg \varphi$为真。一致集合不必决定任何内容。集合$\{p \vee q\}$是一致的，但它既不包含$p$也不包含$\neg p$，且无法推出其中任何一个。下一节将扩大一个一致集合，直到它决定每个公式，然后就可以读出该赋值。

::: check chk:psc-consistent
1. $\{p \to q, q \to r, p, \neg r\}$是否一致？给出一个导出或赋值。
2. 证明当$\Gamma$一致时，$\Gamma \cup \{\varphi\}$和$\Gamma \cup \{\neg \varphi\}$不能同时不一致。
3. 设 $\Gamma = \{p_0\} \cup \{p_n \to p_{n + 1} : n \in \mathbb{N}\}$。哪个有限子集 of $\Gamma$导出 $p_3$？
:::
