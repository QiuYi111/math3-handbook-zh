---
title: 练习
---

始终设$n \ge 2$，并且“极小化子”指周长极小化子。

::: exercise exr:mnsr-right-angle {level=1}
在$90°$的角处等距切一刀，去掉一个面积为$a$的三角形。这节省了多少长度？
:::

::: exercise exr:mnsr-half-space {level=1}
用常向量场 $X = \nu$ 证明半空间 $H = \{ y \cdot \nu < 0 \}$ 是 $\mathbb{R}^n$ 中的极小化子。
:::

::: exercise exr:mnsr-complement {level=1}
证明：$U$ 中极小化子的补集是 $U$ 中的极小化子。两个极小化子的交集也是极小化子吗？
:::

::: exercise exr:mnsr-saddle {level=1}
求函数$x_1^2 - x_2^2$在圆盘$\{ |x| < \rho \}$上的图像面积，并求当$\rho \to 0$时到$\pi\rho^2$之后第一项的展开。
:::

::: exercise exr:mnsr-two-planes {level=2}
设 $E = \{ 0 < x_n < d \} \subset \mathbb{R}^n$。去掉圆柱 $\{ |z| < R \} \times [0, d]$。当比值 $R / d$ 为何值时，周长会减少？
:::

::: exercise exr:mnsr-upper-bound {level=2}
设$E$是$U$中的极小化子，且$\overline{B}(x, r) \subset U$。证明$P(E; B(x, r)) \le \frac12 n \omega_n r^{n-1}$。将$n = 2$时的界与半空间比较。
:::

::: exercise exr:mnsr-infinite-volume {level=2}
设$E$是$\mathbb{R}^n$中的极小化子，且$|E| > 0$。证明$|E| = \infty$。
:::

