---
title: 练习
---

::: exercise exr:pvar-hyperbola-infinity {level=1}
求双曲线 $x^2 - y^2 = 1$ 在 $k$ 上的无穷远点。在特征 $2$ 下有多少个？
:::

::: exercise exr:pvar-parabola-tangent {level=1}
写出$y = x^2$在$\mathbb{P}^2$中的射影闭包，并找出该闭包与无穷远直线的全部公共点。证明在$y \ne 0$这一块中，无穷远直线是曲线在其无穷远点处的切线。
:::

::: exercise exr:pvar-space-f3 {level=1}
$\mathbb{P}^3(\mathbb{F}_3)$有多少个点？其中有多少个点在给定平面上？有多少条直线经过一个给定点？
:::

::: exercise exr:pvar-rank-xyz {level=1}
求$xy + yz + zx$在$\mathbb{C}$上的秩。这个形式是两个线性形式的乘积吗？
:::

::: exercise exr:pvar-homogeneous-ideal {level=2}
证明：$S = k[x_0, \dots, x_n]$的理想$J$是齐次理想当且仅当它由齐次多项式生成。再判断当$\operatorname{char} k \ne 2$时和当$\operatorname{char} k = 2$时，$(x + y^2, \, x - y^2)$是否为齐次理想。
:::

::: exercise exr:pvar-ideal-homogeneous {level=2}
1. 设$K$为无限域，$X \subseteq \mathbb{P}^n(K)$。证明：在$X$的所有点对应的坐标向量处都为零的多项式所构成的理想$I(X)$是齐次理想。
2. 令$K = \mathbb{F}_2$和$X = \{ [1 : 0] \}$代入$\mathbb{P}^1(\mathbb{F}_2)$。证明$I(X)$不是齐次的。
:::

::: exercise exr:pvar-linear {level=2}
证明@prop:pvar-linear的第2部分。直线经过$L$和$M$中的哪些点？
:::

::: exercise exr:pvar-irreducible-cone {level=2}
设$X$是非空射影簇。证明下列条件等价：$X$不可约，仿射锥$C(X)$不可约，且$I(X)$是素理想。
:::

::: exercise exr:pvar-closure-irreducible {level=2}
1. 证明：不可约仿射簇的射影闭包不可约。
2. 设$X \subseteq \mathbb{A}^n$为一个仿射簇，其不可约成分是$X_1, \dots, X_r$。证明$\overline{X}$的不可约成分是$\overline{X_1}, \dots, \overline{X_r}$，且其中任何一个都不包含于$H_\infty$。
:::

::: exercise exr:pvar-cubic-ideal {level=3}
设$C$为扭曲三次曲线，设$Q_1, Q_2, Q_3$为@eq:pvar-three-quadrics中的形式。

1. 证明：模$(Q_1, Q_2, Q_3)$时，每个单项式都等于一个形如$x_0^ax_3^b$、$x_0^ax_1x_3^b$或$x_0^ax_2x_3^b$的单项式。
2. 证明 $I(C) = (Q_1, Q_2, Q_3)$。
3. 证明$I(C)$是素理想。
:::

::: exercise exr:pvar-frames {level=3}
1. 设$p_0, \dots, p_{n + 1}$为$\mathbb{P}^n$中处于一般线性位置的$n + 2$个点。证明：固定每个$p_i$不变的射影映射是恒等映射。由此得出@prop:pvar-frames的映射是唯一的。
2. 数出$\mathbb{P}^2(\mathbb{F}_q)$中四个点构成、且无三点共线的点组。用第1部分求$\mathrm{PGL}_3(\mathbb{F}_q)$的元素个数。
:::

::: exercise exr:pvar-char-two {level=3}
设$\operatorname{char} k = 2$，设$X$为$\mathbb{P}^2$中的圆锥曲线$x^2 + yz = 0$。

1. 证明每条通过$p = [1 : 0 : 0]$的直线恰好与$X$相交于一个点。
2. 证明：若$\operatorname{char} k \ne 2$，则秩为$3$的二次曲线都不会有平面中的点$p$具有这一性质。
:::

