---
title: 练习
---

如本书始终所言，$k$是一个代数闭域。

::: exercise exr:pcrv-folium {level=1}
求$x^3 + y^3 = 3xy$在原点处的重数及切线。在特征$3$下，这条曲线是什么？
:::

::: exercise exr:pcrv-singular-points {level=1}
求出由$y^2 = x^2(x - 1)$给出的射影曲线在每种特征下的奇点，每个奇点处有多少条切线。
:::

::: exercise exr:pcrv-quartics {level=1}
四次曲线的射影空间的维数是多少？包含给定直线$L$作为其组成部分的四次曲线的线性系的维数是多少？
:::

::: exercise exr:pcrv-infinity {level=1}
求$y^2 = x^5$的无穷远点，及其重数和切线。
:::

::: exercise exr:pcrv-one-tangent {level=2}
设$\operatorname{char} k \ne 2$，并设$p$是$F$的一个二重点，它只有一条切线$L$。

1. 证明$p$是尖点，当且仅当$F|_L \ne 0$在$p$处恰好有一个阶数为$3$的零点。
2. 找出一个不可约四次曲线，其具有一个二重点，仅有一条切线，且不是尖点。
:::

::: exercise exr:pcrv-product {level=2}
1. 设$F$和$G$为非零形式。证明$m_p(FG) = m_p(F) + m_p(G)$，并求$FG$在$p$处的切线。
2. 证明每条光滑曲线都是不可约的。
:::

::: exercise exr:pcrv-invariant {level=2}
证明@prop:pcrv-invariant的第三部分。
:::

::: exercise exr:pcrv-hyperflex {level=2}
设$\operatorname{char} k = 0$，并设$F$是曲线$y = x^4$。求所有拐点。比较$h_F$与原点处切线的阶数。
:::

::: exercise exr:pcrv-node-parameter {level=2}
设$\operatorname{char} k \ne 2$。利用经过$y^2z = x^3 + x^2z$节点的直线，构造从$\mathbb{P}^1$到这个曲线的满射态射。哪些点被多次取到？若$q$是奇数，曲线上有多少个点$[a : b : c]$，其中$a, b, c \in \mathbb{F}_q$？
:::

::: exercise exr:pcrv-parabola {level=3}
设 $\operatorname{char} k \ne 2$。

1. 求$(y - x^2)^2 = x^5$与$(y - x^2)^2 = x^6$在原点处的类型。
2. 求一个具有$A_6$型点的四次曲线。
:::

::: exercise exr:pcrv-several {level=3}
设$p_1, \dots, p_r$为互不相同的点，且$m_1, \dots, m_r \ge 1$。证明：当$d \ge m_1 + \cdots + m_r - 1$成立时，@prop:pcrv-conditions中的余维数等于$\sum_i \frac{1}{2}m_i(m_i + 1)$。用一个例子说明，一般情况下$d$的这个上界不能变得更小。
:::

::: exercise exr:pcrv-hesse {level=3}
设$\operatorname{char} k \ne 3$。证明$x^3 + y^3 + z^3 + 3\lambda xyz$是光滑的，当且仅当$\lambda^3 \ne -1$。由$x^3 + y^3 + z^3$和$xyz$张成的射影束中，哪些曲线是奇异的？
:::

::: exercise exr:pcrv-hermitian {level=3}
设$\operatorname{char} k = p > 0$，且$F = x^{p + 1} + y^{p + 1} + z^{p + 1}$。证明$F$是光滑的，并且$h_F = 0$。然后证明，对$p \ge 3$，$F$上的每个点都是拐点。
:::

::: exercise exr:pcrv-fourfold {level=3}
对$\lambda \in k \setminus \{0, 1\}$，令$f_\lambda = xy(x - y)(x - \lambda y)$。证明：给定$\lambda$，使得$f_\lambda$与$f_\mu$在原点处形式等价的$\mu$至多有$24$个。因此普通的四重点有无穷多种类型。为什么这个论证对三重点不成立？
:::

::: exercise exr:pcrv-bitangents {level=4 source=plucker1839}
*双切线*是指这样一条直线$L$：它是光滑四次曲线$F$的双切线，使得$F|_L$是一个二次型的平方。于是$L$在两个点处相切，或者在一个点处接触阶数为$4$。在特征$0$下，每条光滑四次曲线恰有$28$条双切线。当$\operatorname{char} k \ne 2, 3$时，证明$x^4 + y^4 + z^4$的情形。其中有多少条双切线只有一个切点？
:::

::: exercise exr:pcrv-harnack {level=4 source=harnack1876}
设$F$是一个次数为$d \ge 3$、系数为实数的齐次多项式，它在$\mathbb{C}$上定义一条光滑曲线。证明它在$\mathbb{P}^2(\mathbb{R})$中的实点集合至多有$\frac{1}{2}(d - 1)(d - 2) + 1$个连通分支。

你可以使用两个拓扑事实。每个连通分支都是一个圆周在单射连续映射下的像。$\mathbb{P}^2(\mathbb{R})$中的两条闭曲线，如果它们都不提升为球面$S^2$上的闭曲线，那么它们必定相交。*提示：* 先对次数为$e$且$F$不整除它的齐次多项式$G$证明$\sum_p \operatorname{ord}_p(G) \le de$。然后选取次数为$d - 2$的$G$，使它经过许多实点。
:::

::: exercise exr:pcrv-compute {level=2 compute=true}
取$\mathbb{F}_7$上所有次数为$6$的首一多项式$f$。对每个$n$，统计满足以下条件的配对数目：这样一个$f$与$y^2 = f(x)$上一个类型为$A_n$的二重点，且二者坐标都在$\mathbb{F}_7$中。使用@alg:pcrv-double-type。然后为这些数目找出一个公式并证明它。
:::

::: exercise exr:pcrv-lean {level=2 lean=true}
在Lean中证明$y^2 - x^3$在任意域上不可约。这是以$y$为变量、系数属于$k[x]$的多项式。

```lean
import Mathlib.Algebra.Polynomial.SpecificDegree

open Polynomial

example {k : Type*} [Field k] :
    Irreducible (X ^ 2 - C (X ^ 3) : k[X][X]) := by
  sorry
```
:::

## 谈谈它

- 向朋友解释：为什么方程的最低次项给出了原点处的切线，以及为什么不需要求极限。
- 与小组讨论：实曲线图中哪些特征是可以信赖的，哪些需要借助复点来理解？
- 用自己的话讲讲主要想法：为什么用幂级数配方能把所有二重点归入同一张表？
- 项目：画出多组$(a, b)$所对应的实曲线$y^2 = x^3 + ax + b$，在$(a, b)$平面中标记曲线$4a^3 + 27b^2 = 0$，并描述穿过它时曲线形状如何变化。这条曲线自身有什么类型的奇点？
