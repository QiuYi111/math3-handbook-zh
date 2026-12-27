---
title: 把推导看作树
---

本节确定证明的形状。证明是一棵公式树。叶是假设，底部为根，根是结论；每个内部节点都由其正上方的节点按某条规则推出。有些规则会从证明所依赖的假设表中删去一个假设，标签记下每条这样的规则删去的是哪个假设。

## 规则

::: definition def:pnd-rule (推理规则)
**推理规则**是一种方案
$$ \dfrac{\varphi_1 \quad \dots \quad \varphi_k}{\varphi} $$
其中，公式$\varphi_1, \dots, \varphi_k$为前提，公式$\varphi$为结论。规则中的字母代表任意公式，对它们的每一种具体公式代入，都得到该规则的一个实例。规则可能消去前提中的假设：这时它为该前提指定一个公式$\psi$，写作$[\psi]$，放在该前提上方，并在二者之间用竖向省略号表示。
:::

本章的推理系统是**自然演绎**。它的规则是@fig:pnd-rule-chart的十条规则，@sec:pnd-and-implies、@sec:pnd-or-negation和@sec:pnd-classical逐节解释这些规则。对于每一个连接词，左列是引入它的规则，右列是使用它的规则。例如，规则${\to}\mathrm{I}$表述为：如果你从假设$\varphi$出发推出$\psi$，就可以得出$\varphi \to \psi$，并且不再需要假设$\varphi$。

::: figure fig:pnd-rule-chart {fig=f2-pnd-rule-chart width=0.95}
自然演绎的规则。规则${\to}\mathrm{I}$、${\vee}\mathrm{E}$和RAA会消去假设，这些假设用括号表示，并带标签。在每一个使前提都为真的赋值下，结论也为真，其中来自被消去假设$[\alpha]$的前提算作$\alpha \to$前提。图中的程序对$\varphi$、$\psi$和$\chi$的全部八种赋值检查了这一点。
:::

公式为@def:plf-formula，仅有一个约定。本章中$\neg \varphi$代表$\varphi \to \bot$，因此否定无需单独的规则（@sec:pnd-or-negation）。

## 推导

每个推导必须记录：对每个假设，它下方的规则是否已经消去它。我们在每个假设旁、每个消去假设的规则旁，都写一个标签，即一个自然数。带有标签$n$的规则，会消去它所指定的前提中、上方带有标签$n$的那些假设。标签$0$用于仍然开放的假设。

::: definition def:pnd-derivation (推导)
**自然演绎**的推导，及其结论与每一步开放假设的集合，通过归纳法定义。

1. 对于每个公式$\varphi$和每个自然数$n$，只有节点$\varphi$、标签为$n$的树是一个推导。它的结论是$\varphi$，它的开放假设集合是$\{(\varphi, n)\}$。
2. 设$\dfrac{\varphi_1 \ \dots \ \varphi_k}{\varphi}$是某条规则的一个实例，设$D_i$是一个推导，其结论是$\varphi_i$，开放假设是$A_i$，其中$i = 1, \dots, k$。如果该规则会消去假设，就为它选一个标签$n \geq 1$，并为${\vee}\mathrm{E}$选两个标签。假定对每个前提$i$，凡该规则在其中以标签$n$消去$\psi$时，$A_i$中的每一对$(\chi, n)$都满足$\chi = \psi$。那么，以$\varphi$为根、横杠下写该规则及其标签、横杠上是子树$D_1, \dots, D_k$的树，就是一个推导。它的结论是$\varphi$。它的开放假设是$A_1 \cup \dots \cup A_k$中的各对，但要除去每个前提$i$中以标签$n$消去$\psi$的那些对$(\psi, n)$。
:::

::: definition def:pnd-open-assumption (开放假设和已消去的假设)
推导的叶子就是它的假设。若假设下方某条规则在@def:pnd-derivation的第2步去掉了它对应的那一对，就称该假设是**已解除的**，否则称为开放的。我们把带标号$n$的已解除假设$\varphi$写作$[\varphi]^n$，把开放的假设写作$\varphi$。
:::

