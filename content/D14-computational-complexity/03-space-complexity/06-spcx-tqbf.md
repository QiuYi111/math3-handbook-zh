---
title: 量化公式
---

SAT 问的是：公式是否存在*某个*好的赋值。本节中量词可以变化：对$x$的每个取值，都存在$y$的一个取值，依此类推。新问题至少和$\mathrm{PSPACE}$中的每个问题一样难。

::: definition def:spcx-tqbf (谓词布尔公式) {lean="none: Mathlib has no such formulas"}
一个**量化布尔公式**是表达式 $Q_1 x_1 \, Q_2 x_2 \dots Q_n x_n \; \varphi$。这里 $\varphi$是一个命题公式，其变量来自 $x_1, \dots, x_n$，每个 $Q_i$是 $\forall$或 $\exists$。变量取值为 $0$（假）和 $1$（真）。所以 $\forall x \, \psi$在 $\psi$对 $x = 0$和 $x = 1$都为真时为真，而 $\exists x \, \psi$在 $\psi$对其中至少一个为真时为真。集合 $\mathrm{TQBF}$包含所有真量化布尔公式，以单词形式表示。
:::

量词的顺序很重要。公式$\forall x \, \exists y \, (x \neq y)$为真：取$y = \neg x$。公式$\exists y \, \forall x \, (x \neq y)$为假，因为$y$的一个值无法同时与$x$的两个值不同。这里$x \neq y$表示$(x \vee y) \wedge (\neg x \vee \neg y)$。

SAT 是所有量词均为$\exists$的情况。

集合$B$是*PSPACE-难*的，如果对每个$A \in \mathrm{PSPACE}$都有$A \le_p B$。若此外还满足$B \in \mathrm{PSPACE}$，则它是*PSPACE-完全*的。如果一个PSPACE-完全集合属于$\mathrm{P}$，则$\mathrm{P} = \mathrm{PSPACE}$，因为两个多项式时间函数的复合仍是多项式时间的。

::: theorem thm:spcx-tqbf (TQBF 是 PSPACE-完全的) {lean="none: Mathlib has no space classes"}
集合$\mathrm{TQBF}$是PSPACE-完全的。
:::

## TQBF 需要很少的空间

::: proof (的 $\mathrm{TQBF} \in \mathrm{PSPACE}$)
输入是$Q_1 x_1 \dots Q_n x_n \, \varphi$。机器用递归从左到右计算。对$Q_1 x_1$，先试$x_1 = 0$并算完剩余部分，再试$x_1 = 1$并重算剩余部分。对$\forall$，把两个结果用“与”连接；对$\exists$，把两个结果用“或”连接。当所有$n$个变量都有值后，机器计算$\varphi$。

*磁带。* 一条磁带保存$x_1, \dots, x_n$的当前值，每个变量占一位。第二条磁带保存每个变量在$x_i = 0$时的答案，一旦求出就记下。第三条磁带为计算$\varphi$留出空间：放一份$\varphi$，其中变量已换成具体的值；机器在这份副本中把子公式换成它们的值。

*计数。* $x_i = 0$和$x_i = 1$的两次求值依次进行，使用同一批单元格。因此，当输入长度为$N$时，所需空间为$O(N)$。机器共经历$2^n$种赋值，因此会停机。
:::

## 长计算的短公式

为了证明另一半，我们需要一个公式，表达“机器$M$接受$x$”。在Cook-Levin定理的证明中，公式为机器的每一步都设一个变量。但多项式空间的机器可能运行指数多步。我们利用本章讲过的“中途留下的存储空间”这一技巧。如果公式中每一半都各有一份副本，每升一层，长度就翻倍。因此，两半共用一份副本（@fig:spcx-tqbf）。

::: figure fig:spcx-tqbf {fig=d14-spcx-tqbf width=0.95}
表示“$D$可由$C$在至多$2^i$步内推出”的两种方式。左图中，公式为每一半各放一份$2^{i-1}$的公式，所以三层之后有八份副本。右图中，$(U, W)$这一对可分别充当两半，一份副本就同时描述$(U, W)$。
:::

::: proof ($\mathrm{TQBF}$是PSPACE-难的)
设$M$是判定$A$的确定性图灵机，空间为$p(n)$，其中$p$是多项式，且$p(n) \geq n + 2$。可以假设$M$在接受前擦除工作带，并把所有带头移回起点。这样它只有一个接受格局。设$x$是长度为$n$的输入。我们构造一个长度多项式的公式，它为真当且仅当$M$接受$x$。

*配置作为比特。* $M$ 的头始终位于每条工作带的 $O(p(n))$ 单元上。我们通过以下比特来描述一个配置。对于每个状态，有一个比特表示“$M$ 处于该状态”。对于每个 $i = 0, \dots, n + 1$，有一个比特表示“输入头位于 $i$”。对于每个单元格和每个符号，有一个比特表示“该单元格包含该符号”，对于每个单元格，还有一个比特表示“头位于此处”。这些是 $m = O(p(n))$ 比特。我们用 $C$、$D$、$E, \dots$ 表示 $m$ 变量的块，用 $C = D$ 表示包含 $O(m)$ 个符号的公式 $\bigwedge_{l} (C_l \leftrightarrow D_l)$。

