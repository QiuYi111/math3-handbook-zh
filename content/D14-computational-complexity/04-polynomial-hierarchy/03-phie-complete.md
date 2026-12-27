---
title: 完全问题
---

层次的每一层都有一个完全问题：在公式前面加上该层的量词后的可满足性问题。带有变量*块*$X_1, \dots, X_k$的公式形如
$$ \exists X_1 \, \forall X_2 \, \exists X_3 \cdots \mathsf{Q} X_k \; \varphi , $$ {#eq:phie-blocks}
其中各块是互不相交的变量表，$\varphi$的每个变量都在某一块中，$\exists X_i$表示“对$X_i$的每个变量都存在一个值”。块可以为空。这样的公式是$\mathrm{TQBF}$（@sec:spcx-tqbf）中的公式，其中一个块里的量词写在一起。

::: definition def:phie-sigma-sat (k 个块的可满足性) {lean="none: Mathlib has no classes defined by time"}
设$k \geq 1$。集合$\Sigma_k\mathrm{SAT}$由有$k$个块的真公式@eq:phie-blocks的编码组成。这里，若最后一个量词$\mathsf{Q}$是$\exists$，则$\varphi$处于合取范式；若$\mathsf{Q}$是$\forall$，则处于析取范式。集合$\Pi_k\mathrm{SAT}$按同样方式定义，只是量词从$\forall$开始，最后一个量词的规则相同。
:::

这些是**带$k$个量词块的可满足性问题**。析取范式公式是若干个*项*的析取，项是若干个文字的合取。公式的编码先列出各块，再列出子句或项。不是编码的词不属于这两个集合。所以$\Sigma_1\mathrm{SAT}$是采用了不同编码的$\mathrm{SAT}$。

::: example ex:phie-exists-forall (带两个块公式的示例)
取$\exists x \, \forall y \, (x \vee y)$。最后一个量词是$\forall$，公式$x \vee y$处于析取范式，有两个项$x$和$y$。对$x = 1$，项$x$在$y$的两个取值下都成立。因此公式为真，其编码属于$\Sigma_2\mathrm{SAT}$。
:::

范式必须和最后一个量词相配。如果最后一个是$\exists$，且$\varphi$处于析取范式，机器可在多项式时间内逐项判定$\exists X_k \, \varphi$。这样问题就低一层。对$\forall$和合取范式也是如此。

::: theorem thm:phie-sigma-sat (k 个块的可满足性是完全的) {lean="none: Mathlib has no classes defined by time"}
设$k \geq 1$。在$\leq_p$下，集合$\Sigma_k\mathrm{SAT}$对$\Sigma_k^p$是完备的，$\Pi_k\mathrm{SAT}$对$\Pi_k^p$是完备的。
:::

思路：描述矩阵运行的变量进入最后一个块。

::: proof
*该集合属于这个类。*设$y_i$是$X_i$中变量的取值。于是，$\Sigma_k\mathrm{SAT}$中的码恰好当@eq:phie-sigma在矩阵“该词是码，且$\varphi$对这些取值成立”下成立。机器在多项式时间内计算一个公式，因此@prop:phie-rules的第1部分给出$\Sigma_k\mathrm{SAT} \in \Sigma_k^p$。

*奇数$k$的困难性。*设$A \in \Sigma_k^p$，其中多项式为$q$，矩阵为$D$。确定性机器在时间$c \, T$内判定$D$，且$T(m) = m^c + c$，其中$c$为常数。这个$T$是时间可构造的，如@prop:tihi-constructible的证明中所示；而确定性机器就是满足$\delta_0 = \delta_1$的非确定性机器。取@thm:npcr-short-cook-levin在长度$m = 2n + 2 + k \, q(n)$的$\langle x, y_1 \cdots y_k \rangle$下的$\Phi_m$，其中$n = |x|$。该词的前$2n + 2$个字母只依赖于$x$。令$\psi_x$为在$\Phi_m$上加入$2n + 2$个单文字子句所得的式子，这些子句将前$2n + 2$个变量$z$固定为这些字母。令$Y_i$为对应$y_i$各字母的$q(n)$个变量$z$的列表，并令$Z$为$\Phi_m$的所有其他变量的列表。由@thm:npcr-short-cook-levin的第1部分，对每个$Y_1, \dots, Y_k$的取值
$$ \langle x, y_1 \cdots y_k \rangle \in D \iff \exists Z \; \psi_x(Y_1, \dots, Y_k, Z) . $$
对于奇数$k$，@eq:phie-sigma的最后量词是$\exists$。因此，$x \in A$当且仅当$\exists Y_1 \, \forall Y_2 \cdots \exists (Y_k, Z) \; \psi_x$为真。该公式有$k$个分块，且$\psi_x$是合取范式。由@thm:npcr-short-cook-levin的第2部分，机器在关于$T(m)$的多项式时间内计算它，因而也在$n$时间内。

*偶数$k$的困难性。*现在最后一个量词是$\forall$。补集$\overline{D}$属于$\mathrm{P}$，而对$\overline{D}$的构造给出一个合取范式公式$\overline{\psi}_x$，其
$$ \langle x, y_1 \cdots y_k \rangle \in D \iff \neg \exists Z \; \overline{\psi}_x \iff \forall Z \; \neg \overline{\psi}_x . $$
根据德·摩根定律，$\neg \overline{\psi}_x$是析取范式：每个子句变成一个项。因此，$x \in A$当且仅当$\exists Y_1 \, \forall Y_2 \cdots \forall (Y_k, Z) \; \neg \overline{\psi}_x$为真，这是$\Sigma_k\mathrm{SAT}$形式的公式。

*$\Pi_k^p$类。*若$A \in \Pi_k^p$，则$\overline{A} \in \Sigma_k^p$可归约到$\Sigma_k\mathrm{SAT}$。否定每个公式：所有量词都改变，范式也按照最后一个量词的规则而改变。因此$A \leq_p \Pi_k\mathrm{SAT}$。同样地，$\Pi_k\mathrm{SAT} \in \Pi_k^p$。
:::

这个证明以这种形式不能相对化，因为该公式描述的是没有预言机的机器。

## 当层级有完全问题时

::: corollary cor:phie-complete-collapse (一个完全问题使层级不再增长) {lean="none: Mathlib has no classes defined by time"}
若某个集合在$\leq_p$下对$\mathrm{PH}$是完备的，则对某个$k$有$\mathrm{PH} = \Sigma_k^p$。
:::

::: proof
设$C$是完备的。由于$C \in \mathrm{PH}$，存在$k$满足$C \in \Sigma_k^p$。每个$\mathrm{PH}$中的集合都可归约到$C$，因此由@prop:phie-rules的第4部分，它属于$\Sigma_k^p$。所以$\mathrm{PH} = \Sigma_k^p$。
:::

集合$\mathrm{TQBF}$对$\mathrm{PSPACE}$是完备的（@thm:spcx-tqbf）。因此$\mathrm{PH} = \mathrm{PSPACE}$会使层级不再增长（@exr:phie-ph-pspace-collapse）。

## 第2层上的一个问题

::: theorem thm:phie-umans (乌曼斯) {lean="none: Mathlib has no classes defined by time"}
已知一个析取范式公式$\varphi$和一个数$k$。是否存在一个等价的析取范式公式，其中文字的出现次数不超过$k$次？该问题在$\leq_p$下对$\Sigma_2^p$是完备的。
:::

这里不加证明地给出（@umans2001）。该问题属于$\Sigma_2^p$：存在一个形式为$\psi$的公式，长度不超过$\varphi$，使得对所有赋值，$\psi$和$\varphi$的值相同。

::: check chk:phie-complete
1. 公式$\forall x \, \exists y \, \big( (x \vee y) \wedge (\neg x \vee \neg y) \big)$是否属于$\Pi_2\mathrm{SAT}$？检查范式，并求值。
2. 在$k = 3$的@thm:phie-sigma-sat证明中，哪个分块获得描述矩阵运行的变量？
3. 为什么推论需要完备集合位于某个$\Sigma_k^p$中？证明中在哪里使用了这一点？
:::
