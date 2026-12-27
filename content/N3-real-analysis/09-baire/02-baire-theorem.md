---
title: 贝尔纲定理
---

@sec:cmpl-nested中的证明在完备空间中用嵌套闭球构造了一个点，使其避开序列的每一项。同样的构造可在可数多个稠密开集中的每一个中找到一个点。这就是贝尔定理。

::: theorem thm:baire-category (贝尔纲定理)
设$X$为完备度量空间，$U_1, U_2, U_3, \dots$是$X$中的稠密开集。则交集$\bigcap_{n \ge 1} U_n$在$X$中稠密。
:::

::: proof
设$W$是$X$中的非空开集。我们将在$W$中找到$\bigcap_n U_n$中的一个点。记$\overline{B}(c, r) = \{ x : d(x, c) \le r \}$为闭球。它是闭集，直径至多为$2r$。若开球$B(c, 2r)$包含于开集$V$中，则$\overline{B}(c, r) \subseteq V$。

由于$U_1$稠密，它与非空开集$W$相交，且$W \cap U_1$是开集且非空。因此它包含一个开球$B(c_1, 2r_1)$，满足$0 < r_1 \le 1$。令$B_1 = \overline{B}(c_1, r_1)$，于是$B_1 \subseteq W \cap U_1$。

设$n \ge 2$，并设$B_{n-1} = \overline{B}(c_{n-1}, r_{n-1})$已经选定。开球$B(c_{n-1}, r_{n-1})$非空且为开集，并且与稠密集$U_n$相交。因此非空开集$B(c_{n-1}, r_{n-1}) \cap U_n$包含一个开球$B(c_n, 2r_n)$，满足$0 < r_n \le r_{n-1}/2$。令$B_n = \overline{B}(c_n, r_n)$。则
$$ B_n \subseteq B_{n-1} \cap U_n , \qquad r_n \le 2^{1-n} . $$ {#eq:baire-nested}

集合$B_n$非空、闭且嵌套，它们的直径至多为$2r_n \to 0$。由于$X$完备，由康托尔交定理（@thm:cmpl-cantor-intersection）可知，它们有公共点$x$。对每个$n$，由@eq:baire-nested得$x \in B_n \subseteq U_n$，且$x \in B_1 \subseteq W$。因此$W$与$\bigcap_n U_n$相交。由于$W$是任意非空开集，故$\bigcap_n U_n$稠密。
:::

::: lean thm:baire-category
:::

@fig:baire-nested-balls展示了平面上的构造，其中每个$U_n$是一条曲线的补集。这些曲线是闭集且不含圆盘，因此它们的补集是稠密开集。

::: figure fig:baire-nested-balls {fig=n3-baire-nested-balls width=0.8}
@thm:baire-category在平面上的证明，其中$U_n$是曲线$C_n$的补集。（a）球$B_1$不含曲线$C_1$，其内的球$B_2$不含$C_2$。（b）（a）中虚线方框的放大图：$B_3$包含于$B_2$且不含$C_3$，$B_4$包含于$B_3$且不含$C_4$。后一半径均小于前一半径，因此这些球逼近一个点，而该点不在任何曲线上。
:::

证明需要两个条件。在空间$\mathbb{Q}$中，该空间不完备，集合$U_q = \mathbb{Q} \setminus \{q\}$是开集且稠密，因为$\mathbb{Q}$中没有孤立的有理数。这样的集合有可数多个，它们的交为空。证明还需要可数个集合：在$\mathbb{R}$中，与每个实数$x$对应的稠密开集$\mathbb{R} \setminus \{x\}$的交为空。

## 等价形式

该定理有几种形式，它们由@thm:baire-category和@prop:baire-residual-dense-open推出。

::: corollary cor:baire-category (贝尔纲定理的各种形式)
设$X$为一个非空完备度量空间。

1. $X$的每个余集在$X$中稠密。特别地，它非空。
2. $X$中任何非空开集在$X$中都不是稀疏的。特别地，$X$在自身中不是稀疏的。
3. 若$X = \bigcup_{n \ge 1} F_n$，其中每个$F_n$都是闭集，则开集$\bigcup_n \operatorname{int} F_n$在$X$中稠密。特别地，某个$F_n$具有非空内部。
:::

::: proof
1. 由@prop:baire-residual-dense-open可知，余集包含稠密开集的交$\bigcap_n U_n$。由@thm:baire-category可知，这个交是稠密的，因此任何包含它的集合也稠密。非空空间的稠密子集非空。
2. 设$U$是开集、非空且第一纲的。则$X \setminus U$是余集，因此按第1部分，它是稠密的。但它不包含非空开集$U$，与稠密性矛盾。
3. 集合$A_n = F_n \setminus \operatorname{int} F_n$是闭集，因为它是$F_n$与闭集$X \setminus \operatorname{int} F_n$的交。它的内部为空：位于$A_n$内的开集都包含于$F_n$，因而也包含于$\operatorname{int} F_n$，并且与$\operatorname{int} F_n$不相交。所以每个$A_n$都是无处稠密的。设$V$为开集$X \setminus \overline{\bigcup_n \operatorname{int} F_n}$。$V$中的每个点都属于某个$F_n$，而且不属于任何$\operatorname{int} F_n$，所以它属于某个$A_n$。因此$V \subseteq \bigcup_n A_n$是第一纲的，并由第2部分可知$V = \varnothing$。这说明$\bigcup_n \operatorname{int} F_n$是稠密的。
:::

::: lean cor:baire-category
:::

第3部分是大多数应用所采用的形式。后面几节的应用借助含数字$n$的界选择闭集$F_n$，然后由第3部分得到一个球，在这个球上该界成立。

## 贝尔空间

@thm:baire-category的结论只涉及开集和稠密集。它在某些不完备的空间中也成立，并因此有了一个名称。

::: definition def:baire-space (贝尔空间)
度量空间$X$称为**贝尔空间**，如果$X$中任意可数个稠密开集的交都在$X$中稠密。
:::

::: lean def:baire-space
:::

所以@thm:baire-category说明每个完备度量空间都是贝尔空间。@prop:baire-residual-dense-open和@cor:baire-category的证明只用到了这一性质，所以该推论在每个非空贝尔空间中成立。

::: example ex:baire-spaces (贝尔空间)
1. $\mathbb{R}^n$、$C[a, b]$（赋予一致距离（@cor:cmpl-continuous-functions））、第7章中的巴拿赫空间，以及这些空间的闭子集，都是完备的（@thm:cmpl-closed-subspace）。因此它们都是贝尔空间。
2. 空间$\mathbb{Q}$不是贝尔空间，如上所示。它在自身中是第一纲的（@ex:baire-meagre）。
3. 区间$(0, 1)$赋予距离$|x - y|$后不完备。映射$h(t) = \tan(\pi t - \tfrac{\pi}{2})$是到$\mathbb{R}$上的连续双射，且其逆映射也连续。它把开集映为开集，把稠密集映为稠密集，两个方向都成立。因此$(0, 1)$是贝尔空间，因为$\mathbb{R}$是贝尔空间。
:::

例3表明，贝尔性质是关于开集的性质，而完备性依赖于度量。

## 纲与大小

用贝尔的说法，第一纲集是疏朗集（meagre set），不是疏朗集的集合是第二纲集。该定理说，非空完备空间在自身中是第二纲的，这也解释了它的名称。疏朗集是“小”的，余集是“大”的，这种意义不同于按计数论大小。第13章引入第三种意义，即零测集。这两种意义并不一致，Oxtoby的著作对它们作了比较 [@oxtoby1980]。

::: check chk:baire-theorem
1. 在@thm:baire-category的证明中，为什么用闭球$B_n$，而不用开球$B(c_n, r_n)$？
2. 设$F_n = [\tfrac1n, 1]$对$n \ge 1$成立，再加上$F_0 = \{0\}$。这些闭集覆盖了$[0, 1]$。它们当中哪些有非空内部？
3. 集合$\mathbb{N}$配备距离$|m - n|$，是贝尔空间吗？
:::