第2步的条件排除了一种错误：带有标签$n$的规则，不能遇到一个带标签$n$但公式不同的开放假设。这个条件允许两种看似奇怪的情况。一个规则可以一次消去多个假设，只要它们带有相同的公式和标签。一个规则也可以不消去任何假设：前提中没有带它标签的开放假设时就会如此。这两种情况都出现在@fig:pnd-discharge中。

::: figure fig:pnd-discharge {fig=f2-pnd-discharge width=0.95}
左：假设$p$带标签1，规则${\to}\mathrm{I}^1$消去它。假设$q$下方没有带相同标签的规则，所以它保持开放，这棵树从$q$推出$p \to (p \wedge q)$。右：规则${\to}\mathrm{I}^2$不消去任何假设，因为没有假设带标签2；规则${\to}\mathrm{I}^1$消去$p$。这棵树没有开放假设。
:::

## 可推导性

::: definition def:pnd-derivable (可推导的)
设$\Gamma$是公式集合，$\varphi$是公式。若存在结论为$\varphi$的推导，且其所有开放假设中的公式都属于$\Gamma$，则称$\varphi$可由$\Gamma$**推出**，记作$\Gamma \vdash \varphi$。当$\Gamma$为空时，记作$\vdash \varphi$；并把$\varphi_1, \dots, \varphi_m \vdash \varphi$用作$\{\varphi_1, \dots, \varphi_m\} \vdash \varphi$的记号。
:::

::: lean def:pnd-derivable
:::

集合$\Gamma$可以是无限的，推导不必用到它的全部元素。符号$\vdash$读作“推出”或“证明”。它对应于@def:plf-consequence中的$\models$：$\Gamma \models \varphi$是关于真值赋值的，$\Gamma \vdash \varphi$是关于树的。第四章证明了这两种关系是相同的。

::: example ex:pnd-discharge (解读两棵树)
在@fig:pnd-discharge的左树中，开放假设是$\{(q, 0)\}$，所以$q \vdash p \to (p \wedge q)$。第2步中为${\wedge}\mathrm{I}$给出的推导，其开放假设是$\{(p, 1), (q, 0)\}$，带标签1的规则${\to}\mathrm{I}$在它的前提中消去$p$。对$(p, 1)$的公式是$p$，正符合条件的要求。在右树中，$\vdash p \to (q \to p)$。规则${\to}\mathrm{I}^2$不消去任何假设，对$(p, 1)$一路上传到最下面的规则${\to}\mathrm{I}^1$，由它消去$p$。如果这个叶子带标签2，那么消去$q$的规则${\to}\mathrm{I}^2$就会遇到$(p, 2)$，而$p \ne q$，这棵树就不再是一个推导。
:::

@fig:pnd-opening中的树开放假设是$\emptyset$，所以$\vdash (p \to q) \to (\neg q \to \neg p)$。如果去掉最后一步，剩下的树以$(p \to q, 3)$为开放假设，所以$p \to q \vdash \neg q \to \neg p$。同一棵树还说明了一个关于任意公式的结论：可以把$p$和$q$换成任意公式$\varphi$和$\psi$，因为每一步仍然是对应规则的实例。所以，对任意公式$\varphi$和$\psi$，都有$\vdash (\varphi \to \psi) \to (\neg \psi \to \neg \varphi)$。

::: check chk:pnd-trees
1. 只有一个节点$p$、带标签0的树是推导吗？它表示什么？
2. 树$\dfrac{p \quad q}{p \wedge q}\ {\wedge}\mathrm{I}$的两个叶子都带标签0。它表示哪些陈述$\Gamma \vdash p \wedge q$？
3. 在@fig:pnd-discharge的左树中，给叶子$q$加上标签1。结果还是推导吗？
:::
