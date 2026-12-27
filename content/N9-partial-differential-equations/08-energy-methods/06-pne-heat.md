---
title: 热量失去能量
---

对热方程，我们用$\frac12 \int u^2 \, dx$。它不是热含量，热含量是$\int u \, dx$。借助庞加莱不等式，它可以给出衰减速度。

::: proposition prop:pne-heat-decay (衰减与光滑化) {lean="none: needs the energy identity for the heat equation on a bounded domain with the Poincare inequality, which Mathlib does not have"}
设$U$有界，边界光滑，$\lambda_1$是它的第一狄利克雷特征值。设$u$在$\bar U \times [0, T]$上连续，在$\bar U \times (0, T]$上是$C^2$类，且在$U \times (0, T]$中满足$u_t = \Delta u$，在$\partial U \times [0, T]$上$u = 0$，在$t = 0$时$u = g$成立。那么对$0 < t \le T$，
$$ \lVert u(\cdot, t) \rVert \le e^{-\lambda_1 t} \lVert g \rVert , \qquad \int_U |\nabla u(x, t)|^2 \, dx \le \frac{\lVert g \rVert^2}{2t} . $$ {#eq:pne-heat-bounds}
:::

所以$\lVert u \rVert^2$至少以速率$2\lambda_1$衰减。特别地，由$g = 0$可得$u = 0$：这类方程的两个解，若源项、边界值和初始条件相同，则两解相等。最大值原理能对更多函数（@cor:pht-uniqueness-bounded）证明这一结论，但无法说明衰减速率或梯度。@exr:pne-heat-decay要求给出证明，思路如下。设$y(t) = \lVert u(\cdot, t) \rVert^2$和$D(t) = D(u(\cdot, t))$。由@eq:pne-heat-energy及最优形式的庞加莱不等式$D(v) \ge \lambda_1 \lVert v \rVert^2$（@thm:psv-eigenfunctions），对$t > 0$有$y' = -2D \le -2\lambda_1 y$。在$t = 0$处导数不一定存在，因为$g$可能只是连续函数。因此在$[\varepsilon, t]$上进行计算，再令$\varepsilon \to 0$，这只需$y$连续。对于第二个界，@eq:pne-by-ut表明$D$不会增大，且
$$ y(\varepsilon) - y(t) = 2 \int_\varepsilon^t D(s) \, ds \ge 2 (t - \varepsilon) D(t) . $$ {#eq:pne-heat-balance}

第二个界的右端不含$g$的导数。初始能量较粗糙（$\lVert g \rVert^2$）的解，在之后的每个时刻，其梯度都属于$L^2(U)$，该界说明它最大能是多少。用特征函数级数（@prop:psv-heat-general）时，常数$\frac{1}{2et}$更好。用能量法证明会损失因子$e$，但它不需要特征函数。

::: example ex:pne-rod (长度为 1 的杆)
对于$U = (0, 1)$有$\lambda_1 = \pi^2$，所以$\lVert u \rVert^2$以速率$2\pi^2 = 19.74$衰减。取$g(x) = 4x(1 - x)$如@ex:psv-ice所示。于是$\lVert g \rVert^2 = 16 \int_0^1 x^2 (1 - x)^2 \, dx = \frac{8}{15}$。在$t = 0.1$处，两个界分别是$\lVert u \rVert^2 \le \frac{8}{15} e^{-0.2\pi^2} = 0.0741$和$\int_0^1 u_x^2 \, dx \le \frac{8}{15} \cdot 5 = 2.67$。在级数中只有第一项起作用：$\lVert u \rVert^2 = \frac12 \big( \frac{32}{\pi^3} \big)^2 e^{-0.2\pi^2} = 0.0740$，且$\int_0^1 u_x^2 \, dx = \pi^2 \cdot 0.0740 = 0.730$。第一个界几乎是精确的，因为$g$几乎是$\sin \pi x$的倍数。第二个界偏大，有因子$3.7$的余量。
:::

当侧壁绝热时，即$\partial_\nu u = 0$，$u$的平均值保持不变。所以只有在这个平均值为$0$时，能量才会衰减到$0$（@exr:pne-insulated）。

::: check chk:pne-heat
1. 边长$a$的立方体，其表面温度为$0$。$\lVert u \rVert^2$的衰减速率是多少？如果$a$加倍，它会怎样变化？
2. 设$u_t = \Delta u + 3u$在$U$上成立，且在$\partial U$上$u = 0$。能量法能证明对哪些$\lambda_1$有$u \to 0$在$L^2(U)$中成立？
3. 在@eq:pne-heat-balance中，哪里用到了$D$不增大这一点？
:::