::: exercise exr:mnsr-revolution {level=2}
设$\rho > 0$是区间上的$C^2$类函数。旋转曲面$\{ x_1^2 + x_2^2 = \rho(x_3)^2 \}$的面积为$2\pi \int \rho \sqrt{1 + \rho'^2} \, ds$。

1. 假设对$\rho$的所有紧支集变分，面积（此处原文为“该区域”，有误）的导数为$0$。证明$\rho \rho'' = 1 + \rho'^2$，且解为$\rho(s) = a \cosh \frac{s - b}{a}$，其中$a > 0$。
2. 设$E$为曲面$\rho(s) = \cosh s$内部的集合，$s \in \mathbb{R}$。$E$在$\mathbb{R}^3$中是极小化子吗？
:::

::: exercise exr:mnsr-arc {level=2}
设 $0 < \theta \le 2\pi$。

1. 对于哪些$\lambda$，$(0, \theta)$上满足$g(0) = g(\theta) = 0$的方程$-g'' = \lambda g$有解$g > 0$？
2. 设$u(r, \varphi) = r^\alpha g(\varphi)$在角度为$\theta$的扇形内调和且为正，并在两条射线上取值为$0$。求$\alpha$。对哪些$\theta$，$u$是次数为$1$的齐次函数？
:::

::: exercise exr:mnsr-plane {level=2}
设$E$是$\mathbb{R}^2$中的极小化子，且$\partial E \ne \emptyset$。不用缩放极限证明$E$是半平面。利用@cor:mnsr-low的第1部分和@ex:mnsr-strip。
:::

::: exercise exr:mnsr-difference {level=2}
设$u, v \in C^2(D)$解极小曲面方程，并设$w = v - u$。求对称正定矩阵$A(z)$，使得$\operatorname{div}(A \nabla w) = 0$。
:::

::: exercise exr:mnsr-limit {level=2}
设 $R_j \to \infty$，并设 $E_j$ 是 $B(0, R_j)$ 中的极小化子，满足 $0 \in \partial E_j$。

1. 证明有一个子列收敛到$\mathbb{R}^n$中的极小化子$E$，且$E$和它的补集都有无限体积。
2. 求边界光滑的集合$E_j$，满足$0 \in \partial E_j$和$P(E_j) \to 0$，且$|E| = 0$。
:::

::: exercise exr:mnsr-ball-almost {level=2}
设 $B = B(0, \rho)$。证明 $B$ 在 $\mathbb{R}^n$ 中不是极小化子，而是几乎极小化子，满足 $\Lambda = \frac n\rho$ 和 $r_0 = \infty$。证明不存在更小的 $\Lambda$ 适用于 $r_0 = \infty$。对 $|y| \le \rho$ 用场 $X(y) = \frac y\rho$，对 $|y| > \rho$ 用 $X(y) = \frac{y}{|y|}$。
:::

::: exercise exr:mnsr-scherk-newton {level=2 compute=true}
对 $[-L, L]^2$ 上的 Scherk 曲面运行 @alg:mnsr-newton，取 $L = 1.3$ 和 $L = 1.5$，每边分别用 $8$、$16$ 和 $32$ 步。将误差与 $L = 1$ 的误差比较，并解释差异。
:::

::: exercise exr:mnsr-monotone {level=3}
设$E$是$\mathbb{R}^n$中的一个极小化子，且$0 \in \partial E$；设$\partial E \setminus \{ 0 \}$光滑。设$p(r) = P(E; B(0, r))$。将$E$在$B(0, r)$中的值与$E \cap \partial B(0, r)$上的锥比较。证明对几乎所有$r$，$p(r) \le \frac{r}{n-1} p'(r)$成立，且$r^{1-n} p(r)$不减小。
:::

::: exercise exr:mnsr-density-gap {level=3}
证明存在一个仅依赖于$n$的$\varepsilon > 0$，使得$\Theta(E, x) \ge 1 + \varepsilon$对$\mathbb{R}^n$的任一开子集中的每个极小化子$E$和每个$x \in \operatorname{sing}(E)$都成立。
:::

::: exercise exr:mnsr-lean {level=3 lean=true}
设 $a, b > 0$ 和 $c > -1$。在 Lean 中证明 $\sqrt{a^2 + b^2 - 2abc} < a + b$。这对穿过角的切割说明了什么？
:::

::: exercise exr:mnsr-plane-of-singular-points {level=4}
设$N \ge 3$如@thm:mnsr-dimension-reduction所述，且设$C$为$\mathbb{R}^N$中的奇异最小化锥。设$E = C \times \mathbb{R}^2 \subset \mathbb{R}^{N+2}$。

1. 求 $\operatorname{sing}(E)$ 和 $\mathcal{H}^2\big( \operatorname{sing}(E) \cap \overline{B}(0, 1) \big)$。定理的界能达到吗？
2. 求 $E$ 在所有满足 $q \in \mathbb{R}^2$ 的点 $(0, q)$ 处，以及在满足 $y \in \partial C$ 和 $y \ne 0$ 的点 $(y, q)$ 处的所有爆破锥。
3. 现在设$K$是$\mathbb{R}^{N+2}$中任一缩小锥（slight: 极小锥），且$\mathcal{H}^2(\operatorname{sing}(K)) > 0$。证明再爆破两次，就能从$K$得到一个锥$C' \times \mathbb{R}^2$，它具有$\mathbb{R}^N$中的奇异极小锥$C'$。
4. 如果你只知道$\operatorname{sing}(K) \ne \emptyset$，你对第3部分的证明在哪里失效？
:::

## 讨论

1. 稳定曲面处于平衡状态，而极小化子面积最小。本章哪些步骤需要第二个性质？
2. 数$\varepsilon(n)$来自反证法。你能用@thm:mnsr-epsilon检验给定曲面是否光滑吗？
3. 为什么$\mathbb{R}^3$中关于锥的一个事实能说明$\mathbb{R}^{100}$中奇异集的情况？

项目：在方格纸上画一个多边形，其顶点是盘中数据的格点。用第六章的最小切割方法分别找出四邻居和八邻居的最小成本集合，再把它们的顶点与@sec:mnsr-computing比较。
