---
title: 练习
---

所有集合都是可测的，且$U \subset \mathbb{R}^n$是开集。

::: exercise exr:fper-polygon {level=1}
设$E_k$是单位圆上的正$k$边形。求$P(E_k)$及其当$k \to \infty$时的极限。为什么这个极限与圆盘的周长一致，而像素集合的极限却不一致？
:::

::: exercise exr:fper-null-set {level=1}
设$E$为平面上去掉所有有理坐标点的开单位圆盘。求$P(E)$，即$E$的拓扑边界，以及$E$的约化边界。
:::

::: exercise exr:fper-annulus {level=1}
设$E = \{ x \in \mathbb{R}^2 : 1 < |x| < 2 \}$且$P(E)$。求$\nu_E$、$P(E)$和$\mathbb{R}^n$。再给出一个边界相同的整数流，并比较它们的质量。
:::

::: exercise exr:fper-corner-density {level=1}
一个多边形在顶点$x$处的内角为$\beta \ne 180°$。求该多边形在$x$处的密度。$x$是否位于简化边界上？是否位于本质边界上？
:::

::: exercise exr:fper-complement {level=2}
证明 $P(E) = P(\mathbb{R}^n \setminus E)$ 对于每一个 $E$ 成立。设 $n \ge 2$ 和 $P(E) < \infty$。证明 $|E|$ 和 $|\mathbb{R}^n \setminus E|$ 中恰好有一个是有限的。
:::

::: exercise exr:fper-scaling {level=2}
计算$\lambda > 0$在$\lambda E = \{ \lambda x : x \in E \}$上每一点的余质量。由此得出：长度为$q$、位于$P(\lambda E) = \lambda^{n-1} P(E)$中的闭合曲线满足$P(E) / |E|^q$。一条曲线只走一次时，等式何时成立？
:::

::: exercise exr:fper-infinite {level=2}
找出一个面积有限、局部周长有限的集合$E \subset \mathbb{R}^2$，且满足$P(E) = \infty$。然后找出一个有界集合，使得对每一个$r > 0$都有$P(E; B(0, r)) = \infty$。
:::

::: exercise exr:fper-half-space {level=2}
设 $|E| < \infty$ 和 $H = \{ x : x \cdot \nu < t \}$ 对于单位向量 $\nu$ 和 $t \in \mathbb{R}$ 成立。证明 $P(E \cap H) \le P(E)$。给出一个 $|E| = \infty$ 的例子，说明该结论不成立。
:::

::: exercise exr:fper-rof {level=2}
在直线上令 $f = c \, 1_{(0, L)}$ 与 $c, L > 0$ 共线。求函数 $u \in BV(\mathbb{R})$，使得 $\int_{\mathbb{R}} (u - f)^2 \, dx + |Du|(\mathbb{R})$ 取最小值。在哪些步骤中 $f$ 等于 $u = 0$？
:::

::: exercise exr:fper-unbounded {level=2}
设$0 < a < 1$和$u(x) = \max(|x|^{-a} - 1, 0)$在$\mathbb{R}^2$上。证明$u \in BV(\mathbb{R}^2)$，并以两种方式计算$|Du|(\mathbb{R}^2)$：用梯度和用@thm:fper-coarea。$BV(\mathbb{R})$中是否存在无界函数？
:::

::: exercise exr:fper-max {level=2}
设 $u, v \in L^1_{\mathrm{loc}}(U)$。证明
$$ |D \max(u, v)|(U) + |D \min(u, v)|(U) \le |Du|(U) + |Dv|(U) . $$
举一个左边数值较小的例子。
:::

::: exercise exr:fper-graph {level=2}
设$n \ge 2$，设$D \subset \mathbb{R}^{n-1}$为开集，且$\psi \colon D \to \mathbb{R}$为利普希茨函数。设$E = \{ (x', y) : x' \in D, \ y < \psi(x') \}$。证明$P(E; D \times \mathbb{R}) = \int_D \sqrt{1 + |\nabla \psi|^2} \, dx'$，并求出$\nu_E$。计算$D = (-1, 1)$和$\psi(x) = |x|$情形下的该数值。
:::

::: exercise exr:fper-grid-directions {level=2 compute=true}
考虑问题@ex:fper-grid，取一个半平面，其边界具有斜率$\frac12$，以及斜率$\frac13$。计算$h = \frac18$、$\frac1{16}$和$\frac1{32}$在四个邻居和八个邻居情况下的最小成本。将它们与$2 \varphi_4$和$2 \varphi_8$进行比较。最小割是唯一的吗？
:::

::: exercise exr:fper-support {level=2}
求常值映射$U$对应的$E$。

1. 证明：若$E$光滑，且$E'$在每一点的秩小于$U$，则$|E \Delta E'| = 0$。
2. 设$\partial^*E$，设$U$是正规流，且设$x \in U$满足$0 < |E \cap B(x, r)| < |B(x, r)|$的利普希茨条件。证明$r > 0$。
:::

::: exercise exr:fper-convex {level=3}
设$K \subset \mathbb{R}^n$为闭合且凸集，且$|E| < \infty$。证明$P(E \cap K) \le P(E)$。推得$P(K) \le P(E)$若$K \subset E$。其中$K$也可能是开凸集。
:::

::: exercise exr:fper-half-density {level=3}
设$E$为@ex:fper-dense中的圆盘的并集，设$Z$为圆周$\partial B(q_j, 2^{-j})$的并集。证明$\mathcal{H}^1(E^{(1/2)} \setminus Z) = 0$且$0 < \mathcal{H}^1(E^{(1/2)}) \le 2\pi$。
:::

::: exercise exr:fper-lean {level=3 lean=true}
设$E$为$k$个两两不交的区间$(a_i, b_i]$的并，且设$\varphi \in C^1(\mathbb{R})$满足$|\varphi| \le 1$。证明$\big| \int_E \varphi' \, dx \big| \le 2k$。证明：对于闭包互不相交的有界区间，不存在比$2k$更小的数能对所有$\varphi$都适用。用 Lean 和 Mathlib 证明第一部分。
:::

::: exercise exr:fper-discs {level=4 source=ambrosiocasellesmasnoumorel2001}
设$D_1, D_2, \dots$为平面上的开圆盘，半径分别为$r_j$，且其闭包互不相交。设$\sum_j r_j < \infty$、$E = \bigcup_j D_j$和$Z = \bigcup_j \partial D_j$。

1. 证明$P(E) = 2\pi \sum_j r_j$，且$\partial^*E$与$Z$在$\mathcal{H}^1$意义下只相差一个零集。
2. 在单位正方形中找出这样的圆盘，使得$E$的拓扑边界具有正面积。
:::

## 讨论

1. 一张照片显示了一片湖，湖岸崎岖不平。相机像素越多，湖岸上的像素数增长得越快。这个湖的周长有限吗？照片能说明什么，又不能说明什么？
2. 三个边界$\partial^*E$、$E^{(1/2)}$和$\partial^eE$在零集意义下相同。你会针对哪个问题选用哪一个？
3. @sec:fper-existence中的存在性证明很短。这个证明需要哪些艰难的工作？它没有说明所找到的集合的哪些性质？

项目：拍一张用两种容易区分的颜色构成的照片。把一些像素设为物体、一些设为背景，并给颜色不同的相邻像素对较低的代价。用@alg:fper-min-cut把物体分割出来。然后改动代价，分别用 4 邻域和 8 邻域。轮廓在什么时候沿着网格的坐标轴走？
