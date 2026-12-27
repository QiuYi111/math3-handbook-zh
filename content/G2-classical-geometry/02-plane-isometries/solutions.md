---
title: 答案与解法
---

## 自我检查

::: answer chk:ipl-isometries
1. 不对。点$(0, 0)$和$(0, 1)$的距离是$1$，它们的像$(0, 0)$和$(0, 2)$的距离是$2$。这个映射是线性双射，因此满足@lem:ipl-lines-to-lines的全部三个部分。该引理不能刻画等距变换。
2. $f(3, 5) = (3, 5)$。三点不共线，所以由$f$可知，@thm:ipl-three-point是恒等变换。
3. $Q - P = (2, 4)$和$\lVert Q \rVert^2 - \lVert P \rVert^2 = 34 - 2 = 32$。方程$2X \cdot (2, 4) = 32$是$x + 2y = 8$。中点$(2, 3)$满足它。
:::

::: answer chk:ipl-reflections
1. $(x, y) \mapsto (x, 2 - y)$。在@def:ipl-reflection中取$P = (0, 1)$和$\mathbf{n} = (0, 1)$。
2. $(0, 0)$与$(2, 2)$的垂直平分线，即直线$x + y = 2$。
3. 映射$g_1$保持$A$不动，并保持距离，所以$|A\, g_1(B)| = |g_1(A)\, g_1(B)| = |AB|$。因此$A$到$g_1(B)$和到$B$的距离相等；由@lem:ipl-bisector，它在这两点连线的垂直平分线上。
:::

::: answer chk:ipl-affine
1. $\rho_{P, \pi/2}(x) = R_{\pi/2} x + (P - R_{\pi/2} P)$。这里$R_{\pi/2} P = (-2, 1)$，所以$A = R_{\pi/2}$，且$b = (3, 1)$。
2. 不对。它的行列式是$-9/25 - 16/25 = -1$。它是$S_\varphi$与$\cos 2\varphi = 3/5$和$\sin 2\varphi = 4/5$相关。不动向量满足$-\frac{2}{5} u_1 + \frac{4}{5} u_2 = 0$，因此镜像是过$O$、方向为$(2, 1)$的直线，即$y = x/2$。
3. 由乘积法则得 $(R_{\pi/2}, R_{\pi/2}(0, 1) + (1, 0)) = (R_{\pi/2}, (0, 0))$，绕 $O$ 旋转 $\pi/2$。
:::

::: answer chk:ipl-classification
1. 从$\ell$到$m$的向量是$(3, 0)$。所以$\sigma_m \sigma_\ell = \tau_{(6, 0)}$，且$\sigma_\ell \sigma_m = \tau_{(-6, 0)}$。
2. 矩阵是$\mathrm{diag}(-1, 1)$，行列式为$-1$，且$b = (2, 3)$。由于$Ab + b = (0, 6) \ne 0$，它是滑动反射。它的平移向量是$(0, 3)$，而$f - (0, 3)$是$(x, y) \mapsto (-x + 2, y)$，即关于直线$x = 1$的反射。所以轴是$x = 1$。
3. 不，由@cor:ipl-orientation可知，四个反射的乘积是保向的，而滑动反射是反向的。是：当$m$和$n$相交时，$\sigma_\ell \sigma_\ell \sigma_n \sigma_m$是旋转$\sigma_n \sigma_m$。
:::

::: answer chk:ipl-composition
1. 它是平移$\tau_{2(P - Q)}$。确实，$\rho_{P, \pi}(x) = 2P - x$，所以该乘积把$x$映到$2P - (2Q - x) = x + 2(P - Q)$。
2. 映射$g$是反向的，且$g(0, 1) = (0, -1)$，所以由@prop:ipl-conjugation可知，共轭是$\rho_{(0, -1), -\pi/2}$。
3. 不对。幂$\tau_{\mathbf{v}}^n = \tau_{n\mathbf{v}}$两两不同，所以包含$\tau_{\mathbf{v}}$的群是无限群。
:::

::: answer chk:ipl-similarities
1. 比值是$|2| = 2$，不动点是$3/(1 - 2) = -3$。
2. $\delta_{C, 3}(z) = C + 3(z - C) = 3z - 2C = 3z - 2 - 2i$.
3. 不对。由@prop:ipl-complex-form可知，它是反向的，而螺旋相似是保向的。
:::

