---
title: 平衡映射
---

## 从向量空间到模

A2卷第11章构造了域$F$上两个向量空间的张量积$V \otimes W$。每个双线性映射$\beta : V \times W \to U$恰好通过一个线性映射$\tilde\beta : V \otimes W \to U$分解，满足$\tilde\beta(v \otimes w) = \beta(v, w)$（@def:tp-tensor-product）。如果$V$和$W$的基分别为$e_1, \dots, e_m$和$f_1, \dots, f_n$，那么$mn$个张量$e_i \otimes f_j$是$V \otimes W$的一组基（@thm:tp-basis）。

模通常没有基，其张量积可能小得多。以$\mathbb{Z}$上的情形为例，设$\beta : \mathbb{Z}/4 \times \mathbb{Z}/6 \to A$是到阿贝尔群$A$的映射，对每个变量都可加，并记$g = \beta(1, 1)$。由可加性得$\beta(a, b) = ab\, g$。又有$4g = \beta(4, 1) = \beta(0, 1) = 0$和$6g = \beta(1, 6) = \beta(1, 0) = 0$，所以$2g = 6g - 4g = 0$。因此$\beta(a, b)$只依赖于$ab \bmod 2$。

从$\mathbb{Z}/4 \times \mathbb{Z}/6$到$\mathbb{Z}/2$的映射$\mu(a, b) = ab \bmod 2$是良定义的。$a$变化$4$的倍数，或$b$变化$6$的倍数时，$ab$的变化是偶数。它对每个变量都可加。每个$\beta$都等于$h \circ \mu$，其中$h : \mathbb{Z}/2 \to A$是满足$h(1) = g$的同态，它存在是因为$2g = 0$。所以$\mu$是这类映射中最一般的，而$\mathbb{Z}/4$与$\mathbb{Z}/6$的张量积将是$\mathbb{Z}/2$，尽管$4 \cdot 6 = 24$（@prop:tnsm-cyclic-groups在@sec:tnsm-over-z中）。

在环 $R$ 上，有两件事发生变化。$M \times N$ 上的映射取值于一个阿贝尔群。当 $R$ 不是交换时，$R$ 必须从右作用于 $M$，从左作用于 $N$。@fig:tnsm-opening 表明了万有性质，@sec:tnsm-construction 予以证明。


## 平衡映射

一个右$R$-模$M$，记作$M_R$，具有作用$M \times R \to M$与$m(rs) = (mr)s$（@def:lmod-right-module）。

::: definition def:tnsm-balanced-map (平衡映射)
设$R$为一个环，$M$为右$R$-模，$N$为左$R$-模，$A$为一个阿贝尔群。映射$\beta : M \times N \to A$称为**平衡映射**，或$R$-平衡映射，当对所有$m, m' \in M$、$n, n' \in N$和$r \in R$成立：

1. $\beta(m + m', n) = \beta(m, n) + \beta(m', n)$;
2. $\beta(m, n + n') = \beta(m, n) + \beta(m, n')$;
3. $\beta(mr, n) = \beta(m, rn)$.
:::

::: lean def:tnsm-balanced-map
:::

规则1和规则2说明$\beta$在每个变量上具有可加性。它们为每个整数$k$给出$\beta(0, n) = \beta(m, 0) = 0$和$\beta(km, n) = k\, \beta(m, n) = \beta(m, kn)$。规则3将标量移到逗号之后。

