---
title: 练习
---

::: exercise exr:pmap-cross-ratio-example {level=1}
计算实射影线上的交叉比$(0, 1; \infty, 2)$。哪个点$D$使得$(0, 1; \infty, D) = -1$？
:::

::: exercise exr:pmap-diagonal {level=1}
找出$[\operatorname{diag}(1, 2, 3)]$所代表的映射在$\mathbf{P}^2(\mathbb{R})$中固定的点和直线。
:::

::: exercise exr:pmap-polar-example {level=1}
求点$(2, 0)$关于单位圆的极线。求出该极线与圆的两个交点，并验证在这些点处的切线经过$(2, 0)$。
:::

::: exercise exr:pmap-six-values-example {level=2}
对于$\mathbb{C}$中哪些值$\lambda \ne 0, 1$，@thm:pmap-six-values的六个值不全互异？这些值中哪些是实数？
:::

::: exercise exr:pmap-fourth-harmonic {level=2}
设$A$、$B$、$C$是$\mathbf{P}^2(F)$中直线$\ell$上三个不同的点，且$\operatorname{char} F \ne 2$。在$\ell$外取一点$P$，在直线$PC$上取不同于$P$和$C$的一点$R$。设$Q = PA \cap RB$、$S = PB \cap RA$和$D = QS \cap \ell$。证明$(A, B; C, D) = -1$。由此推出$D$与$R$和$P$的选取无关。
:::

::: exercise exr:pmap-three-fixed {level=2}
设$A$是一个可逆的$2 \times 2$矩阵，使得$[A]$固定$\mathbf{P}^1(F)$上三个不同的点。证明$A$是$I$的倍数，证明时使用特征向量。然后求出实直线上所有固定$0$和$\infty$的射影变换，以及所有仅固定$\infty$而不固定其他点的射影变换。
:::

::: exercise exr:pmap-affine-types {level=2}
找出一个把圆$x^2 + y^2 = z^2$映到二次曲线$x^2 - y^2 = z^2$的射影变换，以及一个把该圆映到$xz = y^2$的射影变换。在仿射坐标图$z = 1$中，这两个像分别是双曲线和抛物线。在每种情况下，哪条直线被映到无穷远直线？它与圆相交于几个点？
:::

::: exercise exr:pmap-pappus {level=2}
设 $A$、$C$、$E$ 是直线 $x = 0$ 上的点，$B$、$D$、$F$ 是 $\mathbf{P}^2(\mathbb{R})$ 中直线 $z = 0$ 上的点，且都与 $[0 : 1 : 0]$ 不同。求二次曲线 $xz = \varepsilon y^2$ 上的点 $A_\varepsilon, \dots, F_\varepsilon$，它们随 $\varepsilon \to 0$ 而趋于 $A, \dots, F$。当这六个点和六边形的各条直线互不相同时，用 @thm:pmap-pascal 和叉积求出这些点的 @thm:rpp-pappus。
:::

::: exercise exr:pmap-conjugation {level=2}
证明$[x : y : z] \mapsto [\bar{x} : \bar{y} : \bar{z}]$在$\mathbf{P}^2(\mathbb{C})$上的共线变换不是射影变换。使用标准标架。
:::

::: exercise exr:pmap-pgl-count {level=3}
计算$\mathbf{P}^2(\mathbb{F}_q)$的有序框架数：逐个选择四个点。然后计算$\mathrm{GL}_3(\mathbb{F}_q)$，每次选择一列，再除以@prop:pmap-pgl-kernel的核。验证两种方法均得到$q^3(q^3 - 1)(q^2 - 1)$。
:::

::: exercise exr:pmap-perspectivity-fixed {level=3}
设$\ell \ne m$是$\mathbf{P}^2(F)$中交于$X_0$的直线，设$\varphi \colon \ell \to m$是满足$\varphi(X_0) = X_0$的射影映射。证明$\varphi$是透视。
:::

::: exercise exr:pmap-five-points {level=3}
设$\operatorname{char} F \ne 2$。证明$\mathbf{P}^2(F)$中任意三点不共线的五个点，恰好位于一条射影二次曲线上。使用@thm:pmap-steiner，以其中两个点为$P$和$Q$，并利用@exr:pmap-perspectivity-fixed的对偶。
:::

::: exercise exr:pmap-polar-ruler {level=3}
设$P$是二次曲线$C$外的一点。过$P$作两条直线，与$C$分别交于$A$、$B$和$C'$、$D'$。证明点$AC' \cap BD'$和$AD' \cap BC'$都在$P$的极线上。首先证明：该极线与直线$AB$的交点是$P$关于$A$和$B$的调和共轭点。这给出了一种只用直尺、不用圆规作极线的方法。
:::

::: exercise exr:pmap-rectify {level=3 compute=true}
一张照片显示了一张矩形纸片，其四角为$(0, 0)$、$(2, 0)$、$(2, 1)$、$(0, 1)$。在照片中，这四个角位于$(0, 0)$、$(4, 0)$、$(3, 2)$、$(1, 2)$。在$\mathbb{R}$上用@alg:pmap-four-points求出从纸片到照片的射影映射$H$及其逆映射。照片中纸片的中心在哪里？验证它就是两条对角线的交点。求出无穷远直线的像，即照片中的地平线。
:::

::: exercise exr:pmap-pascal-hexagram {level=4 source=pascal1640}
二次曲线上六个不同的点，按所有顺序排列，得到$6!$个六边形。两个顺序相差旋转或反转时，给出同一个六边形。证明共有$60$个六边形，因而有$60$条帕斯卡线。取实椭圆上的六个点，用程序计算这$60$条直线。找出位于三条或更多条直线上的点，并计数。
:::

::: exercise exr:pmap-von-staudt {level=4 source=staudt1847}
冯·施陶特把实数轴上的射影定义为一种双射，它把调和四元组映到调和四元组。设$f$是$\mathbf{P}^1(\mathbb{R})$上的这种双射，且$f(\infty) = \infty$、$f(0) = 0$和$f(1) = 1$。利用@ex:pmap-midpoint证明$f$把中点映到中点，并推出$f(x + y) = f(x) + f(y)$。对$x > 0$使用调和四元组$(x, -x; 1, x^2)$，证明$f(x^2) = f(x)^2$。由此推出$f$保持$\mathbb{R}$的顺序，因此$f$是恒等映射。
:::

::: exercise exr:pmap-poncelet-reciprocal {level=4 source=poncelet1822}
庞斯莱用固定圆的极线，把关于圆的定理转化为关于二次曲线的定理。取单位圆作为固定圆，设$K$是圆$(x - c)^2 + y^2 = r^2$，其中$r > 0$。证明：$K$上各点的极线是某条二次曲线的切线。证明在仿射坐标图$z = 1$中，当$|c| < r$、$|c| = r$或$|c| > r$时，这条二次曲线是椭圆、抛物线或双曲线。
:::

## 讨论

- 射影映射可以把圆映成双曲线。照片中图形的哪些性质是可信的？哪些不可信？
- 帕斯卡定理有一个只需几行的坐标证明，而帕斯卡本人没有用过坐标。坐标证明告诉了你什么，又掩盖了什么？