::: answer chk:ipl-compute
1. 矩阵交换坐标，其行列式为$-1$，且$b = (1, 1)$。于是$Ab + b = (2, 2) \ne 0$，所以$f$是滑动反射。它的平移向量是$(1, 1)$，轴是直线$y = x$。
2. 首先$g(O) = (2, 0)$，而$r_1$是关于$x = 1$的反射。然后$r_1 \tau_{(2, 0)}$是$(x, y) \mapsto (-x, y)$，它把$\mathbf{e}_1$映到$(-1, 0)$，而$r_2$是关于$x = 0$的反射。现在$g$是恒等变换，列表为$\sigma_{x = 1}, \sigma_{x = 0}$。
3. 若$\det A = -1$，则$A \ne I$。反射与滑动反射这两种反向类型，只在$f$的平方上不同。
:::

## 练习题

::: solution exr:ipl-reflection-matrix
取直线上的点$P = (0, 1)$及单位法向量$\mathbf{n} = (2, -1)/\sqrt{5}$。则$(x - P) \cdot \mathbf{n} = (2x - y + 1)/\sqrt{5}$，且
$$\sigma(x, y) = (x, y) - \tfrac{2}{5}(2x - y + 1)(2, -1) = \Big( \frac{-3x + 4y - 4}{5}, \frac{4x + 3y + 2}{5} \Big).$$
在$(0, 1)$处得到$(0, 5/5) = (0, 1)$，在$(1, 3)$处得到$(5/5, 15/5) = (1, 3)$。
:::

::: solution exr:ipl-two-meeting
映射$\sigma_\ell$是$(x, y) \mapsto (x, -y)$，而$\sigma_m$交换坐标。所以$\sigma_m \sigma_\ell(x, y) = (-y, x)$是绕$O$旋转$\pi/2$，$\sigma_\ell \sigma_m(x, y) = (y, -x)$是旋转$-\pi/2$。这与@prop:ipl-two-reflections一致，因为从$\ell$到$m$的角是$\pi/4$。
:::

::: solution exr:ipl-type
1. 关于直线$y = x$的反射，由@prop:ipl-o2和$\varphi = \pi/4$得到。
2. 矩阵是$-I = R_\pi$，所以这是半转。它的不动点满足$x = -x + 4$和$y = -y + 2$，所以是$\rho_{(2, 1), \pi}$。
3. 矩阵交换坐标，且$b = (2, 0)$。于是$Ab + b = (2, 2) \ne 0$，所以它是平移向量为$(1, 1)$的滑动反射。映射$f - (1, 1)$是$(x, y) \mapsto (y + 1, x - 1)$，固定直线是$y = x - 1$。这就是轴。
4. 平移$\tau_{(1, -3)}$。
:::

::: solution exr:ipl-glide-three
该映射是沿$x$轴$\ell$的$\tau_{(2, 0)} \sigma_\ell$，且$\tau_{(2, 0)} = \sigma_{x = 1} \sigma_{x = 0}$由@prop:ipl-two-reflections给出。所以$f = \sigma_{x = 1} \sigma_{x = 0} \sigma_{y = 0}$。该映射是反向的，所以由@cor:ipl-orientation可知，它不是两个反射的乘积，也不是零个反射的乘积。它没有不动点，所以不是一次反射。

是的，镜像可以不经过$x$轴。乘积$\sigma_{x = 0} \sigma_{y = 0}$是绕$O$的半转，$\sigma_{y = x} \sigma_{y = -x}$也是。所以$f = \sigma_{x = 1} \sigma_{y = x} \sigma_{y = -x}$。验证：$(x, y) \mapsto (-y, -x) \mapsto (-x, -y) \mapsto (x + 2, -y)$。
:::

::: solution exr:ipl-conj-translation
平移$\tau_{\mathbf{v}}$是保向的，并把$O$映到$\mathbf{v}$，所以由@prop:ipl-conjugation可知，$\tau_{\mathbf{v}} \rho_{O, \theta} \tau_{\mathbf{v}}^{-1} = \rho_{\mathbf{v}, \theta}$。若$\mathbf{v} \ne 0$且$\theta$不是$2\pi$的倍数，则该旋转把$O$映到$\mathbf{v} - R_\theta \mathbf{v} \ne O$，所以它不是绕$O$的旋转。因此，绕$O$的旋转子群不是正规子群。
:::

::: solution exr:ipl-rotation-centre
旋转$\rho_{O, \pi/2}$是$(x, y) \mapsto (-y, x)$，且$\rho_{(1, 0), \pi/2}(x, y) = (1, 0) + R_{\pi/2}(x - 1, y) = (1 - y, x - 1)$。乘积将$(x, y)$映射到$(-y, x)$，再映射到$(1 - x, -y - 1)$。它的矩阵是$-I$，固定点是$(1/2, -1/2)$。因此它是关于$(1/2, -1/2)$的半转。

