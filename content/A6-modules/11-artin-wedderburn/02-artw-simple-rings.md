---
title: 简单环
---

## 矩阵环的双边理想

在 $M_2(\mathbb{Z})$ 中，元素全为偶数的矩阵构成一个双边理想 $M_2(2\mathbb{Z})$。所以 $M_2(\mathbb{Z})$ 不是单环。$M_2(n\mathbb{Z})$ 是 $M_2(\mathbb{Z})$ 的全部双边理想，由 @prop:artw-matrix-ideals 可知。@thm:artw-matrix-simple 的证明在此不适用，因为 $a_{kl}$ 在 $\mathbb{Z}$ 上不可逆。

::: proposition prop:artw-matrix-ideals (矩阵环的双边理想)
设$R$为一个环，$n \geq 1$。$M_n(R)$的双边理想是形如$M_n(I)$的集合，其中$I$是$R$的一个双边理想，且不同的$I$对应不同的理想。特别地，$M_n(R)$是单环当且仅当$R$是单环。
:::

::: proof
设 $I$ 是 $R$ 的双边理想，则集合 $M_n(I)$ 对加法封闭，并且 $BA$ 和 $AB$ 的每个元素都是乘积之和，其中每个乘积的因子有一个属于 $I$。所以 $M_n(I)$ 是双边理想。它由它的 $(1, 1)$ 元素确定 $I$。

设$J$是$M_n(R)$的双边理想，且设$I = \{ a \in R : a E_{11} \in J \}$。则$I$是双边理想，因为$(rE_{11})(aE_{11})(sE_{11}) = ras E_{11}$。对于$A \in J$，
$$ E_{1k} \, A \, E_{l1} = a_{kl} E_{11} \in J , $$
所以 $A$ 的每个元素都属于 $I$，且 $J \subseteq M_n(I)$。反过来，对 $A \in M_n(I)$，$A = \sum_{k,l} E_{k1}(a_{kl} E_{11}) E_{1l}$ 的每一项都属于 $J$，所以 $M_n(I) \subseteq J$。
:::

::: lean prop:artw-matrix-ideals
:::

所以 $M_2(\mathbb{Z})$ 的双边理想是满足 $n \geq 0$ 的 $M_2(n\mathbb{Z})$，它们与 $\mathbb{Z}$ 的理想的序相同（@fig:artw-two-sided）。左理想则多得多。行向量属于 $\mathbb{Z} \cdot (1, 2)$ 的矩阵构成一个左理想，论证同 @prop:artw-left-ideals，且它不是 $M_2(I)$ 的形式。

::: figure fig:artw-two-sided {fig=a6-artw-two-sided width=0.9}
包含 $12\mathbb{Z}$ 的 $\mathbb{Z}$ 的理想，以及包含 $M_2(12\mathbb{Z})$ 的 $M_2(\mathbb{Z})$ 的双边理想。每条线把每个理想与其中最大的理想相连。映射 $I \mapsto M_2(I)$ 使这两个图相匹配（@prop:artw-matrix-ideals）。
:::

## 韦伊代数

单环不一定是阿廷环。设 $k$ 是特征为 $0$ 的域，设 $A_1 = A_1(k)$ 是 @def:lmod-weyl-algebra 上的韦伊代数，由 $X$ 和 $\partial$ 生成，满足 $\partial X - X \partial = 1$（@eq:lmod-weyl）。在 $k[x]$ 的基 $x^m$ 上，算子 $X$ 向上移动一步，$\partial$ 向下移动一步并带有因子 $m$（@fig:artw-weyl）。

::: figure fig:artw-weyl {fig=a6-artw-weyl width=0.9}
$X$与$\partial$作用于$1, x, \dots, x^4$。每一条向右的箭头表示乘以$x$。每一条向左的箭头表示导数，将$x^m$映射到$m x^{m-1}$；其标签为$m$。在特征$0$下，没有标签$0$，因此$\partial^m x^m = m!$是一个非零常数。
:::

