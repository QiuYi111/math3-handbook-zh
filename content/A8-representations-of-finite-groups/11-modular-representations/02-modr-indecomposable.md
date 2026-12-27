---
title: 单模与不可分解模
---

本节中$k$是特征为$p$的域，所有模都是有限维的。没有马施克定理时，两类基本构件就分道扬镳：单模是合成列的因子，不可分解模是直和的直和项。

## 不可分解的直和项

由A6，@thm:flen-krull-schmidt，每个$k[G]$-模都是若干不可分解模的直和，且这些直和项在同构意义下和顺序上都是唯一的。由A6，@thm:flen-jordan-holder，合成因子也是唯一的。当$p \nmid |G|$时，这两份列表一致。当$p \mid |G|$时，它们不同：@prop:modr-cyclic-p的模$J_p$不可分解，有$p$个平凡合成因子。

## 根

设$J = J(k[G])$是A6中@def:jrad-jacobson-radical定义的雅各布森根。由A6，@thm:jrad-characterizations，$J$是在每个单模上都作用为$0$的元素构成的集合。由A6，@thm:jrad-semisimple-quotient，$k[G]/J$是半单的。所以单$k[G]$-模就是$k[G]/J$的单模。

若$p \mid |G|$，则$J \ne 0$。事实上，$N = \sum_{g \in G} g$张成一个双边理想，且$N^2 = |G| N = 0$（@prop:msk-converse），所以由A6，@prop:jrad-nil-in-radical，$N \in J$。若$p \nmid |G|$，则$k[G]$是半单的（@cor:msk-semisimple），且$J = 0$。对于循环群，A6中的@prop:jrad-group-algebra计算$J$：当$C_p$时，它是理想$(g - 1)$。

代数$\mathbb{F}_2[S_3]$展示了根的作用（@fig:modr-loewy）。令$r = (1\,2\,3)$和$s = (1\,2)$。元素$e = 1 + r + r^2$是中心的，且$re = e$，所以在特征$2$下$e^2 = 3e = e$。理想$P_1 = k[G]e$的基为$e, se$。这里$r$的作用是$1$，而$s$交换这两个向量，所以$P_1$是$S_3/C_3 \cong C_2$的模$J_2$。在@sec:modr-opening到平面$V_0$上的作用中，$e$的作用是$0$，因为$r^2 + r + 1 = 0$。由$S_3$在$V_0$上得到的六个矩阵正是$\mathrm{GL}_2(\mathbb{F}_2)$的六个元素，它们张成$M_2(\mathbb{F}_2)$。所以$k[G](1 - e) \cong M_2(\mathbb{F}_2)$，即两个$V_0$的直和。在$k \oplus V_0$上的作用把$k[G]$满射到$k \times M_2(\mathbb{F}_2)$上，其维数为$5$。这个商是半单的，所以$J$位于核中，该核为满足$N = e(1 + s)$的直线$kN$。由于$N^2 = 0$，我们得到$J = kN$和$J^2 = 0$。

::: figure fig:modr-loewy {fig=a8-modr-loewy width=0.9}
代数$\mathbb{F}_2[S_3]$按层分解为不可分解左理想的直和。理想$P_1 = k[G]e$的顶层是$P_1/JP_1$，底层是$JP_1 = kN$，两者都是平凡模。两个$V_0$各有一层，且$J$将它们消去。
:::

## 素数幂阶群

对于$p$-群，根尽可能大。令$\varepsilon: k[G] \to k$把$\sum a_gg$映到$\sum a_g$。它的核$I$是增广理想，基为$g - 1$，其中$g \ne 1$。

::: proposition prop:modr-p-group (阶为$p$的幂的群) {lean="none: the proof needs a fixed vector of a p-group in characteristic p and the Jacobson radical of k[G], which is long and left to a later pass"}
设 $\operatorname{char} k = p$。

1. 如果$G$是$p$-群，则平凡模是唯一的简单$k[G]$-模。
2. 如果$G$是$p$-群，则$J(k[G]) = I$，维数为$|G| - 1$。
3. 对任意$G$，正规$p$-子群$P$在每个单$k[G]$-模上的作用都是恒等变换。
:::

::: proof
1. 我们对$|G|$作归纳。设$S$是单模，并设$G \ne 1$。由A3，@prop:act-p-group-center，$Z(G) \ne 1$，所以它有阶为$p$的元素$z$。在$S$上，$(z - 1)^p = z^p - 1 = 0$，所以$z - 1$有非零核$K \ne 0$。因为$z$是中心元，$K$是子模，所以$K = S$，且$z$作用为$1$。所以$S$是$G/\langle z \rangle$的单模，由归纳假设它是平凡的。

2. 由第1部分和A6，@thm:jrad-characterizations，$J$是在平凡模上作用为$0$的元素构成的集合，即$J = \ker \varepsilon = I$。

3. 设$S$是单模。由第1部分，$S$的简单$k[P]$-子模是平凡的，所以由$P$固定的向量空间$S^P$不是$0$。对于$g \in G$和$v \in S^P$，对$x \in P$有$x(gv) = g(g^{-1}xg)v = gv$，因为$P$是正规的。所以$S^P$是子模，且$S^P = S$。
:::

对于$S_4$和$p = 2$，第3部分适用于阶为$4$的正规子群$V_4$。所以$\mathbb{F}_2[S_4]$的单模就是$S_4/V_4 \cong S_3$的单模：平凡模和平面$V_0$。

有多少个单模？由于$k[G]/J$是半单的，当$k$是代数闭域时，A6中@cor:artw-closed给出$k[G]/J \cong M_{n_1}(k) \times \dots \times M_{n_l}(k)$，其中有$l$个单模，维数分别为$n_1, \dots, n_l$。下一节将说明$l$是$p$-正则类的个数，所以$l$不超过类的个数。

::: check chk:modr-indecomposable
1. 求$J(\mathbb{F}_2[C_2 \times C_2])$的维数，以及一组基。
2. 为什么$\mathbb{F}_2[S_3]$在@fig:modr-loewy中的维度是$6 = 2 + 2 \cdot 2$？
3. 设 $G = \langle g \rangle \cong C_6$ 和 $k = \mathbb{F}_3$。使用 @prop:modr-p-group 的第 3 部分与 $P = \langle g^2 \rangle$，求出简单的 $k[G]$-模。
:::
