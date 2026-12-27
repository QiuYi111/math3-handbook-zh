---
title: 格点证明
---

艾森斯坦引理把$\left(\frac{q}{p}\right)$和$\left(\frac{p}{q}\right)$都写成格点个数的符号。这两个计数正好填满一个矩形，由此证明了该定律。

::: proposition prop:rcp-lattice-count (两个计数填满一个矩形)
设$p$和$q$为不同的奇素数，$h = (p - 1)/2$和$k = (q - 1)/2$。则
$$
\sum_{x=1}^{h} \left\lfloor \frac{qx}{p} \right\rfloor + \sum_{y=1}^{k} \left\lfloor \frac{py}{q} \right\rfloor = hk.
$$
:::

::: proof
数矩形$1 \leq x \leq h$，$1 \leq y \leq k$中的$hk$个格点$(x, y)$。没有点落在对角线$py = qx$上，因为那将迫使$p \mid qx$，进而$p \mid x$，这与$0 < x < p$矛盾。点位于对角线下方当且仅当$y < qx/p$。对固定的$x$，这些是满足$1 \leq y \leq \lfloor qx/p \rfloor$的$y$，它们都在矩形内，因为$qx/p < q/2$推出$\lfloor qx/p \rfloor \leq k$。所以第一个和计数的是对角线下的点。同理，交换$x$和$y$的角色，第二个和计数的是对角线上方的点。
:::

@fig:rcp-lattice-counts展示了$p = 5$和$q = 7$的计数：对角线下方3个点，上方3个点，总共有$2 \cdot 3 = 6$个点。

::: figure fig:rcp-lattice-counts {fig=t1-rcp-lattice-counts width=0.5}
$p = 5$和$q = 7$的矩形。对角线$5y = 7x$将下方的点$(1, 1)$、$(2, 1)$、$(2, 2)$与上方的点$(1, 2)$、$(1, 3)$、$(2, 3)$分隔开。两组点的数量都是3，所以$\left(\frac{7}{5}\right) = \left(\frac{5}{7}\right) = -1$。
:::

## 证明

我们现在可以证明@thm:rcp-reciprocity。

::: proof (二次互反律的证明)
$p$和$q$都是奇数。由艾森斯坦引理，$\left(\frac{q}{p}\right) = (-1)^{T_1}$和$\left(\frac{p}{q}\right) = (-1)^{T_2}$，其中$T_1$和$T_2$分别是@prop:rcp-lattice-count中的两个和。所以
$$
\left(\frac{q}{p}\right) \left(\frac{p}{q}\right) = (-1)^{T_1 + T_2} = (-1)^{hk} = (-1)^{\frac{p-1}{2} \cdot \frac{q-1}{2}}.
$$
:::

整个证明分为三个步骤：高斯引理（@thm:qres-gauss-lemma）、艾森斯坦引理（@thm:rcp-eisenstein）以及矩形点数的计数。每个步骤仅使用余数和奇偶性。该证明说明了符号的含义：它是某个矩形中点的个数的奇偶性。当矩形的两条边$h$和$k$均为奇数时，该矩形恰好有奇数个点。

高斯1808年的第三个证明也用了同样的计数方法，只是没有图示。艾森斯坦于1844年在柏林求学期间，在一篇三页的短文中画出了格点@eisenstein1844。

::: check chk:rcp-lattice
1. 对于$p = 3$和$q = 7$，画出矩形，数一数对角线下方和上方的点数。
2. 对$p = 11$和$q = 13$验证@prop:rcp-lattice-count，并推出$\left(\frac{11}{13}\right) \left(\frac{13}{11}\right)$。
:::
