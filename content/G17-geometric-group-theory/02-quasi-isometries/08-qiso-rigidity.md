---
title: 刚性
---

我们能从一个群的宏观结构中找出多少信息？对某些群来说，答案是：全部信息，只差有限群。这称为准等距刚性。我们列出一些结果，但不给出证明。下表中，$G$表示一个有限生成群。

| $G$ 与之准等距 | 那么 | 来源 |
| --- | --- | --- |
| $\mathbb{Z}^n$ | $G$有一个有限指数的子群，同构于$\mathbb{Z}^n$ | [@gromov1981b]；[@drutukapovich2018, 第16章] |
| 有限秩的自由群 | $G$含有一个有限指数的自由子群 | [@drutukapovich2018, 第20章]; [@stallings1968]; [@dunwoody1985] |
| $\mathbb{H}^2$ 或 $\pi_1(M_g)$，$g \geq 2$ | $G$几何地作用在$\mathbb{H}^2$上 | [@tukia1988]; [@gabai1992]; [@cassonjungreis1994] |
| $BS(1, n)$, $n \geq 2$ | $G$有一个有限正规子群$N$，使得$G/N$与$BS(1, n)$互可约 | [@farbmosher1999] |
| $SL(2, \mathbb{Z}[i])$ | $G$有一个有限正规子群$N$，使得$G/N$与$PSL(2, \mathbb{Z}[i])$互可约 | [@schwartz1995] |

最后一行是施瓦茨定理的一个特例。当$\Gamma$是秩为一的对称空间$Y$的等距群中的格，$\Gamma \backslash Y$不紧致，且$Y$不是$\mathbb{H}^2$时，该定理成立。对$\mathbb{H}^2$则不成立：$SL(2, \mathbb{Z})$属于第二行，它与所有秩至少为$2$的有限秩自由群属于同一行。

当$m, n \geq 2$时，群$BS(1, m)$和$BS(1, n)$只有在可公度的情形下才是准等距的，并且这当且仅当$m$和$n$是同一个整数的幂时成立[@farbmosher1998]。@fig:qiso-table展示了本书中的一些群。

::: figure fig:qiso-table {fig=g17-qiso-table width=1.0}
本书中的有限生成群，其中$K$是克莱因瓶群。实线连接可公度的群。虚线连接@prop:qiso-wreath中的两个群，它们准等距但不可公度。不同方框中的群互不准等距。
:::

::: check chk:qiso-rigidity
1. $G$与$\mathbb{Z}$是准等距的。表格中的哪一行适用？它给出了什么结论？$G$必须与$\mathbb{Z}$同构吗？
2. $BS(1, 4)$和$BS(1, 8)$准等距吗？$BS(1, 2)$和$BS(1, 3)$呢？
:::
