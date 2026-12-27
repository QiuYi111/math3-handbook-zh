---
title: 练习
---

与本书其他地方一样，$k$是代数闭域。

::: exercise exr:bzt-parabola-circle {level=1}
在每种特征下，求$yz = x^2$与$x^2 + y^2 = z^2$的所有公共点及交点数。
:::

::: exercise exr:bzt-contact {level=1}
设 $1 \le m < n$。计算 $i_0(y, y - x^n)$ 和 $i_0(y - x^m, y - x^n)$。
:::

::: exercise exr:bzt-quartics {level=1}
两条四次曲线没有公共分支。它们最少和最多可以有多少个不同的公共点？给出一个恰好有$4$个公共点的例子。
:::

::: exercise exr:bzt-veronese {level=1}
设$V \subset \mathbb{P}^5$为韦尔诺兹面，它是$\mathbb{P}^2$在次数为$2$的单项式下的像。证明$P_V(m) = (2m + 1)(m + 1)$，并求出$\deg V$。
:::

::: exercise exr:bzt-two-cusps {level=2}
计算$i_0(y^2 - x^3, y^3 - x^2)$。然后在每种特征下，找出两条射影三次曲线的所有其他公共点，并说明其个数。
:::

::: exercise exr:bzt-one-double-point {level=2}
设 $\operatorname{char} k \ne 2$，设 $F$是一条次数为 $d \ge 3$的曲线，且恰好有一个奇点 $p$。

1. 证明：若$p$是结点或尖点，则$F$不可约。
2. 举例说明：当$d = 2$时这不成立，对具有$d = 3$的双重结点也不成立。
:::

::: exercise exr:bzt-quartic-three {level=2}
1. 不使用@prop:bzt-singular-bound，证明不可约四次曲线至多有三个奇点。利用过五点的二次曲线。
2. 设 $\operatorname{char} k \ne 2$。证明 $x^2y^2 + y^2z^2 + z^2x^2$不可约，并求其奇点。
:::

::: exercise exr:bzt-tangent-conic {level=2}
1. 设$\operatorname{char} k \ne 2, 3$。证明二次曲线$yz = x^2$和三次曲线$y^3 + z^3 = 2x^3$交于三点，每点的交数都是$2$。
2. 设$F$为任意特征下的光滑三次曲线，二次曲线$Q$与$F$交于三个不同的点$p_1, p_2, p_3$，每点的交数都是$2$。$F$在$p_i$处的切线与$F$交于$p_i$和另一个点$r_i$，其中$r_i = p_i$时该点称为拐点。证明存在一条直线与$F$恰好交于$r_1, r_2, r_3$，并计重数。
:::

::: exercise exr:bzt-reducible-bound {level=2}
设$F$是次数为$d$、无重因式的曲线，$c$是其分支的个数。证明
$$ \sum_{p} \tfrac{1}{2}m_p(m_p - 1) \le \tfrac{1}{2}(d - 1)(d - 2) + c - 1 , \qquad m_p = m_p(F) . $$
哪些曲线的左边等于$\frac{1}{2}d(d - 1)$？
:::

::: exercise exr:bzt-multiplicities {level=3}
本题证明@prop:bzt-multiplicities。设$f, g \in P = k[x, y]$在原点处的重数为$m, n \ge 1$，其最低次部分为$f_m$和$g_n$。设$M = (x, y) \subset P$，$I = (f, g)$。

1. 证明这个序列是精确的，并且最后一个空间的维数至少为 $mn$。
$$ P/M^n \times P/M^m \xrightarrow{\ (a, b) \,\mapsto\, af + bg\ } P/M^{m + n} \longrightarrow P/(I + M^{m + n}) \longrightarrow 0 . $$
2. 证明第一个映射是单射当且仅当$f_m$和$g_n$没有公因式。推出：若有公切线，则$i_0(f, g) > mn$。
3. 设没有公切线。证明次数为$t \ge m + n - 1$的每个型都是$af_m + bg_n$，其中形式为$a, b$或$0$。推出：在原点处的局部环$\mathcal{O}$中，有$M^{m + n - 1}\mathcal{O} \subseteq I\mathcal{O}$，且$i_0(f, g) = mn$。
:::

::: exercise exr:bzt-residual {level=3}
两条次数为$n$的曲线$F$和$G$交于$n^2$个不同的点。其中恰有$mn$个点在一条不可约曲线$E$上，其次数为$m$，且满足$1 \le m < n$。证明其余的$n(n - m)$个点在一条次数为$n - m$的曲线上。
:::