在@prop:ipl-rotation-product中，$\alpha = \beta = \pi/2$且$\alpha + \beta = \pi$。过$O$的直线$m$与$x$轴的夹角为$\pi/4$，从$m$量起，所以$m$是$y = -x$。过$(1, 0)$的直线$n$是$y = x - 1$。它们交于$(1/2, -1/2)$；顶点为$O$、$(1, 0)$、$(1/2, -1/2)$的三角形，在$O$处和在$(1, 0)$处的角都是$\pi/4$。
:::

::: solution exr:ipl-similarity-fixed
写成$1 + i = \sqrt{2}\, e^{i\pi/4}$。比值为$\sqrt{2}$，角为$\pi/4$。中心是$2/(1 - (1 + i)) = 2/(-i) = 2i$。所以映射是$\delta_{2i, \sqrt{2}}\, \rho_{2i, \pi/4}$。验证：$2i + (1 + i)(z - 2i) = (1 + i)z + 2i - 2i + 2 = (1 + i)z + 2$。
:::

::: solution exr:ipl-segment-isometries
端点是$s$上唯一一对距离为$2$的点，所以$f$把它们映到端点。由@lem:ipl-lines-to-lines可知，$f$保持中点$O$不动。若$f$保持两端点都不动，则$f$保持$O$和$(1, 0)$不动，由@exr:ipl-two-fixed可知，它是恒等变换或关于$x$轴的反射。若$f$交换两端点，则$\sigma f$保持它们不动，其中$\sigma$是关于$y$轴的反射，所以$f$是$\sigma$或绕$O$的半转。这四个映射都把$s$映到$s$上。

将$s$映射到$s$的等距变换构成一个群，因为乘积和逆元都保持这一性质。这四个元素中的每一个都是其自身的逆元，因此这是一个具有$4$个元素的二面体群$D_2$。
:::

::: solution exr:ipl-two-fixed
取直线$PQ$外一点$C$。若$f(C) = C$，则由@thm:ipl-three-point可知，$f$是恒等变换。否则，$P$和$Q$到$C$和$f(C)$的距离分别相等，因为$f$保持它们不动。由@lem:ipl-bisector可知，二者都在$C$与$f(C)$的垂直平分线上，所以这条垂直平分线就是直线$PQ$。于是由@prop:ipl-reflection-facts可知，$\sigma_{PQ}$把$C$映到$f(C)$，并且它与$f$在$P$、$Q$和$C$上一致。所以由@thm:ipl-three-point可知，$f = \sigma_{PQ}$。
:::

::: solution exr:ipl-three-concurrent
由@prop:ipl-two-reflections可知，$\sigma_n \sigma_m$是关于$P$的旋转，旋转角为从$m$到$n$的两倍角$\theta$。设$k$为过点$P$且与$\ell$成角$\theta$的直线。则$\sigma_k \sigma_\ell$是相同的旋转，所以
$$\sigma_n \sigma_m \sigma_\ell = \sigma_k \sigma_\ell \sigma_\ell = \sigma_k.$$
对于三条平行线，$\sigma_n \sigma_m = \tau_{2\mathbf{w}}$，其中$\mathbf{w}$是从$m$到$n$的向量。设$k = \ell + \mathbf{w}$。则$\sigma_k \sigma_\ell = \tau_{2\mathbf{w}}$，乘积又是$\sigma_k$。
:::