::: exercise exr:pvar-transversals {level=3}
设$L_1, L_2, L_3$为$\mathbb{P}^3$中的三条直线，其中任意两条异面。证明：与这三条直线都相交的直线两两异面；对$L_1$的每个点，这样的直线中恰有一条经过它；当$\operatorname{char} k \ne 2$时，这些直线的并集是一个秩为$4$的二次曲面。
:::

::: exercise exr:pvar-four-points {level=3}
设$X$是$\mathbb{P}^2$中的点集，且其中无三点共线。证明$I(X)$可由两个次数为$2$的形状生成。
:::

::: exercise exr:pvar-pappus {level=4 source=hartshorne1967}
设$D$为一个*除环*：它是一个满足$1 \ne 0$、且每个非零元素都有逆元的环，但不假设$ab = ba$。平面$\mathbb{P}^2(D)$的点和直线是$D^3$中维数分别为$1$和$2$的左子空间。*帕普斯定理*是这样一个命题：若$A_1, A_2, A_3$是直线$\ell$上互不相同的点，$B_1, B_2, B_3$是另一条直线$m$上互不相同的点，且都与$\ell \cap m$不同，则以下三点
$$ A_1B_2 \cap A_2B_1 , \qquad A_2B_3 \cap A_3B_2 , \qquad A_1B_3 \cap A_3B_1 $$
共线。证明：帕普斯定理在$\mathbb{P}^2(D)$中成立当且仅当$D$可交换。可以使用：直线和点$\mathbb{P}^2(D)$满足维数公式，且可逆矩阵按$v \mapsto vM$作用于行向量。
:::

::: exercise exr:pvar-rational-normal-curve {level=4 source=harris1992}
设$n \ge 2$。将$\mathbb{P}^n$中的有理正规曲线定义为$[s : t] \mapsto [F_0(s, t) : \dots : F_n(s, t)]$的像，其中$F_0, \dots, F_n$是$n$次形式在$s$中的一组基，而$t$。对于$n = 2$和$n = 3$，这些曲线分别对应秩为$3$的二次曲线（当$\operatorname{char} k \ne 2$时）和扭曲三次曲线。证明：过$n + 3$个处于一般线性位置的$\mathbb{P}^n$中点的有理正规曲线恰好只有一条。
:::

::: exercise exr:pvar-conics-f5 {level=2 compute=true}
编写一个程序，遍历$\mathbb{F}_5$上所有圆锥曲线，也就是遍历$\mathbb{P}^5(\mathbb{F}_5)$中的全部点，并按秩和点的个数将它们排序，然后手动推导秩为$1$和秩为$2$的圆锥曲线的个数，并进行比较。
:::

::: exercise exr:pvar-homogenize-product {level=2 lean=true}
1. 证明@lem:pvar-homogenization的第3部分：对于$k[x_1, \dots, x_n]$中的非零$f$和$g$，有$(fg)^{\mathrm{h}} = f^{\mathrm{h}}g^{\mathrm{h}}$。
2. 对于单变量，Mathlib 中的`Polynomial.homogenize`接受一个多项式和次数，并给出一个二元齐次形式。在 Lean 中证明这条规则，包括零多项式的情形。

```lean
import Mathlib

open Polynomial

example {k : Type*} [Field k] (f g : k[X]) :
    (f * g).homogenize (f * g).natDegree =
      f.homogenize f.natDegree * g.homogenize g.natDegree := by
  sorry
```
:::

## 谈谈它

- 向一位朋友解释：两条平行线在射影平面中如何相交。
- 讨论：在$\mathbb{P}^2$中，椭圆、抛物线和双曲线本质上都是同一条二次曲线，这一点在坐标变换下意义下成立。在这一统一视角下，什么被舍弃了，又获得了什么？
- 讲解核心思想：为什么我们需要齐次方程？
- 项目：在$\mathbb{P}^2$的三个仿射坐标图中绘制一条三次曲线，并让另一位读者找出属于同一组的点。
