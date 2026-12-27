---
title: 练习
---

超曲面属于$C^\infty$类，具有单位法向量，如同第12.2节所述。$r$是到$0$的距离。

::: exercise exr:scon-torus-cone {level=1}
求锥面$\{ \lvert x \rvert = \lvert y \rvert \} \subset \mathbb{R}^2 \times \mathbb{R}^2$在单位球内的部分的面积。
:::

::: exercise exr:scon-cylinder-sphere {level=1}
求半径为 $R$ 的球体在 $\mathbb{R}^n$ 中的 $H$ 和 $\lvert A \rvert^2$，以及半径为 $R$ 的球体置于半径为 $S^p \times \mathbb{R}^{q}$ 的圆柱体中的 $p + q = n - 1$。
:::

::: exercise exr:scon-plane {level=1}
设$M$为$\mathbb{R}^3$中的平面$\mathbb{R}^2 \times \{0\}$，且在$\lvert x \rvert < 1$处满足$\varphi = (1 - \lvert x \rvert^2)^2$，在其他位置满足$\varphi = 0$。求$Q(\varphi)$。将其与$t \varphi$的图像面积的二阶导数比较。
:::

::: exercise exr:scon-diagonal-cost {level=1}
求从$(1,1)$到$0$的对角线的费用，以及从$(1, 1)$到$(1, 0)$的线段的费用，对每个$k \ge 1$分别计算。哪一个更便宜？
:::

::: exercise exr:scon-catenoid-unstable {level=2}
悬链曲面是$\mathbb{R}^3$中的曲面$(\cosh t \cos \alpha, \cosh t \sin \alpha, t)$。证明$\lvert A \rvert^2 = 2 / \cosh^4 t$，并证明该悬链曲面是极小且不稳定的。
:::

::: exercise exr:scon-graphs-stable {level=2}
设$M$为一个极小超曲面，$w > 0$是$C^2$类函数，且满足$\Delta w + \lvert A \rvert^2 w = 0$。证明$M$是稳定的。由此得出：在开集上，极小曲面方程的解的图像是稳定的。提示：写出$\varphi = w \eta$。
:::

::: exercise exr:scon-product-cone {level=2}
设$p, q \ge 1$和$a, b > 0$满足$a^2 + b^2 = 1$。对于哪些$a$、$b$，$\mathbb{R}^{p+1} \times \mathbb{R}^{q+1}$中覆盖在$S^p(a) \times S^q(b)$上的锥体（除去顶点）是极小的？这里$S^p(a)$是半径为$a$的球面。
:::

::: exercise exr:scon-product-curvature {level=2}
证明在@exr:scon-product-cone所述的极小锥上，$\lvert A \rvert^2 = \frac{p + q}{r^2}$成立。
:::

::: exercise exr:scon-seven {level=2}
以$S^p \times S^q$为底、$p + q = 6$的极小锥中，哪些是稳定的？这个答案能否说明其中哪些锥面面积最小？
:::

::: exercise exr:scon-hardy {level=2}
设$n > 3$，并设$M \subset \mathbb{R}^n$是如@prop:scon-cone-stability所述的锥体。证明对$\varphi \in C_c^1(M)$，$\int_M \frac{\varphi^2}{r^2} \le \frac{4}{(n-3)^2} \int_M \lvert \nabla \varphi \rvert^2$成立。证明不存在更小的常数，且等号仅在$\varphi = 0$时成立。这个常数中含有$r$的几次幂？
:::

::: exercise exr:scon-catenoid-identity {level=2}
证明在$\mathbb{R}^3$的极小曲面上，在$A \ne 0$条件下，$\lvert \nabla A \rvert^2 = 2 \bigl\lvert \nabla \lvert A \rvert \bigr\rvert^2$成立。然后在悬链曲面上检验@thm:scon-simons-identity。
:::

::: exercise exr:scon-log-cutoff {level=2}
证明$m = 2$时无需锥体的伯恩斯坦定理：利用图像的稳定性、@prop:mnsr-density中的面积界，以及函数$\varphi$，其中当$r \le R$时$\varphi = 1$，当$R \le r \le R^2$时$\varphi = 2 - \frac{\log r}{\log R}$，当$r \ge R^2$时$\varphi = 0$。
:::

::: exercise exr:scon-least-cost {level=2 compute=true}
对$k = 1, 2, 3$，在$N = 20$、$40$和$80$的网格上，计算从$(1, 1)$到坐标轴的最短路径费用。它与曲线方程给出的值相差多少？
:::

::: exercise exr:scon-field-three {level=2}
证明对于$k = 3$，@eq:scon-divergence-field的右边为$3 (u^2 - v^2)^3 (u^2 + v^2)$。$\operatorname{div} \xi$在锥点附近的表现如何？
:::

::: exercise exr:scon-exponents {level=3}
设$n \ge 2$为实数。证明存在$a > \frac{5-n}{2} > b$满足$a^2 < 2$且$b^2 < 2$，当且仅当$\lvert n - 5 \rvert < 2 \sqrt2$成立。证明这与$n - 2 > \frac{(n-3)^2}{4}$等价。
:::

::: exercise exr:scon-field-fails {level=3}
设$k = 2$。在@lem:scon-subcalibration中，$\operatorname{div} \xi$在哪些点上的符号不对？另一个场能修复这个证明吗？
:::

::: exercise exr:scon-lean {level=3 lean=true}
在 Lean 中证明：对实数$n$，当$3 \le n \le 7$时，$n - 2 > \frac{(n-3)^2}{4}$成立；并证明当$n = 8$时它不成立。
:::

::: exercise exr:scon-ssy {level=4 source=schoensimonyau1975}
设$M \subset \mathbb{R}^n$为一个稳定的极小超曲面，$n \ge 3$。

1. 证明 $\lvert \nabla A \rvert^2 \ge \bigl( 1 + \frac{2}{n-1} \bigr) \bigl\lvert \nabla \lvert A \rvert \bigr\rvert^2$，其中 $A \ne 0$。
2. 证明：对所有满足$\zeta \ge 0$的$\zeta \in C_c^1(M)$，有$\int_M \lvert A \rvert^4 \zeta^4 \le C \int_M \lvert \nabla \zeta \rvert^4$，其中$C$仅依赖于$n$。
3. 设$n = 3$或$n = 4$，$M$在$\mathbb{R}^n$中闭，且对所有$R \ge 1$满足$\mathcal{H}^{n-1}(M \cap B(0, R)) \le C R^{n-1}$。证明$M$的每个连通分支都是超平面。
:::

## 讨论

1. 锥体在$\mathbb{R}^8$中面积最小，在$\mathbb{R}^6$中不是。随着维数增大，顶点附近什么变得更“昂贵”？
2. 证明@thm:scon-simons需要一个场，而证明@thm:scon-regularity需要一连串定理。为何证明一个曲面具有最小面积比证明所有这样的曲面都是光滑更容易？
3. 电脑发现某一类曲线中没有哪条曲线能超越对角线。要将这一点转化为证明，你需要什么？

项目：制作以$S^p \times S^q$为底的锥体表，其中$2 \le p + q \le 7$。计算直线射线的费用和权重为$u^p v^q$时的最小费用，并标出哪些锥体通过稳定性检验。