::: solution exr:ipl-chasles-synthetic
设$f = \sigma_n \sigma_m \sigma_\ell$。先设$m$和$n$交于点$Q$。绕$Q$旋转这一对：$\sigma_n \sigma_m = \sigma_{n'} \sigma_{m'}$，其中$m'$是过$Q$且垂直于$\ell$的直线。设$R$是$m'$与$\ell$的交点。乘积$\sigma_{m'} \sigma_\ell$是绕$R$的半转，所以对于每一对过$R$的垂直直线$p$和$q$，它都等于$\sigma_p \sigma_q$。取$p$垂直于$n'$，$q$平行于$n'$。则
$$f = \sigma_{n'} \sigma_p \sigma_q = \sigma_p \sigma_{n'} \sigma_q,$$
因为关于垂直直线的反射可交换。乘积$\sigma_{n'} \sigma_q$是垂直于$n'$的平移，所以平行于$p$，而$f$是轴为$p$的滑动反射。

这个平移不是恒等变换。若$q = n'$，则$n'$经过$R$和$Q$。当$R \ne Q$时，这给出$n' = m'$，所以$\sigma_n \sigma_m = \mathrm{id}$且$m = n$，进而$\ell$、$m$、$n$共点或全都平行。当$R = Q$时，直线$\ell$经过$Q$，三条直线都经过$Q$。两种情况都被排除。

如果$m$和$n$平行，则$\ell$和$m$相交，因为三条直线不全都平行。把第一种情况用于$f^{-1} = \sigma_\ell \sigma_m \sigma_n$。滑动反射$\tau_{\mathbf{v}} \sigma_k$的逆是滑动反射$\tau_{-\mathbf{v}} \sigma_k$。
:::

::: solution exr:ipl-dihedral-mirrors
选择方向，使从$\ell$到$m$的角为$\pi/k$。那么$\rho = \sigma_m \sigma_\ell$是关于$O$旋转$2\pi/k$得到的旋转，它的幂构成一个有$k$个元素的循环群$H$。由于$\sigma_m = \rho \sigma_\ell$，由$\sigma_\ell$和$\sigma_m$生成的群$G$由$\rho$和$\sigma_\ell$生成。由@prop:ipl-conjugation，得$\sigma_\ell \rho \sigma_\ell = \rho^{-1}$，所以$\sigma_\ell H = H \sigma_\ell$，且$H \cup \sigma_\ell H$对乘法封闭。因此$G = H \cup \sigma_\ell H$。$\sigma_\ell H$中的元素是反向的，且固定$O$，所以它们是过$O$的直线的$k$反射。因此$G$有$2k$个元素，如@thm:ipl-leonardo的情形 2 所示。
:::

::: solution exr:ipl-finite-order
考察@thm:ipl-chasles的各种类型。平移$\tau_{\mathbf{v}}$满足$\mathbf{v} \ne 0$，有$\tau_{\mathbf{v}}^n = \tau_{n\mathbf{v}} \ne \mathrm{id}$。滑动反射$g$带有向量$\mathbf{v}$，有$g^{2n} = \tau_{2n\mathbf{v}} \ne \mathrm{id}$，且$g^{2n + 1}$是其逆，因此它的任何幂都不是恒等变换。反射的阶是$2$。旋转满足$\rho_{P, \theta}^n = \rho_{P, n\theta}$，它是恒等变换当且仅当$n\theta$是$2\pi$的倍数，即当$\theta = 2\pi j/n$对某个整数$j$成立时。
:::

::: hint exr:ipl-decompose-random
用`Product`和小整数点及法向量构造随机乘积，如`TestRandomProducts`所示。将`len(Decompose(f))`与以`Classify(f)`为索引的表格比较。对于随机数据，一次反射总得到反射；两次反射在镜面不平行时得到旋转；三次反射在镜面不交于一点且不平行时得到滑动反射。用小整数数据时，这些特殊情况出现的频率足够高，值得计数。
:::

::: hint exr:ipl-chasles-motion
首先证明$\det(A - I) = 0$：由$A^{\mathsf{T}} A = I$、$\det(A - I) = \det(I - A^{\mathsf{T}}) = \det(I - A) = -\det(A - I)$在维度$3$中得出。因此$A$固定了一个单位向量$\mathbf{u}$，并在垂直于$\mathbf{u}$的平面上作为$SO(2)$的一个元素作用。将$b = s\mathbf{u} + b'$表示为$b'$与$\mathbf{u}$垂直的形式。若$A \ne I$，则直接情形下的@thm:ipl-chasles的证明给出一个点$c$，满足$c = Ac + b'$。
:::

::: hint exr:ipl-bounded-orbit
轨道$X$是有界的，且$G$中的每个$g$都把$X$映为$X$。若两个半径为最小半径$r$的闭圆盘都包含$X$且圆心不同，则$X$在它们的交集中。这个交集位于以两圆心连线的中点为圆心、半径小于$r$的圆盘内。因此最小圆盘是唯一的。每个$g$把它映成半径为$r$、包含$X$的圆盘，所以$g$固定其圆心。
:::

::: hint exr:ipl-napoleon
设$P$、$Q$、$R$分别为三角形在边$AB$、$BC$、$CA$上的中心，并给$ABC$定向，使得角度为$2\pi/3$的旋转$\rho_P$、$\rho_Q$、$\rho_R$分别把$A \mapsto B$、$B \mapsto C$、$C \mapsto A$映到下一个顶点。乘积$\rho_R \rho_Q \rho_P$的角为$2\pi$且固定$A$，因此它是恒等变换。于是$\rho_Q \rho_P = \rho_R^{-1} = \rho_{R, 4\pi/3}$。由@prop:ipl-rotation-product可知，三角形$PQR$在$P$和$Q$处的角都是$\pi/3$。
:::
