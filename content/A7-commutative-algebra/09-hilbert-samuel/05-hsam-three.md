---
title: 三个数
---

设$(A, \mathfrak{m}, k)$为一个诺特局部环。现在有三个数值来衡量它的大小。

1. $\dim A$是$A$（@def:prsp-krull-dimension）中素数链长度的上确界。
2. $d(A)$，即希尔伯特-塞缪尔多项式的次数，它由任意定义理想算出（@prop:hsam-independent）。
3. $\delta(A)$是生成$A$的定义理想所需的最少元素个数。

第一个数涉及链，第二个数涉及计数，第三个数涉及方程。最后一个数是有限的，因为$\mathfrak{m}$是有限生成的。它等于$0$当且仅当零理想是定义理想，即$A$是阿廷环。由@eq:hsam-curve-length得结点有$d(A) = 1$，维数定理将给出$\dim A = 1$。它有$\delta(A) = 1$，因为$x$生成一个定义理想：模$x$后，方程变为$y^2 = 0$。

我们将围绕@fig:hsam-three中的三角形$\delta \ge d \ge \dim \ge \delta$展开。本节证明前两个不等式。

::: figure fig:hsam-three {fig=a7-hsam-three width=0.6}
诺特局部环的三个数。每个箭头从较大的数指向较小的数，并标出证明所在的位置。
:::

::: proposition prop:hsam-d-le-delta (增长最多等于方程的个数)
对于诺特局部环$A$，有$d(A) \le \delta(A)$。
:::

::: proof
设$\mathfrak{q}$是定义理想，有$r = \delta(A)$个生成元。由@thm:hsam-samuel知，$\chi_{\mathfrak{q}, A}$的次数至多为$r$，且该次数为$d(A)$。
:::

::: lean prop:hsam-d-le-delta
:::

## 精确序列中的增长

对第二个不等式，我们逐个除以一个元素，并观察增长是否下降。设$N \subseteq M$是有限生成模，$\mathfrak{q}$是定义理想。$M/\mathfrak{q}^nM \to (M/N)/\mathfrak{q}^n(M/N)$的核是$N/(N \cap \mathfrak{q}^nM)$，而非$N/\mathfrak{q}^nN$。阿廷-里斯引理（@thm:acmp-artin-rees）说明$N$的两个滤过很接近。存在整数$c \ge 0$，使得
$$ N \cap \mathfrak{q}^nM = \mathfrak{q}^{n - c}(N \cap \mathfrak{q}^cM) \qquad \text{for all } n \ge c . $$ {#eq:hsam-artin-rees}

::: lemma lem:hsam-additive (首项相加)
设$0 \to N \to M \to L \to 0$是有限生成$A$-模的短正合列，且$N \ne 0$成立，设$\mathfrak{q}$是$A$的一个定义理想。那么
$$ \chi_{\mathfrak{q}, M} = \chi_{\mathfrak{q}, L} + \chi_{\mathfrak{q}, N} - \rho , $$
其中$\rho$是多项式，满足$\deg \rho < d(N)$。特别地，$d(M) = \max(d(N), d(L))$。
:::

::: proof
我们可以取$N \subseteq M$，并取$L = M/N$。令$\lambda(n) = \ell(N/(N \cap \mathfrak{q}^nM))$。由可加性，有$\lambda(n) = \ell(M/\mathfrak{q}^nM) - \ell(L/\mathfrak{q}^nL)$，所以当$n$足够大时，$\lambda$是多项式。由@eq:hsam-artin-rees，对$n \ge c$，有
$$ \mathfrak{q}^nN \subseteq N \cap \mathfrak{q}^nM \subseteq \mathfrak{q}^{n - c}N , \qquad \text{so} \qquad \chi_{\mathfrak{q}, N}(n - c) \le \lambda(n) \le \chi_{\mathfrak{q}, N}(n) $$
当$n$充分大时。外层多项式具有相同的次数和相同的首项系数。因此$\lambda$也具有这些性质，而$\rho = \chi_{\mathfrak{q}, N} - \lambda$的次数小于$d(N)$。最后的结论由此成立，因为所有首项系数均为正，不可能相互抵消。
:::

::: lean lem:hsam-additive
:::

::: corollary cor:hsam-drop (除以一个非零因子)
设$M \ne 0$是有限生成的$A$-模，并设$x \in \mathfrak{m}$满足：若$xu = 0$且$u \in M$，则$u = 0$。则$d(M/xM) \le d(M) - 1$。
:::

::: proof
乘以$x$是从$M$到$N = xM$的同构，因此$\chi_{\mathfrak{q}, N} = \chi_{\mathfrak{q}, M}$。在带有$L = M/xM$的@lem:hsam-additive中，这两项相互抵消，且$\chi_{\mathfrak{q}, L} = \rho$的次数小于$d(M)$。
:::

::: lean cor:hsam-drop
:::

## 链的长度由增长性限制

设$C \ne 0$是$A$的商环。数$d(C)$既可以在$C$上计算，也可以在$A$上计算，因为两个极大理想的幂对$C$的作用方式相同。

::: proposition prop:hsam-dim-le-d (维数至多为增长率)
对诺特局部环$A$，有$\dim A \le d(A)$。特别地，$\dim A$是有限的。
:::

::: proof
我们对$d(A) \ge 0$进行归纳。若$d(A) = 0$，则当$n$充分大时$\ell(A/\mathfrak{m}^n)$为常数，因此对某个$n$有$\mathfrak{m}^n = \mathfrak{m}^{n + 1}$成立。由中山引理得$\mathfrak{m}^n = 0$。于是$\mathfrak{m}$是$A$唯一的素理想，且$\dim A = 0$。

设$d(A) \ge 1$，并设$\mathfrak{p}_0 \subsetneq \mathfrak{p}_1 \subsetneq \dots \subsetneq \mathfrak{p}_l$为素理想链。我们要证明$l \le d(A)$；可以假设$l \ge 1$。整环$B = A/\mathfrak{p}_0$是诺特局部环。$B$的极大理想是$\mathfrak{m}$的像，因此$B/\mathfrak{m}^nB$是$A/\mathfrak{m}^n$的商环。故有$d(B) \le d(A)$。

选取$x \in \mathfrak{p}_1$在$\mathfrak{p}_0$之外。它在整环$B$中的像非零，因此是非零因子，且不是单位。设$C = B/xB$，它是一个非零的诺特局部环。由@cor:hsam-drop得$d(C) \le d(B) - 1 \le d(A) - 1$。由归纳法得$\dim C \le d(C)$。素理想$\mathfrak{p}_1, \dots, \mathfrak{p}_l$都包含$\mathfrak{p}_0$和$x$，因此它们给出$C$中长度为$l - 1$的链。所以$l - 1 \le \dim C \le d(A) - 1$。
:::

::: lean prop:hsam-dim-le-d
:::

::: check chk:hsam-three
1. 求$A = k[x, y]_{(x, y)}$和$A = k[x]/(x^3)$的$\dim A$、$d(A)$与$\delta(A)$。
2. 设$A = \mathbb{Z}_{(p)}$和$M = \mathbb{Z}_{(p)} \oplus \mathbb{Z}/p$。求$\ell(M/p^nM)$，并读出$d(M)$。
3. 取@lem:hsam-additive并设$A = M = k[x]_{(x)}$、$N = xM$和$\mathfrak{q} = (x)$。计算$\rho$以及@eq:hsam-artin-rees中最小的$c$。
:::