*一步。* 我们需要一个公式$\operatorname{step}(C, D)$，满足：若$C$是$M$在$x$上运行中的一个格局，则$\operatorname{step}(C, D)$为真当且仅当$D = C$或$D$是下一个格局。取一个非终止状态$q$、一个字母$a_0$，以及每条工作带$j$上的一个符号$a_j$。这样的选择只有常数多个。第一个含$O(m)$个符号的公式表示：$C$的状态为$q$，输入头位于$i$这些位置之一，且该处为$x_i = a_0$；对每个$j$，带$j$上有一个格既放着头又放着符号$a_j$。$M$的转移表给出这一选择下的下一状态、新符号和移动方向。于是第二个含$O(m)$个符号的公式表示$D$是结果。它对每个单元格有常数个条件：头的位置至多移动一格；有头的格换成新符号；其余格保持原符号。最后，$\operatorname{step}(C, D)$是对所有选择，把$C = D$与这两个公式的合取作析取。它共含$O(m)$个符号。

*多步。* 设$\operatorname{reach}_0 = \operatorname{step}$，并递归定义：对$i \geq 1$，
$$ \operatorname{reach}_i(C, D) = \exists E \; \forall U \; \forall W \; \Bigl( \bigl( (U = C \wedge W = E) \vee (U = E \wedge W = D) \bigr) \to \operatorname{reach}_{i-1}(U, W) \Bigr) . $$ {#eq:spcx-reach}
针对一个块的量词相当于$m$个量词。括号内的公式须对$(C, E)$和$(E, D)$这一对成立，而对其他任意一对$(U, W)$不作要求。因此，这个公式表示：某个$E$可由$C$在至多$2^{i-1}$步内得到，并且$D$可由$E$在至多$2^{i-1}$步内得到。对$i$作归纳：若$C$是$M$在$x$上运行中的一个格局，则$\operatorname{reach}_i(C, D)$为真当且仅当$D$是该运行中至多$2^i$步之后的格局。

*用于$x$的公式。* 设$C_0$为$x$的起始格局的诸比特，$C_{\mathrm{acc}}$为接受格局的诸比特。它们是常数，把它们代入公式$\operatorname{reach}_m(C_0, C_{\mathrm{acc}})$，再用$(1 \leftrightarrow y) \equiv y$这类规则消去。由于$M$的运行从不重复格局，而不同的格局对应不同的$m$比特串，所以运行步数少于$2^m$。于是该公式为真当且仅当$M$接受$x$。

*规模。* 由@eq:spcx-reach，公式$\operatorname{reach}_i$比$\operatorname{reach}_{i-1}$多$O(m)$个符号。因此$\operatorname{reach}_m$有$O(m) + m \cdot O(m) = O(m^2)$个符号。每一层都需要为$E$、$U$和$W$中的变量取各自的名字。这样共得$3m^2$个名字，每个名字有$O(\log m)$个字母，构成一个长度为$O(m^2 \log m)$的串。机器可逐层在多项式时间内写出它。

*所有量词移到最前。* 在量化布尔公式中，所有量词都写在最前面。在$\operatorname{reach}_i$中，$\operatorname{reach}_{i-1}$的量词写在蕴含式的右边。如果变量$y$不在$\alpha$中出现，那么$\alpha \to \exists y \, \beta$等价于$\exists y \, (\alpha \to \beta)$，对$\forall$也有同样的结论。所有名字互不相同，因此可以按原来的顺序把所有量词移到最前面。长度不变。
:::

## 标准形

在归约中，最好使用形式简单的公式。

::: corollary cor:spcx-tqbf-cnf (含三个文字的子句) {lean="none: Mathlib has no space classes"}
满足公式的集合
$$ \exists x_1 \, \forall x_2 \, \exists x_3 \dots \forall x_{n-1} \, \exists x_n \; \varphi , \qquad n \text{ odd} , $$
其中$\varphi$是一个由含一、二、或三个文字的子句组成的合取式。该集合是PSPACE-完全的。
:::

::: proof
该集合属于$\mathrm{PSPACE}$可由@thm:spcx-tqbf得到。关于难性，设$Q_1 x_1 \dots Q_k x_k \, \varphi$是任意量化布尔公式。Tseitin变换（@prop:bool-tseitin）给出一个由至多含三个文字的子句组成的合取式$T(\varphi)$，并引入新变量$y_1, \dots, y_r$。每个满足$\varphi$的赋值都可扩展为满足$T(\varphi)$的赋值，而每个满足$T(\varphi)$的赋值都满足$\varphi$。因此$\varphi$等价于$\exists y_1 \dots \exists y_r \, T(\varphi)$，再把这些量词放在$Q_k x_k$之后。

如果量词行中相邻两个量词相同，就在它们之间插入一个另一类量词，并引入一个不在任何子句中出现的新变量。用同样的方法，可确保第一个和最后一个量词都是$\exists$。这不改变公式的真值，公式只增加一个常数倍的规模以及变量名的长度。
:::

::: check chk:spcx-tqbf
1. 求$\forall x \, \exists y \, \forall z \, \bigl( (x \vee y) \wedge (\neg y \vee z) \bigr)$和$\forall x \, \exists y \, \forall z \, \bigl( (x \vee y \vee z) \wedge (\neg x \vee \neg y \vee z) \bigr)$的值。
2. 在@eq:spcx-reach中，把$\forall U \, \forall W$换成$\exists U \, \exists W$。现在这个公式表示什么？
3. 机器表示一个格局要用$m = 100$个比特。证明中的公式$\operatorname{reach}_m$有多少个量词？
:::