::: exercise exr:bzt-segre {level=3}
设$\Sigma_{a, b} \subset \mathbb{P}^{(a + 1)(b + 1) - 1}$是塞格雷簇，即$\mathbb{P}^a \times \mathbb{P}^b$的像。求它的希尔伯特多项式，并证明$\deg \Sigma_{1, n} = n + 1$。$\deg \Sigma_{a, b}$是多少？
:::

::: exercise exr:bzt-flex-line {level=3}
设$p$和$q$是光滑三次曲线$F$上的两个不同的挠点，无论在何种特征下。证明过$p$和$q$的直线与$F$相交于第三个不同于$p$和$q$的点，且该点也是一个挠点。
:::

::: exercise exr:bzt-dual-degree {level=3}
设$\operatorname{char} k = 0$，并设$F$是次数为$d \ge 2$的光滑曲线。证明其对偶曲线的次数为$d(d - 1)$。*提示*：对每个$a \in \mathbb{P}^2$，过$a$的切线属于$F_a = a_0F_x + a_1F_y + a_2F_z$的零点。用@exr:tspc-biduality排除在两点处相切的直线。
:::

::: exercise exr:bzt-plucker {level=4 source=brieskornknorrer1986}
设$\operatorname{char} k = 0$，并设$F$是次数为$d \ge 2$的不可约曲线。其奇点有$\delta$个结点和$\kappa$个尖点。这些公式就是普吕克公式。

1. 证明对偶曲线的次数为$d(d - 1) - 2\delta - 3\kappa$。
2. 假设结点$p$的每条切线在$p$处的交数为$3$，且满足$F$。证明拐点的个数按@cor:bzt-flexes计数为$3d(d - 2) - 6\delta - 8\kappa$。
3. 设$C$为一个光滑四次曲线，且没有直线具有$4$阶接触。已知$C^*$的奇点中，每条在两点相切的直线对应一个结点，每条切线对应一个尖点（flex）。证明恰好有$28$条直线在两点相切。
:::

::: exercise exr:bzt-cayley-bacharach {level=4 source=eisenbudgreenharris1996}
设次数为$d, e$的曲线$F$和$G$交于恰好由$de$个不同点组成的集合$\Gamma$，并设$s = d + e - 3 \ge 0$。

1. 证明：次数为$s$的每个型若在$\Gamma$的所有点（除一点外）都取零值，则在该点也取零值。
2. 设$\Gamma = \Gamma' \cup \Gamma''$，其中两个集合不相交，且$0 \le h \le s$。证明两个数相等。第一个数：在$\Gamma'$上取零值的次数为$h$的型所成空间，模范在$\Gamma$上取零值的型，其维数。第二个数：$|\Gamma''|$减去$\Gamma''$对次数为$s - h$的型所施加的独立条件的个数。
3. 推导 @thm:bzt-cayley-bacharach。
:::

::: exercise exr:bzt-compute {level=2 compute=true}
在$\mathbb{F}_{101}$上任取许多对随机的三次曲线$y^2z + c(x, y)$，其中$c$是次数为$3$的齐次多项式，且$x^3$的系数非零。所有这些曲线在$[0 : 0 : 1]$处都有尖点，切线为$y = 0$。计算它们在该点与@alg:bzt-number的交数。会出现哪些值？哪个值出现得最多？证明你所看到的。
:::

::: exercise exr:bzt-lean {level=2 lean=true}
证明：域上两个多项式的结式等于$0$，当且仅当它们有正次数的公因式，且其中至少一个多项式不同于$0$。（在 Lean 中证明）

```lean
import Mathlib.RingTheory.Polynomial.Resultant.Basic

open Polynomial

example {k : Type*} [Field k] {f g : k[X]} (hf : f ≠ 0) :
    f.resultant g = 0 ↔ ∃ h : k[X], 0 < h.degree ∧ h ∣ f ∧ h ∣ g := by
  sorry
```
:::

## 说一说这个话题

- 向朋友解释：为什么两个圆永远不会交于四个实点？另外两个点在哪里？
- 与小组讨论：对于@sec:bzt-opening中的四条修正，你会最先放弃哪一条？如果放弃它，定理会变成什么？
- 用自己的话讲清主要思想：一个分次环如何知道所有交数之和？
- 项目：编写一个程序，画出两条随机的三次曲线，以及一条经过它们八个公共点的第三条三次曲线。观察第九个点。
