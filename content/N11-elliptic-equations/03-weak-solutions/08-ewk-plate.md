---
title: 一块固支板
---

## 一个四阶方程

该方法的适用范围不取决于方程的阶数。在区域$U \subset \mathbb{R}^2$上，一块薄水平板在载荷$f$作用下弯曲。对于小挠度$u$，总能量（差一个比例因子）为$\frac12 \int_U |\Delta u|^2 \, dx - \int_U fu \, dx$。其极小值所满足的方程是**双调和方程**
$$ \Delta^2 u = \Delta(\Delta u) = f . $$ {#eq:ewk-biharmonic}
若边被固定，则在$\partial U$上成立$u = 0$和$\frac{\partial u}{\partial \nu} = 0$。这些条件所对应的空间是$H_0^2(U)$，即$C_c^\infty(U)$在$H^2(U)$中的闭包。

该双线性形式为$\int_U \Delta u \, \Delta v \, dx$。它是强制性的吗？拉普拉斯算子只是二阶导数的一种组合。但对在边界上为零的函数，它能控制所有二阶导数。令$|D^2 u|^2 = \sum_{i,j} |\partial_{ij} u|^2$。

::: lemma lem:ewk-hessian (二阶导数与拉普拉斯算子)
对$u \in H_0^2(U)$和任意开集$U \subseteq \mathbb{R}^n$，有$\int_U |D^2 u|^2 \, dx = \int_U |\Delta u|^2 \, dx$。
:::

::: proof
对于$u \in C_c^\infty(U)$，分部积分两次：
$$ \int_U \partial_{ij} u \, \partial_{ij} u \, dx = -\int_U \partial_i u \, \partial_{ijj} u \, dx = \int_U \partial_{ii} u \, \partial_{jj} u \, dx . $$
对$i$和$j$求和。两边在$H^2(U)$上连续，因此等式对所有$u \in H_0^2(U)$成立。
:::

::: proposition prop:ewk-plate (固支板)
设$U \subset \mathbb{R}^n$有界且开。对每个$f \in L^2(U)$，恰有一个$u \in H_0^2(U)$满足
$$ \int_U \Delta u \, \Delta v \, dx = \int_U f v \, dx \qquad \text{for all } v \in H_0^2(U) . $$ {#eq:ewk-plate}
我们有$\lVert u \rVert_{H^2(U)} \le C \lVert f \rVert$，其中$C$仅依赖于$d$。函数$u$是$\frac12 \int_U |\Delta v|^2 \, dx - \int_U f v \, dx$在$H_0^2(U)$上唯一的极小值点。
:::

::: proof
设$u \in H_0^2(U)$。则$u$以及所有$\partial_i u$都在$H_0^1(U)$中。由@prop:psv-poincare得$\lVert \partial_i u \rVert \le \frac d\pi \lVert \nabla \partial_i u \rVert$，因此$\lVert \nabla u \rVert \le \frac d\pi \lVert D^2 u \rVert$，并且$\lVert u \rVert \le \frac{d^2}{\pi^2} \lVert D^2 u \rVert$。利用@lem:ewk-hessian，
$$ \lVert u \rVert_{H^2(U)}^2 \le \Big( 1 + \frac{d^2}{\pi^2} + \frac{d^4}{\pi^4} \Big) \int_U |\Delta u|^2 \, dx . $$
因此该形式在$H_0^2(U)$上是强制的。Lax-Milgram 定理给出$u$以及该估计。该形式是对称的，所以关于极小值的结论如同在@prop:ewk-minimum中那样成立。
:::

若$U$为Lipschitz域，则$u$及其一阶导数具有迹$0$。因此，两种边界条件均以迹的意义成立。

::: example ex:ewk-beam (一根梁)
在维度$1$中，方程为$u'''' = f$，即梁的方程。对于$f = 1$在$(0, 1)$以及固定端$u = \frac{x^2 (1 - x)^2}{24}$的情况。最大挠度为$u(\frac12) = \frac{1}{384}$。

如果梁仅在其两端有支撑，该空间为$H^2(0, 1) \cap H_0^1(0, 1)$。则对其中所有$v$，有$\int_0^1 u'' v'' \, dx = \int_0^1 v \, dx$成立，由此得到自然边界条件：在两端处$u'' = 0$，因为$v'$在那里是自由的。解为$u = \frac{x - 2x^3 + x^4}{24}$，具有$u(\frac12) = \frac{5}{384}$。支撑使梁的刚度变为原来的五倍（@fig:ewk-plate）。
:::

::: figure fig:ewk-plate {fig=n11-ewk-plate width=0.95}
一块板在载荷$f = 1$作用下的条带，截面图。挠曲方向向下，且比例不准确。（a）两端固定：$u(\frac12) = \frac{1}{384}$。点标记了$u'' = 0$的位置。（b）两端支撑：$u(\frac12) = \frac{5}{384}$，端部为$u'' = 0$。
:::

对于边缘处受支持或自由的板，能量的选择具有重要意义。通常在$H^2(U) \cap H_0^1(U)$上，$|\Delta u|^2$和$|D^2 u|^2$的积分不同，这两种能量具有不同的自然边界条件。材料的一个常数——泊松比——决定了二者之间的区别（@exr:ewk-poisson-ratio）。

::: check chk:ewk-plate
1. 对单位圆盘上取$u = x^2 - y^2$的函数，计算$\int |D^2 u|^2$和$\int |\Delta u|^2$。为什么这不与@lem:ewk-hessian矛盾？
2. 哪些点在@ex:ewk-beam的固定梁上满足$u'' = 0$？
3. 对于$n = 2$及固定板，右侧是否允许出现函数$\ell(v) = v(x_0)$？请使用第二章中的嵌入定理。
:::
