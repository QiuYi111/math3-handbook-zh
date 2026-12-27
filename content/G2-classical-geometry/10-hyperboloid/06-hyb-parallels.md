---
title: 平行线
---

帕斯卡公设允许过直线外一点至多有一条平行线（@def:hax-playfair，[@playfair1795]）。在$\mathbf{H}^2$中则有无穷多条。本节我们来数一数它们，测量第一条平行线离开该点时的夹角，并表明平行公理不能由希尔伯特平面的其他公理推出。

## 线段的端点

中央投影$\kappa(x) = (x_1 / x_3, x_2 / x_3)$将$\mathbf{H}^2$映射到开单位圆盘，因为$x_1^2 + x_2^2 < x_3^2$。将$n_1 x_1 + n_2 x_2 = n_3 x_3$除以$x_3$：直线$L_n$变为弦$n_1 u + n_2 v = n_3$。在中心$\kappa(e_3) = 0$处，角度保持真实。第12章研究这一图形作为其自身的模型。

弦的端点来自光锥。在@sec:hyb-model的$\gamma(t) = \cosh t \, p + \sinh t \, u$线上，$2 e^{-t} \gamma(t) \to p + u$作为$t \to \infty$，和$\langle p + u, p + u \rangle = 0$。

::: definition def:hyb-ideal-point (理想点)
一个**理想点**是光状向量$\ell$的射线$\{ t \ell : t > 0 \}$，具有$\ell_3 > 0$。直线$\gamma$拥有$p + u$和$p - u$两个理想点，即它的端点。
:::

::: lean def:hyb-ideal-point
:::

映射$\kappa$将$\ell$的理想点发送到单位圆上的点$(\ell_1 / \ell_3, \ell_2 / \ell_3)$。两条不相交的直线仍可能有相同的端点。

::: definition def:hyb-limiting-parallel (极限平行)
两条不同的$\mathbf{H}^2$线是**极限平行**，如果它们不相交且有一个共同的理想点。
:::

::: lean def:hyb-limiting-parallel
:::

::: definition def:hyb-ultraparallel (超平行线)
两条$\mathbf{H}^2$是**超平行线**，如果它们不相交且没有公共理想点。
:::

::: lean def:hyb-ultraparallel
:::

::: proposition prop:hyb-two-reflections (两条直线与两次反射) {lean="none: the proof is long and is left to a later pass"}
设$m \ne \pm n$为单位法向量，设$c = \langle m, n \rangle$。则$\operatorname{tr}(r_m r_n) = 4 c^2 - 1$，且：

1. 若$|c| < 1$，则直线$L_m$和$L_n$相交成角$\theta$，且$\cos \theta = |c|$，而$r_m r_n$是绕公共点旋转$2 \theta$。
2. 若$|c| = 1$，则这两条直线是极限平行的，且$r_m r_n$为抛物型。
3. 如果$|c| > 1$，则这两条直线是超平行线，且$r_m r_n$是沿$2 \delta$的平移，具有$\cosh \delta = |c|$。
:::

::: proof
展开$(I - 2 m m^{\mathsf{T}} J)(I - 2 n n^{\mathsf{T}} J)$并使用$\operatorname{tr}(a b^{\mathsf{T}} J) = \langle b, a \rangle$：迹是$3 - 2 - 2 + 4 c^2$。$m^{\perp}$与$n^{\perp}$的公共向量构成直线$V^{\perp}$，其中$V$由$m$和$n$张成，Gram行列式为$1 - c^2$。若$|c| < 1$，则该形式在$V$上正定。于是$V^{\perp}$是类时间向量，并具有一个公共点$p$。在$p^{\perp}$中，该形式是点积，各直线垂直于$m$和$n$，且$r_m r_n$是两个关于角度$\theta$的反射的乘积。若$|c| > 1$，则在$V$上的形式具有签名$(1, 1)$，因此$V^{\perp}$是类空间向量：各直线既不相交也不共享端点。迹是$1 + 2 \cosh 2 \delta$，所以@thm:hyb-classification成立。若$|c| = 1$，向量$m - c n$是光向量且垂直于$m$和$n$，因此$V^{\perp}$是一个公共理想点，迹是$3$。
:::

情况3中，具有法线$J(m \times n)$的直线垂直于两条直线，且$\delta$是沿该直线它们之间的距离（@exr:hyb-ultraparallel-distance）。

::: proposition prop:hyb-distance-to-line (点到直线的距离) {lean="none: this library has not stated it yet"}
点 $p$ 到集合 $L_n$ 中最近点的距离 $d$ 满足 $\sinh d = |\langle p, n \rangle|$。
:::

::: proof
设$s = \langle p, n \rangle$和$q = (p - s n) / \sqrt{1 + s^2}$。则$q$在$L_n$上，且对$L_n$上的每一点$q'$，
$$\cosh d(p, q') = -\langle p, q' \rangle = -\sqrt{1 + s^2} \, \langle q, q' \rangle = \sqrt{1 + s^2} \, \cosh d(q, q').$$
这在$q' = q$处取得最小值，此时$\cosh d = \sqrt{1 + s^2}$。
:::

