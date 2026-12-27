---
title: 该陈述
---

本节以两种形式陈述定理，证明这两种形式等价，并给出证明思路。通过@sec:henk-completeness可知，语言$\mathcal{L}$是可数的：其常量、函数和关系符号的集合是可数的。@sec:henk-uncountable消除了这一条件。

## 定理的两种形式

设$T$为$\mathcal{L}$上的一个理论（@def:fnd-consistent-theory），$\sigma$是$\mathcal{L}$的一个句子。回顾：$T \models \sigma$表示$T$的每个模型都是$\sigma$的模型（@def:fol-consequence），而$T \vdash \sigma$表示$\sigma$有一个一阶推导，且其全部开放假设都在$T$中（@def:fnd-derivable）。可靠度（@thm:fnd-soundness）说明$T \vdash \sigma$蕴含$T \models \sigma$。本章的定理是其逆命题，有两种形式：

- （A）对每个理论 $T$ 和每个句子 $\sigma$：若 $T \models \sigma$，则 $T \vdash \sigma$；
- 每一个一致的理论都有一个模型。

两种形式说的是同一件事。假设（B）成立，并设$T \models \sigma$。若$T \nvdash \sigma$，则由@prop:psc-consistent-iff中关于@sec:fnd-theories所延续的理论的事实，$T \cup \{\neg \sigma\}$是一致的。由（B）它有模型$\mathfrak{A}$。于是$\mathfrak{A} \models T$且$\mathfrak{A} \models \neg \sigma$，与$T \models \sigma$矛盾。所以$T \vdash \sigma$。反之，假设（A）成立，并设$T$没有模型。那么$T$的每个模型都是$\bot$的模型，因为这样的模型不存在，所以$T \models \bot$。由（A）得$T \vdash \bot$，于是$T$不一致。这就是（B）的逆否形式。

形式（A）也涵盖带自由变量的公式。如果$\varphi$的自由变量是$x_1, \dots, x_n$，那么$T \models \varphi$当且仅当$T \models \forall x_1 \cdots \forall x_n \, \varphi$，因为公理都是句子，而$\forall$的子句要对所有取值成立。又$T \vdash \varphi$当且仅当$T \vdash \forall x_1 \cdots \forall x_n \, \varphi$，这由$n$次使用@prop:fnd-closure得到。所以（A）对句子成立就推出（A）对公式成立。

形式（A）是哥德尔1930年所陈述的完备性定理，适用于他那个时代的公理和规则系统［@godel1930］。形式（B）是模型存在定理，我们证明的是这种形式。结合可靠度，两个方向说明$\vdash$和$\models$是同一关系，如@fig:henk-two-directions所示。

::: figure fig:henk-two-directions {fig=f2-henk-two-directions width=0.85}
关系$T \vdash \sigma$（推导，有限树）和$T \models \sigma$（在所有模型中为真）。可靠度从左到右（第六章），完备性从右到左（本章）。下一行是形式（B）及其逆命题：理论一致当且仅当它有模型。在那里完备性从左到右，可靠度从右到左。
:::

## 证明的思路

第四章命题定理的证明有三步：把一致集扩展为极大一致集，从该集合中读出对变量的赋值，再用真值引理说明该赋值使整个集合为真。在一阶逻辑中，第三步有了新问题：结构必须为理论中每个$\exists$句子给出一个元素，使它为真。下面的证明有四步，如@fig:henk-plan所示。

::: figure fig:henk-plan {fig=f2-henk-plan width=0.95}
证明的四步。在$\mathcal{L}$上的一致理论$T$在更大的语言$\mathcal{L}^{+}$中加上见证公理$W$（@sec:henk-witnesses）。理论$T \cup W$被扩展为极大一致理论$T^{*}$（@sec:henk-maximal）。由$\mathcal{L}^{+}$的闭项构造$T^{*}$的项模型（@sec:henk-term-model）。真值引理说明这个结构是$T^{*}$的模型，从而是$T$的模型（@sec:henk-completeness）。
:::

1. 见证。对每个句子$\exists x \, \varphi$，添加新常量$c$和公理$\exists x \, \varphi \to \varphi[c/x]$。新理论仍然一致。
2. 极大理论。仿照林德鲍姆引理的证明，把理论扩展为一致理论，使它包含较大语言中每个句子$\sigma$的$\sigma$或$\neg \sigma$。
3. 项模型。论域取闭项集合，若理论包含两项相等的等式，就把两项等同。每个符号按理论来解释。
4. 真值引理。对句子归纳，证明项模型恰好满足极大理论中的句子。$\exists$的情形由见证给出。

第2步和第4步重复第四章。第1步和第3步是新的，第6章中关于$\exists$和$=$的规则正是在这里起作用。第1步用${\exists}\mathrm{E}$和特征变量条件，第3步用等式规则使商结构有良好定义。

这个证明并不告诉我们怎样为给定的推论找出推导。它表明：如果没有推导，就有反模型，正如第四章的证明那样。@sec:henk-consequences将回到这一点：该定理给出一种寻找推导的搜索方法，有推导时它就能成功；而没有一种搜索也能同时识别出不存在推导的情况。

::: check chk:henk-statement
1. 使用形式（B）证明理论$\{\forall x \, P(x), \exists x \, \neg P(x)\}$不一致，不需进行推导。
2. 理论$T$有一个两个元素的模型和一个三个元素的模型。$T$能推出$\forall x \, \forall y \, (x = y)$吗？$T$能推出它的否定吗？
3. 若跳过步骤1，该计划中的哪一步会因理论$\{\exists x \, P(x)\} \cup \{\neg P(t) : t \text{ a closed term}\}$在仅含一个常量$c$、一个一元函数符号$f$和一个一元关系符号$P$的语言中而失败？
:::
