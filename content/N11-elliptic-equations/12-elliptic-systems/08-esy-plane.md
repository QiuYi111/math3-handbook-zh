---
title: 二维情形与到球面的映射
---

## 平面中没有奇点集

::: corollary cor:esy-plane (平面上的系统)
设$n = 2$，并设$U \subset \mathbb{R}^2$为开集。
1. 设$A$在$U$上可测，满足Legendre条件，常数为$a_0$、$a_1$；设$u \in H^1(U; \mathbb{R}^N)$是$\operatorname{div}(A \nabla u) = 0$的弱解。则$u$在$U$的紧子集上Hölder连续，指数为$1 - \frac2p$，其中$p > 2$是@lem:esy-meyers中的常数。它只依赖于$N$、$a_0$和$a_1$。
2. 当$n = 2$时，@thm:esy-partial中的奇点集为空集。
:::

::: proof
*第一部分.* 由@lem:esy-meyers$\nabla u \in L^p$在球$B_{R/2}(x_0)$上成立，若$B_R(x_0) \subset U$。现在对$p > n = 2$使用@thm:esm-embedding。

*第二部分.* 对于$n = 2$我们有$E(x, r) = \int_{B_r(x)} |\nabla u|^2 \, dy$，且在每一点处当$r \to 0$趋于时，它趋近于$0$。
:::

因此，在平面上，方程的耦合不会带来不利影响。在第一部分中，系数可以任意，因此它们也可以取为$A(x, u(x))$，其中函数$A(x, z)$只需有界。在高维情形下，由@lem:ecz-gehring带来的增益太小，达不到$p > n$。

## 映射到球面上

刺猬还有第二种身份。在液晶中，细长分子在物体的每一点$x$处都指向某个方向$u(x)$。在最简单的模型中，能量是$\int_U |\nabla u|^2 \, dx$，与调和函数的情形相同。但这些值被限制在单位球面上：$|u(x)| = 1$。

求方程时，取$\varphi \in C_c^\infty(U; \mathbb{R}^N)$，并将$u$与$u_t = \frac{u + t\varphi}{|u + t\varphi|}$进行比较。若能量在$t = 0$处的导数对所有$\varphi$都等于$0$，则$u$是映射到球面上的弱调和映射，且
$$ \int_U \nabla u : \nabla \varphi \, dx = \int_U |\nabla u|^2 \, u \cdot \varphi \, dx , \qquad \text{in short} \quad -\Delta u = |\nabla u|^2 \, u , \quad |u| = 1 . $$ {#eq:esy-harmonic-map}
@exr:esy-harmonic-map推出这个方程，并证明$\frac{x}{|x|}$在$\mathbb{R}^3$的球上满足它。

右边关于$\nabla u$是二次的，而当$u \in H^1$时，它只属于$L^1$。因此@thm:esy-partial在这里不起作用。事实上，对所有弱解并不存在这样的定理：Rivière 找到了从$\mathbb{R}^3$的球到球面的弱调和映射，它在每一点都不连续@riviere1995。定理需要的不只是方程。下一个定理针对能量最小的映射。

::: remark rem:esy-schoen-uhlenbeck (Schoen–Uhlenbeck 定理)
设$u \in H^1(U; \mathbb{R}^N)$，$|u| = 1$，且$\int_U |\nabla u|^2 \, dx \le \int_U |\nabla v|^2 \, dx$对所有满足$|v| = 1$、并在$U$的一个紧子集之外有$v = u$的$v \in H^1(U; \mathbb{R}^N)$成立。则$u$在一个闭集$S$之外是光滑的，该闭集的Hausdorff维数至多为$n - 3$。当$n = 3$时，$S$中的点是孤立的；当$n = 2$时，该集合为空。Schoen 和 Uhlenbeck 于1982年对一般紧致目标流形证明了这一点@schoenuhlenbeck1982。
:::

第一步与@lem:esy-small-energy相同：小尺度能量意味着正则性。维数上减少1来自极小映射的一个公式。由@eq:esy-scaled-energy中的$E(x, r)$，函数$r \mapsto E(x, r)$是*递增*的。因此密度在每一点都有极限；若在奇点附近放大$u$，就得到一个沿射线为常数的映射。这样的映射可以低一维来研究，由此得到数$3$。

这个数是可能的最好界。Brezis、Coron 和 Lieb 证明了，在所有从$\mathbb{R}^3$的球到单位球面、且边界值为$x$的映射中，$\frac{x}{|x|}$的能量最小@breziscoronlieb1986。Lin 给出了一个简短证明@lin1987。必须在边界处向外指的晶体无法避开奇点，其能量最低的状态就是刺猬。当$n > 3$时，映射$\frac{(x_1, x_2, x_3)}{|(x_1, x_2, x_3)|}$在一个维数为$n - 3$的集合上是奇异的。@fig:esy-dimensions比较了这两个定理。

::: figure fig:esy-dimensions {fig=n11-esy-dimensions width=0.8}
对$n = 2, \dots, 7$，奇点集维数的界。空心点位于$n - 2$：对于如@thm:esy-partial的方程组，测度$\mathcal{H}^{n-2}(S)$为$0$。实心点位于$n - 3$：对于到球面、能量最小的映射，维数至多为$n - 3$，并且有例子达到这个界。当$n = 2$时，两种情形都没有奇点。
:::

::: check chk:esy-plane
1. 对$n = 2$，De Giorgi 方程组的指数是多少？与@cor:esy-plane的第1部分比较。
2. 设$u = (\cos v, \sin v)$，其中$v$是实值函数。证明：对$u$而言，@eq:esy-harmonic-map意味着$\Delta v = 0$。
3. $E(0, r)$ 在 De Giorgi 的场中是递增的吗？这是否与调和映射的公式相矛盾？
:::
