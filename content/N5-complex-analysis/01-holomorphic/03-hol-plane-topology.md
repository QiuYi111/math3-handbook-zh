---
title: 平面作为度量空间
---

模给出$\mathbb{C}$上的距离$d(z, w) = |z - w|$。对$z = a + bi$和$w = c + di$，这就是$\sqrt{(a - c)^2 + (b - d)^2}$，即$\mathbb{R}^2$中的欧氏距离。因此，带有这个距离的$\mathbb{C}$就是 N3 中的度量空间$\mathbb{R}^2$，N3 中关于$\mathbb{R}^2$的每个结论对$\mathbb{C}$也都成立。本节确定记号，并给本书函数所在的集合命名。

## 圆盘、开集与紧集

以$a$为圆心、$r > 0$为半径的开圆盘是$D(a, r) = \{ z : |z - a| < r \}$，即 N3 中的度量开球（@def:ms-ball）。闭圆盘是$\bar D(a, r) = \{ z : |z - a| \le r \}$，圆周$C(a, r) = \{ z : |z - a| = r \}$是它的边界。用$\mathbb{D} = D(0, 1)$表示单位圆盘。集合$U \subseteq \mathbb{C}$是开集，当它的每个点都是$U$内某个圆盘的圆心时（@def:mtop-open-set）。空间$\mathbb{C}$是完备的（@prop:cmpl-rm-complete）；由 Heine-Borel 定理（@thm:cpt-heine-borel），它的紧集正是它的闭有界集。

复数列和复数级数不需要新的理论。当且仅当$a_n \to a$且$b_n \to b$时，数列$z_n = a_n + i b_n$收敛于$z = a + ib$，因为
$$ \max(|a_n - a|, |b_n - b|) \le |z_n - z| \le |a_n - a| + |b_n - b| . $$
当部分和收敛时，级数$\sum z_n$收敛。由于$\mathbb{C}$是完备的，绝对收敛推出收敛。N1 的证明可以逐字照搬：绝对收敛级数可以重排，也可以按柯西乘积相乘（@thm:cauchy-product）。由 N1 的证明，当$|z| < 1$时，几何级数$\sum_{n \ge 0} z^n$绝对收敛于$1/(1 - z)$。

## 区域

复分析研究的是开集上的函数，而大多数定理要求开集是连成一片的。

::: definition def:hol-region (区域)
**区域**是非空的开连通集$U \subseteq \mathbb{C}$。
:::

::: lean def:hol-region
:::

平面、圆盘$\mathbb{D}$、半平面$\operatorname{Re} z > 0$、圆环$1 < |z| < 2$和带缝平面$\mathbb{C} \setminus (-\infty, 0]$都是区域。集合$\{ z : |z| \neq 1 \}$是开集，但不是区域：开集$\mathbb{D}$和$\{|z| > 1\}$把它分开了。许多书把区域称为 domain。在区域中，我们可以沿线段从任意一点走到任意一点。

::: proposition prop:hol-region-polygonal (区域可由折线道路连通)
区域 $U$ 中任意两点之间，可由 $U$ 中的一条折线连接。该折线的线段可取平行于坐标轴。
:::

::: proof
第一个结论就是把 @thm:mcon-open-path-connected 用在 $\mathbb{R}^2$ 上。固定一点 $p \in U$。所有能在 $U$ 内用折线路径与该点相连的点构成集合 $W$。前述证明说明，这个集合在 $U$ 中既开又闭。原因是，任一圆盘 $D(q, r) \subseteq U$ 只要有一点属于 $W$，整个圆盘就都属于它。如果要求每条线段都平行于坐标轴，证明仍然成立。对圆盘中任意两点 $z, z'$，先从 $z$ 走到 $\operatorname{Re} z' + i \operatorname{Im} z$，再从那里走到 $z'$，这两段都在圆盘内。
:::

::: lean prop:hol-region-polygonal
:::

::: example ex:hol-not-region (不是区域的开集)
集合$U = \{ z : \operatorname{Re} z \neq 0 \}$是开集，右半平面上的函数$f = 1$和左半平面上的函数$f = -1$处处可导，导数为$0$，但该函数不是常数。这就是为什么@sec:hol-holomorphic中关于常函数的结论都要求定义域是区域。
:::

::: check chk:hol-plane-topology
1. 下列哪些集合是区域：$\{ z : 0 < |z| < 1 \}$，$\{ z : |\operatorname{Re} z| < 1 \}$，$\{ z : \operatorname{Re} z \cdot \operatorname{Im} z > 0 \}$，$\mathbb{C} \setminus \mathbb{Z}$？
2. 级数$\sum_{n \ge 1} i^n / n$是否收敛？是否绝对收敛？
3. 证明$z_n \to z$可推出$|z_n| \to |z|$和$\bar z_n \to \bar z$。
:::