::: example ex:tnsm-balanced (四个平衡地图)
1. 作用。设$R$在自身上从右作用，且$N$是左$R$-模。映射$R \times N \to N$$(r, n) \mapsto rn$是平衡的：规则1和2是$N$的分配律，规则3是$(rs)n = r(sn)$。
2. 行与列。设$M = R^{1 \times d}$为$R$上的行向量，是$(x_1, \dots, x_d)r = (x_1 r, \dots, x_d r)$的右模，设$N = R^{d \times 1}$为列向量，是左模。乘积$\beta(x, y) = \sum_i x_i y_i$是平衡的，因为$\sum_i (x_i r) y_i = \sum_i x_i (r y_i)$。这在任意环上成立，例如四元数$\mathbb{H}$。
3. 在$\mathbb{Z}$上。对$r = k$而言，规则3可由规则1和规则2推出。因此，一个$\mathbb{Z}$-平衡映射就是在每个变量上可加的映射，例如上面的$\mu$。
4. 一个没有作用的目标。映射$\beta : \mathbb{C} \times \mathbb{C} \to \mathbb{R}$，$\beta(z, w) = \operatorname{Re}(zw)$，是$\mathbb{C}$-平衡的，因为$\operatorname{Re}((zr)w) = \operatorname{Re}(z(rw))$。但无法提出因子$i$：$\beta(i, 1) = 0$，而$i\,\beta(1, 1) = i$。
:::

当$R$可交换时，到$R$-模$P$的双线性映射$\beta : M \times N \to P$是平衡的，因为$\beta(mr, n) = r\beta(m, n) = \beta(m, rn)$。例4表明逆命题不成立。

## 为什么左右之分很重要

在交换环上，左模也是右模，其作用满足$mr = rm$。否则此规则不成立：当$rs \neq sr$时，$m(rs) = (rs)m$与$(mr)s = s(rm) = (sr)m$不同。一个右$R$-模是相反环$R^{\mathrm{op}}$上的左模（@def:lmod-opposite-ring，@prop:lmod-right-is-left）。

为什么不取两个左模，并要求$\beta(rm, n) = \beta(m, rn)$？设$\beta$在每个变量上可加，并满足这条规则，然后把$r$和$s$依次移过逗号：
$$ \beta((rs)m, n) = \beta(r(sm), n) = \beta(sm, rn) = \beta(m, s(rn)) = \beta(m, (sr)n). $$
将规则作用于$rs$得到$\beta((rs)m, n) = \beta(m, (rs)n)$。相减：对所有$m$、$n$、$r$和$s$，有$\beta(m, (rs - sr)n) = 0$。在四元数中，$ij - ji = 2k$可逆，因此每个$n$等于$(ij - ji)n'$与$n' = (2k)^{-1} n$的乘积，并且$\beta(m, n) = 0$。所以在$\mathbb{H}$上，当两个模都在左侧时，唯一的此类映射是$0$。

在右边使用$M$时，相同的计算不会给出任何条件：
$$ \beta(m(rs), n) = \beta((mr)s, n) = \beta(mr, sn) = \beta(m, r(sn)) = \beta(m, (rs)n), $$
这就是关于标量$rs$的规则3。把$\beta(m, n)$写成乘积$m \cdot n$。于是规则3就是结合律$(m r) n = m (r n)$，正如例2中行乘列的情形。张量积$M \otimes_R N$正是这些乘积所在的空间。

通常$m \cdot n$没有来自外部的标量倍数，除非$M$是双模（@def:lmod-bimodule）。

::: check chk:tnsm-balanced
1. 映射$\mathbb{Z}/4 \times \mathbb{Z}/6 \to \mathbb{Z}/3$、$(a, b) \mapsto ab \bmod 3$是否良定义？
2. 证明$\beta(m, n) = m + n$在$\mathbb{Z} \times \mathbb{Z}$中不平衡，而$\beta(m, n) = 5mn$是平衡的。
3. 设$R = M_2(\mathbb{R})$，设$M = \mathbb{R}^{1 \times 2}$在作用$x \mapsto xB$下对$B \in R$成立，且设$N = \mathbb{R}^{2 \times 1}$具有$y \mapsto By$。证明$(x, y) \mapsto xy$是$R$-平衡的。
4. 证明每一个在每个变量上都是可加的映射$\mathbb{Z}/2 \times \mathbb{Z}/3 \to A$都是$0$。
:::
