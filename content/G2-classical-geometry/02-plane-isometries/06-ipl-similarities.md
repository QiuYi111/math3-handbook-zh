---
title: 相似变换
---

一张照片和它的放大图形状相同、大小不同。它们之间的映射把所有距离都乘以同一个数。

::: definition def:ipl-similarity (相似)
设 $k > 0$。一个**相似变换**，其比值为 $k$，是映射 $f \colon \mathbb{R}^2 \to \mathbb{R}^2$，使得对所有点 $P$ 和 $Q$，有 $|f(P) f(Q)| = k |PQ|$。
:::

::: lean def:ipl-similarity
:::

等距变换就是比为$1$的相似变换。不是等距变换的最简单的相似变换，是从一点出发对整个平面作缩放。

::: definition def:ipl-dilation (位似)
设$C$为一点，$k \ne 0$为一个数。以$C$为中心、比例为$k$的**位似变换**是映射$\delta_{C, k}(x) = C + k(x - C)$。
:::

::: lean def:ipl-dilation
:::

位似变换$\delta_{C, k}$是比为$|k|$的相似变换。它固定$C$，并把每条直线映成一条平行直线。当比例$k = -1$时，得到绕$C$的半周旋转$\rho_{C, \pi}$。

::: proposition prop:ipl-similarity-form (相似变换是仿射变换)
映射$f$是比为$k$的相似变换，当且仅当存在正交矩阵$A$和向量$b$，使得$f(x) = kAx + b$。
:::

::: proof
若$f$是相似变换且相似比为$k$，则$g = \delta_{O, 1/k} f$是等距变换，因此$g(x) = Ax + b'$由@thm:ipl-affine得出。接着$f = \delta_{O, k} g$，且$f(x) = kAx + kb'$。其逆命题可通过直接计算得到。
:::

::: lean prop:ipl-similarity-form
:::

因此，由$\det A$的符号可知相似变换是正向的还是反向的，并且它保持角度。比为$k \ne 1$的相似变换有一个中心。

::: theorem thm:ipl-similarity-fixed-point (相似变换的中心)
比为$k \ne 1$的相似变换$f$恰好有一个不动点。
:::

::: proof
写成$f(x) = kAx + b$。不动点是方程$(I - kA)x = b$的解。若$(I - kA)x = 0$，则$\lVert x \rVert = k \lVert Ax \rVert = k \lVert x \rVert$，所以$x = 0$。因此$I - kA$可逆，方程的解存在且唯一。
:::

::: lean thm:ipl-similarity-fixed-point
:::

设$f$是比为$k \ne 1$的正向相似变换，不动点为$c$。则$A = R_\theta$，且$f(x) = c + kR_\theta(x - c)$。所以$f = \delta_{c, k} \rho_{c, \theta}$，即以同一中心进行的旋转与位似变换的乘积，二者可交换。这样的映射称为**螺旋相似变换**，中心为$c$，角度为$\theta$，比为$k$。@fig:ipl-spiral展示了它如何移动一个三角形和一列点。

::: figure fig:ipl-spiral {fig=g2-ipl-spiral width=0.6}
以$c$为中心、转角为$30^\circ$、比为$0.8$的螺旋相似$f$。三角形$T$、$f(T)$、$f^2(T)$等绕$c$旋转，并向其收缩。点$x$、$f(x)$、$f^2(x)$位于一条经过$c$的螺旋线上。
:::

用复数可以简洁地表示相似变换。把点$(x, y)$与$z = x + iy$对应起来。旋转$R_\theta$就是乘以$e^{i\theta}$，关于$x$轴的反射就是共轭$z \mapsto \overline{z}$。

::: proposition prop:ipl-complex-form (复数形式的相似变换) {lean="none: this library has not stated it yet"}
正向相似变换是满足$a \ne 0$的映射$z \mapsto az + b$，反向相似变换是满足$a \ne 0$的映射$z \mapsto a\overline{z} + b$。比为$|a|$，所以等距变换是满足$|a| = 1$的映射。若$a \ne 1$，则映射$z \mapsto az + b$的不动点是$b/(1 - a)$。
:::

::: proof
写成$a = ke^{i\theta}$，其中$k = |a|$。由@prop:ipl-similarity-form，正向相似变换是$x \mapsto kR_\theta x + b$，也就是$z \mapsto ke^{i\theta}z + b$。反向相似变换满足$A = S_\varphi = R_{2\varphi} S_0$，其中$S_0$是关于$x$轴的反射，因此是$z \mapsto ke^{2i\varphi}\overline{z} + b$。不动点满足$z = az + b$。
:::

::: example ex:ipl-segment-similarity (由两点确定的相似变换)
对两条线段$AB$和$A'B'$，若$A \ne B$且$A' \ne B'$，则存在唯一的正向相似变换，使$A \mapsto A'$且$B \mapsto B'$。在复数中解$aA + b = A'$和$aB + b = B'$：得$a = (B' - A')/(B - A)$和$b = A' - aA$。当$A = 0$、$B = 1$、$A' = 1$、$B' = 1 + i$时，得到$a = i$和$b = 1$。映射$z \mapsto iz + 1$是绕$1/(1 - i) = (1 + i)/2$旋转$\pi/2$。
:::

::: check chk:ipl-similarities
1. 求$z \mapsto 2z + 3$的比值和定点。
2. 把以$C = 1 + i$为中心的位似变换$\delta_{C, 3}$写成复数形式。
3. $z \mapsto 2\overline{z}$是一次螺旋相似吗？
:::