## 许多平行线

::: proposition prop:hyb-many-parallels (许多平行线) {lean="none: the proof is long and is left to a later pass"}
设点$p$到直线$L$的距离为$d > 0$。过$p$恰好有两条直线与$L$极限平行，并且有无穷多条直线与$L$超平行。
:::

::: proof
由@lem:hyb-transitive和@prop:hyb-distance-to-line可知，可取$p = e_3$与$L = L_n$并结合$n = (0, \cosh d, \sinh d)$。过$e_3$的直线具有法向量$m_\phi = (\cos \phi, \sin \phi, 0)$、$0 \le \phi < \pi$和$\langle m_\phi, n \rangle = \cosh d \sin \phi$。由@prop:hyb-two-reflections可知，该直线在满足$\sin \phi < 1 / \cosh d$时与$L$相交。它对以$\sin \phi = 1 / \cosh d$为边的两个角是极限平行的，对它们之间的每一个$\phi$都是超平行的。
:::

直线$\phi = 0$是$e_3$到$L$的垂线。@fig:hyb-parallels画出情形$d = 0.9$，其中$L$变为弦$v = \tanh d$。

::: figure fig:hyb-parallels {fig=g2-hyb-parallels width=0.5}
到直线$L$距离为$0.9$的点$p$，由中心投影得到。垂线$d$与$L$成直角相交。两条极限平行线终止于$L$的两端，并与垂线成角$\Pi$离开$p$。它们之间的灰色直线与$L$超平行。
:::

::: definition def:hyb-angle-of-parallelism (平行线的夹角) {lean="none: the definition uses the distance from a point to a line, which this library has not defined yet"}
设点$p$到直线$L$的距离为$d > 0$。**平行角**$\Pi(d)$是$p$处到$L$的垂线与$L$的一条极限平行线之间的角。
:::

::: theorem thm:hyb-angle-of-parallelism (兰兰的公式) {lean="none: the statement uses the angle of parallelism, which this library has not defined yet"}
对每一个$d > 0$，$\sin \Pi(d) = 1 / \cosh d$。等价地，$\tan(\Pi(d) / 2) = e^{-d}$。
:::

::: proof
在$e_3$处，两条直线之间的夹角等于它们法线在平面$x_3 = 0$内的夹角。所以$\Pi(d)$是夹角$\phi < \pi / 2$与$\sin \phi = 1 / \cosh d$。然后$\cos \Pi = \tanh d$和
$$\tan \frac{\Pi}{2} = \frac{\sin \Pi}{1 + \cos \Pi} = \frac{1}{\cosh d + \sinh d} = e^{-d}.$$
:::

兰兰于1840年发现了第二种形式 [@lobachevsky1840]。角度趋近于 $\pi / 2$ 当 $d \to 0$，并趋近于 $0$ 当 $d \to \infty$。在 $d = 1$ 时，它约为 $0.71$。

## 平行公设的独立性

::: theorem thm:hyb-independence (没有平行公设的希尔伯特平面) {lean="none: the proof needs a check of each axiom of a Hilbert plane, and it is long"}
取$\mathbf{H}^2$中的点与直线。当三个点互不相同且满足$d(x, y) + d(y, z) = d(x, z)$时，称$y$位于$x$与$z$之间。当两条线段长度相等时，称它们全等；当两个角的度量值相等时，称它们全等。这是一个普莱费尔公理不成立的希尔伯特平面。
:::

::: proof
我们简述步骤。关联公理成立，由@prop:hyb-unique-line保证。每条直线都是$\mathbb{R}$的一个副本，并且由@thm:hyb-triangle-inequality，介于关系是$\mathbb{R}$在其上的顺序。这给出了B1到B3以及线段的截取。对于B4（@def:hax-pasch），沿一条直线，$\langle \gamma(t), n \rangle = a \cosh t + b \sinh t$至多有一个零点，除非它是$0$。因此，一条线段与$L_n$相交当且仅当$\langle x, n \rangle$在其两端的符号不同，而B4由符号计数（@exr:hyb-plane-separation）得出。对于角公理，把顶点移到$e_3$，此时角是$e_3^{\perp}$中的欧几里得角。对于SAS，@lem:hyb-transitive给出一个等距变换，把一个三角形映到另一个上。由@prop:hyb-many-parallels，平行公设不成立。
:::

笛卡尔平面是一个满足平行公设的希尔伯特平面（@thm:hax-cartesian-model）。因此，平行公设及其否定都不能由其他公理推出。

::: check chk:hyb-parallels
1. 求$m = (1, 0, 0)$和$n = (\cosh 1, 0, \sinh 1)$的$\langle m, n \rangle$。这两条直线相交吗？
2. 求点$e_3$到法向量为$(0, \cosh 2, \sinh 2)$的直线的距离。
3. 求$d = \ln 3$的$\Pi(d)$。
:::