$A_1$ 的每个元素都有唯一形式 $P = \sum_{i=0}^{m} f_i(x) \partial^i$。若这样的和作为算子为 $0$，取最小的 $i$ 使 $f_i \neq 0$，并将该和作用于 $x^i$。结果为 $i! \, f_i(x) = 0$，矛盾。若 $f_m \neq 0$，称 $m$ 为 $P$ 的阶。对 $i$ 归纳，由关系 @eq:lmod-weyl 可得
$$ \partial^i X - X \partial^i = i \, \partial^{i-1} . $$ {#eq:artw-weyl-commutator}

::: proposition prop:artw-weyl-simple (韦伊代数是单环，但不是阿廷环。) {lean="none: the proof needs the Weyl algebra as a ring of operators on polynomials and a long commutator argument, which are not in Lean yet"}
设$k$是一个特征为$0$的域。则$A_1(k)$是单环，且它既不是左阿廷环，也不是一个除环上的矩阵环。
:::

::: proof
设 $J \neq 0$ 为双边理想，设 $P = \sum_{i \leq m} f_i \partial^i \in J$ 为非零且阶 $m$ 最小。多项式 $f_i$ 与 $X$ 可交换，所以由 @eq:artw-weyl-commutator 可得
$$ PX - XP = \sum_{i=1}^{m} i \, f_i \, \partial^{i-1} \in J . $$
若 $m \geq 1$，则该元素的阶为 $m - 1$，因为在特征 $0$ 下 $m f_m \neq 0$。这与 $m$ 的选择矛盾。所以 $m = 0$，且 $P = f(x)$ 是非零多项式。现作为算子有 $\partial f - f \partial = f'$，因为 $(fg)' - fg' = f'g$。将这个交换子取 $\deg f$ 次。结果是在 $J$ 中的非零常数，所以 $J = A_1$。

左理想链$A_1 \partial \supseteq A_1 \partial^2 \supseteq \cdots$是严格递减的。若$\partial^m = Q \partial^{m+1}$，将两边作用于$x^m$：左边得到$m!$，右边得到$0$。因此$A_1$不是左阿廷环，也不是一个除环上的矩阵环，由@thm:artw-matrix-simple可知。
:::

在特征 $p$时，证明在标签 $p$处中断于 @fig:artw-weyl，而 @exr:artw-weyl-char-p说明了问题所在。

## 具有最小左理想的简单环

具有一个最小左理想的单环由该最小左理想的若干个副本构成。这是下一节的第一步。

::: lemma lem:artw-minimal-semisimple (一个具有最小左理想的简单环)
设 $R$ 是带有最小左理想 $L$ 的单环。则 $R$ 是半单环，对某个 $n \geq 1$ 有 ${}_R R \cong L^n$，且每个简单左 $R$-模都同构于 $L$。
:::

::: proof
对 $r \in R$，映射 $L \to R$（$x \mapsto xr$）是像为 $Lr$ 的左模同态。其核为 $0$ 或 $L$，因为 $L$ 是单模。所以 $Lr$ 是 $0$ 或同构于 $L$。和 $\sum_{r \in R} Lr$ 是左理想，且对右乘封闭，因为 $(Lr)s = L(rs)$。所以它是双边理想。它包含 $L = L \cdot 1 \neq 0$，所以它就是 $R$。于是 ${}_R R$ 是简单子模之和，每个都同构于 $L$，因此 $R$ 是半单的。由 @thm:ssm-equivalent 和 @cor:ssm-ring-finite，$R$ 是若干 $Lr$ 的有限直和，所以 $R \cong L^n$。最后的陈述是 @cor:ssm-ring-finite。
:::

::: lean lem:artw-minimal-semisimple
:::

::: check chk:artw-simple-rings
1. 求由 $\begin{bmatrix} 6 & 0 \\ 0 & 9 \end{bmatrix}$ 生成的 $M_2(\mathbb{Z})$ 的双边理想。
2. $M_3(\mathbb{H})$是单环吗？$M_2(\mathbb{Z}/4)$是单环吗？
3. 证明 $A_1(k)$ 是单环时，在哪里用到了 $\operatorname{char} k = 0$？
:::
