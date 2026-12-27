---
title: CAT(0)群
---

::: definition def:catz-group (CAT(0)群)
一个群$G$是**CAT(0)群**，当且仅当它在某个CAT(0)空间上实现几何作用。
:::

由@lem:catz-proper和@thm:qiso-svarc-milnor可知，这样的群是有限生成的。它只有有限多个有限子群的共轭类（@cor:catz-finite-subgroups），并且对子群$\mathbb{Z}^n$，空间中含有一个平坦部分$E^n$（@cor:catz-flat-planes）。若$G$在$X$上几何作用，且$H$在$Y$上几何作用，则$G \times H$在$X \times Y$上几何作用。所以$G \times H$也是CAT(0)群，$G$的每个有限指数子群也是CAT(0)群。

这个性质不是拟等距不变量。亏格为$g \geq 2$的闭曲面的单位切丛的基本群拟等距于$\pi_1(M_g) \times \mathbb{Z}$，而后者是CAT(0)群。但它本身不是CAT(0)群[@bridsonhaefliger1999，第III.$\Gamma$.4节]。每个双曲群都是CAT(0)群吗？这个问题长期悬而未决。OpenAI 2026年9月的一篇预印本声称答案是否定的[@openai2026f]。该文未经同行评审，我们也没有核查其证明。

## 障碍

::: corollary cor:catz-undistorted (无穷阶元素不会被扭曲)
设$G$是一个CAT(0)群，具有有限生成集$S$，且$g \in G$的阶无限。则存在$\epsilon > 0$使得
$$ |g^n|_S \geq \epsilon |n| \qquad \text{for all } n \in \mathbb{Z} . $$
:::

::: proof
让$G$在 CAT(0) 空间$X$上几何地作用，取$x \in X$，并令$\lambda$是数$d(x, sx)$（$s \in S$）中的最大值。若$h = s_1 \cdots s_k$且$s_i \in S^{\pm1}$，则点$x, s_1x, s_1s_2x, \dots, hx$之间相邻两点的距离至多为$\lambda$，所以$d(x, hx) \leq \lambda|h|_S$。由@prop:catz-axis得到$\lambda|g^n|_S \geq d(x, g^nx) \geq \ell(g^n) = |n|\,\ell(g)$。这里由@prop:catz-geometric得$\ell(g) > 0$，所以同样有$\lambda > 0$。取$\epsilon = \frac{\ell(g)}{\lambda}$。
:::

::: proposition prop:catz-not-groups (两个不属于的群)
neither 兰兰群 $H$ nor $BS(1, 2)$ 均不与某个 CAT(0) 群的子群同构。
:::

::: proof
设$G$是CAT(0)群，具有有限生成集$S$。

*Heisenberg群。* 假设$H \subseteq G$。设$C$是$H$的生成元$x, y$在$G$中的最大字长。中心元素$z = [x, y]$有无穷阶，且$z^{n^2}$是至多$4n$个因子$x^{\pm1}, y^{\pm1}$的乘积（@prop:wmet-heisenberg-centre）。所以$|z^{n^2}|_S \leq 4Cn$。由@cor:catz-undistorted，它至少为$\epsilon n^2$。当$n > \frac{4C}{\epsilon}$时，这是错误的。

*群$BS(1, 2)$。* 假设$a, t \in G$满足$tat^{-1} = a^2$。由@eq:catz-conjugate和@prop:catz-axis得$\ell(a) = \ell(tat^{-1}) = \ell(a^2) = 2\ell(a)$。所以$\ell(a) = 0$，且由@prop:catz-geometric知$a$是有限阶的。但在$BS(1, 2)$中，元素$a$有无穷阶（@prop:wmet-bs-normal）。
:::

第二个论证对每个满足$|p| \neq |q|$的关系$ta^pt^{-1} = a^q$都成立。由@cor:catz-undistorted，CAT(0) 群没有扭曲的循环子群（@def:wmet-distortion）。

平坦平面给出另一个障碍，它不需要扭曲。

::: example ex:catz-gersten (自由群的自同构)
设$F$关于$a, b, c$自由。设$\varphi$是满足$\varphi(a) = a$、$\varphi(b) = ba$和$\varphi(c) = ca^2$的自同构，并设$\Gamma = F \rtimes \mathbb{Z}$，其中$\mathbb{Z}$的生成元$t$通过$\varphi$作用。由$tbt^{-1} = ba$和$tct^{-1} = ca^2$得到
$$ b^{-1}tb = at , \qquad c^{-1}tc = a^2t . $$
假设$\Gamma$是 CAT(0) 群的子群。则@thm:catz-flat-torus适用于$\langle a, t \rangle \cong \mathbb{Z}^2$。设$u = \tau(t)$和$v = \tau(a) \neq 0$是$\mathbb{R}^2$中的平移向量。元素$t, at, a^2t$彼此共轭，因此三个向量$u$、$u + v$、$u + 2v$长度相同。但一条直线和一个圆至多有两个公共点。所以$\Gamma$不是 CAT(0) 群的子群。

由$F$的元素作共轭以及$\varphi$的幂，在$\operatorname{Aut}(F_3)$中生成$\Gamma$的一个副本：当$k \neq 0$时，幂$\varphi^k$都不是共轭，因为它固定$a$，并把$b$映到$ba^k$。当$n \geq 3$时，群$\operatorname{Aut}(F_n)$包含$\operatorname{Aut}(F_3)$，所以它不是 CAT(0) 群。这是 Gersten [@gersten1994] 的定理。
:::

## 一张表格

| 群 | 是 CAT(0) 群吗？ | 原因 |
|---|---|---|
| 有限群 | 是 | 一个点 |
| $\mathbb{Z}^n$ | 是 | $E^n$ |
| 自由群$F_n$，$n \geq 1$ | 是 | Cayley 图的树 |
| $\pi_1(M_g)$，$g \geq 2$ | 是 | $\mathbb{H}^2$（@thm:qiso-octagon） |
| $F_2 \times F_2$ | 是 | 两棵树的乘积（@exr:catz-two-trees） |
| 辫群$B_3$ | 是 | 一棵树乘以一条直线（@exr:catz-braids） |
| 辫群$B_n$，$n \leq 7$ | 是 | [@haettelkielakschwer2016；@jeong2023] |
| $H$, $BS(1, 2)$ | 否 | @prop:catz-not-groups |
| $SL(n, \mathbb{Z})$, $n \geq 3$ | 否 | 包含 $H$ |
| $\operatorname{Aut}(F_2)$ | 是 | [@piggottruanewalsh2010] |
| $\operatorname{Aut}(F_n)$, $n \geq 3$ | 否 | @ex:catz-gersten |
| 亏格为$g \geq 3$的闭曲面的映射类群 | 否 | [@kapovichleeb1996；@bridsonhaefliger1999，定理 II.7.26] |

::: check chk:catz-groups
1. 设$G$是 CAT(0) 群，$g \in G$有无穷阶。$g$能与$g^{-1}$共轭吗？能与$g^3$共轭吗？
2. 为什么@ex:catz-gersten中的群$\Gamma$不是双曲的？
:::
