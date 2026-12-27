---
title: 正则局部环
标签：sec:rlr-regular
---

## 定义与初等例子

::: definition def:rlr-regular-local (正则局部环)
诺特局部环$(A, \mathfrak{m}, k)$如果满足$\operatorname{edim} A = \dim A$，就称为**正则局部环**。
:::

::: lean def:rlr-regular-local
:::

由@prop:rlr-dim-edim，这等价于说$\mathfrak{m}$有$\dim A$个生成元。不等式$\dim A \le \operatorname{edim} A$给出一个方便的判别法：如果$\mathfrak{m}$有$r$个生成元，且$\dim A \ge r$，那么$A$是维数为$r$的正则局部环。当维数为$0$时，定义要求$\mathfrak{m} = 0$。所以维数为$0$的正则局部环就是域，而$k[x]/(x^2)$不是正则的。

::: example ex:rlr-first (正则局部环)
- $\mathbb{Z}_{(p)}$具有极大理想$(p)$和维数$1$。
- $k[[x_1, \dots, x_n]]$是$k[x_1, \dots, x_n]_{(x_1, \dots, x_n)}$的完备化（@prop:acmp-power-series）。它是诺特局部环，极大理想是$(x_1, \dots, x_n)$，由@cor:hsam-completion知其维数为$n$。所以它是正则的。
- 环 $\mathbb{Z}[x]_{(p, x)}$ 有极大理想 $(p, x)$，且 $0 \subset (p) \subset (p, x)$ 导出 $\dim \ge 2$。因此它是维数为 $2$ 的正则环，且不包含域。
:::

由@ex:rlr-edim，节点、尖点和锥面在原点都不是正则的。@fig:rlr-edim把两条曲线与一条直线作了比较。

::: figure fig:rlr-edim {fig=a7-rlr-edim width=0.95}
原点处的直线、节点和尖点，图中标出局部环的维数和嵌入维数。直线对应的环是正则的，这两个数相等。两条奇异曲线的这两个数分别为$1$和$2$。
:::

## 仿射空间的点

在代数闭域上，$k[x_1, \dots, x_n]$的极大理想是形如$(x_1 - a_1, \dots, x_n - a_n)$的理想，有$n$个生成元。在其他域上，极大理想更多，例如$\mathbb{R}[x]$中的$(x^2 + 1)$。它们所需的生成元也不多。

::: proposition prop:rlr-polynomial-local (仿射空间的局部环)
设$k$为任意域，$P = k[x_1, \dots, x_n]$和$\mathfrak{n}$是$P$的最大理想。则$\mathfrak{n}$由$n$个元素生成，且$P_{\mathfrak{n}}$是维数为$n$的正则局部环。
:::

::: proof
我们为每个变量找一个生成元。对$0 \le i \le n$，令$P_i = k[x_1, \dots, x_i]$和$\mathfrak{n}_i = \mathfrak{n} \cap P_i$。把@prop:nlst-residue-fields用于包含映射$P_i \subseteq P$，可知$\mathfrak{n}_i$是$P_i$的极大理想。所以$K_i = P_i/\mathfrak{n}_i$是域。

我们对$i$归纳，证明$\mathfrak{n}_i$可以由$i$个元素生成。当$i = 0$时，有$\mathfrak{n}_0 = 0$。当$i \ge 1$时，$P_i = P_{i-1}[x_i]$模去$\mathfrak{n}_{i-1}P_i$的商环是$K_{i-1}[x_i]$。$\mathfrak{n}_i$的像是这个主理想整环的极大理想，所以它由一个多项式生成。把它提升到$h_i \in \mathfrak{n}_i$。于是$\mathfrak{n}_i = \mathfrak{n}_{i-1}P_i + (h_i)$，它有$i$个生成元。

所以$\mathfrak{n} = \mathfrak{n}_n$有$n$个生成元，它们生成了$P_{\mathfrak{n}}$的最大理想。由@cor:nlst-polynomial-dimension可知$\mathfrak{n}$的高度为$n$，且$\dim P_{\mathfrak{n}} = n$。因此$\operatorname{edim} P_{\mathfrak{n}} \le n = \dim P_{\mathfrak{n}}$，且$P_{\mathfrak{n}}$是正则的。
:::

::: lean prop:rlr-polynomial-local
:::

对$\mathbb{R}[x, y]$中的$\mathfrak{n} = (x^2 + 1, y - x)$，剩余域是$\mathbb{C}$。证明中求出$h_1 = x^2 + 1$和$h_2 = y - x$。余切空间在$\mathbb{C}$上是$2$维的，在$\mathbb{R}$上是$4$维的。

## 一维

::: proposition prop:rlr-dimension-one (一维正则局部环)
设$(A, \mathfrak{m}, k)$是维数为$1$的诺特局部环。则$A$是正则的，当且仅当$A$是离散赋值环。
:::

::: proof
由@thm:dede-dvr，离散赋值环的极大理想是主理想，所以$\operatorname{edim} A \le 1 = \dim A$，从而$A$是正则的。

反过来，设$\mathfrak{m} = (\pi)$。先证$A$是整环。若$\pi$是幂零元，则$\mathfrak{m}$是唯一的素理想，且$\dim A = 0$。所以对每个$n$都有$\pi^n \ne 0$。设$a, b \in A$非零。由 Krull 交定理（@thm:acmp-krull-intersection），$\bigcap_n \mathfrak{m}^n = 0$。所以存在最大的$r$使$a \in (\pi^r)$，且$a = u\pi^r$，其中$u \notin \mathfrak{m}$是单位。同样，$b = v\pi^s$，其中$v$是单位。于是$ab = uv\pi^{r+s} \ne 0$。所以$A$是极大理想为主理想的整环，从而@thm:dede-dvr适用。
:::

::: lean prop:rlr-dimension-one
:::

所以正则局部环是把离散赋值环推广到任意维数。这里不需要假设$A$是整环。下一节将在任意维数下证明这一点。

::: check chk:rlr-regular
1. $\mathbb{Z}/p^2$是正则局部环吗？$\mathbb{Z}/p$呢？
2. 求$\mathbb{Q}[x, y]$在点$(\sqrt 2, \sqrt 2)$处的极大理想的生成元，要求两个生成元，它们构成映射$x, y \mapsto \sqrt 2$的核。
3. 对于哪些$n$，$k[x, y]/(y - x^n)$在原点处的局部环是离散赋值环？其中$n \ge 1$。
:::
