---
title: 弱解与Lax-Milgram定理
---

房子的墙由砖和泡沫构成。里面温暖，外面寒冷。导热方程中含有导热系数$A(x)$，而在砖块结束处，$A$会出现跳跃。那里温度有拐角，因此方程在经典意义上无法成立。但墙是有温度的，我们希望计算这个温度。

出路在于降低对解的要求：解只需有一个弱导数，并且与每个检验函数作积分后方程成立。本章说明，这样的解很容易找到。N7中关于希尔伯特空间的一个定理，即Lax-Milgram定理，一次性给出了所有有界可测系数下的存在性。

::: figure fig:ewk-opening {fig=n11-ewk-opening width=0.95}
由两个层组成的墙，导热系数分别为 $1$ 和 $4$。（a）温度。温度是连续的，但在接合处其斜率发生跳跃。（b）导热系数 $A$，斜率的大小 $|u'|$，以及它们的乘积 $q$，该乘积在两个层中相同。
:::

我们失去的是光滑性：弱解仅被知为$H^1$中的一个元素。第4、6、7和9章逐步恢复光滑性，在对系数的条件越来越弱的情况下实现。

## 目标

学完本章后，你可以：

- 把椭圆方程写成弱形式，并读出系数发生跳跃的曲面上的条件；
- 指出右边允许的数据，并将它们写成 $f_0 - \operatorname{div} F$；
- 用Lax-Milgram定理证明存在性与唯一性，并给出估计；
- 当二次型不具备 coerciveness 时，使用 Fredholm 型替代法；
- 将狄利克雷、诺伊曼和罗宾条件置于空间中或置于形式中；
- 说说当系数收敛或振荡时，解会发生什么变化。
- 使用有限元法求解弱解，并预测误差。

## 先决条件

第一章：空间 $H^1(U)$ 和 $H_0^1(U)$（@def:esb-sobolev-space），迹（@thm:esb-trace）和分部积分（@cor:esb-green）。第二章：紧性（@thm:esm-rellich-kondrachov）和 Poincaré-Wirtinger 不等式（@thm:esm-poincare-wirtinger）。从 N7：Lax-Milgram 定理（@thm:hilb-lax-milgram）、Galerkin 方法（@prop:hilb-galerkin）和 Fredholm 选择定理（@thm:fred-alternative）。从 N9：零边界值情形的 Poincaré 不等式（@prop:psv-poincare）。

$U$是$\mathbb{R}^n$、$n \ge 1$中的一个非空开子集。我们像N9中那样写$D(u, v) = \int_U \nabla u \cdot \nabla v \, dx$，而没有下标索引的$\lVert \cdot \rVert$是$L^2(U)$的范数。对于有界$U$，令$d$为包含$U$的两个平行平面之间的距离。那么对所有$u \in H_0^1(U)$都有$\lVert u \rVert \le \frac d\pi \lVert \nabla u \rVert$，由@prop:psv-poincare可得，
$$ \lVert u \rVert_{H^1(U)}^2 \le \Big( 1 + \frac{d^2}{\pi^2} \Big) \lVert \nabla u \rVert^2 \qquad \text{for } u \in H_0^1(U) . $$ {#eq:ewk-poincare}
