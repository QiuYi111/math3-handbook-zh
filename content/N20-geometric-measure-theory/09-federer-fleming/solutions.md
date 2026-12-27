---
title: 答案与解法
---

## 自我检测

::: answer chk:fefl-opening
1. $\mathbf{M}(T_k') = k \cdot \frac{1}{\sqrt k} = \sqrt k$。又因$\frac{1}{\sqrt k} T_k' = T_k$，所以极限是@ex:curr-spread的流$T$。
2. 切片是$0$。函数$f$在每一段上为常数，所以对$r \ne \frac jk$，切割会分开整段，不会出现新的端点。
3. 在$1$与$5$之间。每个点至少贡献$1$。
:::

::: answer chk:fefl-deformation
1. $u = (0.1, 0.2, 0.4)$，且所有$k_i = 0$。第三小的数是$0.4$，所以$\lambda(x) = 0.8$。除以$0.8$得到$\psi(x) = (0.625, 0.75, 1)$，它是上面$x_3 = 1$上的一个点。
2. 集合$\{\lambda < t\}$包含满足$|u_i| < \frac t2$的前$m + 1$个坐标对应的点。它的测度至少为$t^{m+1}$。所以对$s \ge 1$有$|\{\lambda^{-(m+1)} > s\}| \ge \frac1s$，且$\int_1^\infty \frac{ds}{s} = \infty$。
3. $S = 0$，因为$\mathbf{M}(S) \le c \, \varepsilon \, \mathbf{M}(\partial T) = 0$。对整$T$，数$\mathbf{M}(P)$是$\varepsilon^m$的整数倍，且至多为$c \, \mathbf{M}(T)$。若$c \, \mathbf{M}(T) < \varepsilon^m$，则$P = 0$。
:::

::: answer chk:fefl-isoperimetric
1. $\frac{\sqrt{\pi} \, r}{2 \pi r} = \frac{1}{2 \sqrt\pi} \approx 0.282$。它与$r$无关，因为@eq:fefl-isoperimetric两边的量纲都是长度的$m - 1$次幂。
2. 由此得$\mathbf{M}(S) = 0$，所以$T = P + \partial R$。若没有$S = 0$，最后一步只能说明$T = \partial R + S$。
3. 整个序列弱收敛于$0$，因为各个圆离开每个紧集。不存在有限的网。取紧支形式$\omega$，满足$\lVert \omega \rVert \le 1$、$\lVert d\omega \rVert \le 1$和$a = [\![S]\!](\omega) > 0$，并沿$T_j$移动它。当$j$充分大时，有限多个紧支流$P_i$在移动后的形式上的取值为$0$。所以由@eq:curr-flat-bound得$\mathbf{F}_{\mathbb{Z}}(T_j - P_i) \ge a$。
:::

::: answer chk:fefl-slices-bv
1. 由$x_1$，对$0 < y < 3$，切片是$[\![(y, \frac43 y)]\!]$，其他地方为$0$，积分为$3$。由$x_2$，对$0 < y < 4$，切片是$[\![(\frac34 y, y)]\!]$，积分为$4$。两者都不超过$\mathbf{M}(T) = 5$。
2. 对于$x_1$和$0 < y < 1$，是$\{y\} \times [0, 1]$上的勒贝格测度。对于$x_2$，是$0$，因为$T(\varphi \, dx^2) = 0$对所有$\varphi$成立。
3. 边界是$0$，$\nu$是长度测度的像。它在$(-1, 1)$上有密度$\frac{2}{\sqrt{1 - y^2}}$。不成立：当$y \to 1$时，以$y$为中心、半径为$r = 1 - y$的区间测度为$2 \arccos(1 - 2r)$，约为$4 \sqrt r$。这个测度除以$2r$后趋于无穷大。
:::

::: answer chk:fefl-rectifiable-slices
1. 沿$x_1$的切片分散在多条线段上，因此假设不成立。在证明中，这体现为@lem:fefl-graphs：没有任何可数个图能承载这些切片。因此第一步找不到集合$E$。
2. 第一步中的集合存在，第二步给出切向方向。第三步中重数为$\theta = \frac12$，不是整数。
3. 当$z$相等时，两个测试值的差为$z |x - x'|$。当$z$和$z'$不同时，多出一项$(z - z') \frac \rho2$，且@eq:fefl-graph不成立。
:::

::: answer chk:fefl-compactness
1. 极限是$[\![2]\!]$。质量从$3$降到$1$，因此损失了质量$2$。
2. @thm:fefl-boundary-rectifiability对于$T = [\![E]\!]$和$m = n$。
3. 维数$1$时的证明表明：对每个$x$，$\mu(\{x\})$都是整数。这里是$p$处的值，为$\frac12$。
:::

::: answer chk:fefl-plateau
1. 只有$2 [\![p, q]\!]$。它由形式@exr:fefl-segment校准化，因此质量最小。另一个极小化子的支撑集位于从$p$到$q$的线段上（@exr:fefl-hull）。两者之差是一条直线上具有紧支撑的$1$维循环，因此由@cor:curr-constancy可知它为$0$。
2. 像$p_\# T_j$也必须是$S$的填充。它的边界是$p_\# S$，而这等于$S$，因为$p$固定了$\operatorname{supp} S$。
3. 圆柱面的面积是$2 \pi \cdot 0.5 = 3.142$，圆盘的面积是$6.283$。悬链面在三者中面积最小。
:::

::: answer chk:fefl-calibrations
1. 第一个是闭的，但共质量（comass）为$2$，所以不是校准形式。第二个是校准形式：$d\phi = -\sin(x_1) \, dx^1 \wedge dx^1 \wedge dx^2 = 0$，其共质量为$|\cos x_1| \le 1$。
2. 设面积分别为$a$和$a'$。则$T(dx^1 \wedge dx^2) = a - a'$，它小于$\mathbf{M}(T) = a + a'$。所以$T$对这个形式不是校准的。不过它是质量极小的。投影$p$到平面不会增加质量。对$\partial T$的任一填充$T'$，电流$p_\# T' - T$是平面内最高维的、具有紧支撑的循环，因此为$0$。故$\mathbf{M}(T) \le \mathbf{M}(T')$。
3. $\langle Jv, w \rangle = \langle \partial_{y_1}, w \rangle = \cos \alpha$。值$1$需要$\alpha = 0$，此时平面是复平面。
:::

::: answer chk:fefl-computing
1. 设盒子为$[0, 3]^3$。位于高度$z$处的水平正方形，相对于向上法向量得到$w = -1 + \frac23 z$。在位置$x$处与$x$轴垂直的正方形，相对于法向量$e_1$得到$w = \frac12 - \frac13 x$，对$y$同理。对每个立方体，三个差值分别为$\frac23$、$-\frac13$和$-\frac13$，其和为$0$。所有值的绝对值至多为$1$。在上表面$w = 1$，在下表面$w = -1$，因此$\sum_e w_e c_e = 9 + 9 = 18$。
2. $p = c$，$q = 0$，其和为$\sum_e c_e$。
3. 取$y_0 = y_2 = -1$以及所有其他$y_s = 0$。三角形$0, 1, 2$用一条边替代从$0$经$1$到$2$的路径，三角形$2, 3, 4$则从$2$到$4$做同样的替代。新路径是$0 \to 2 \to 4 \to 0$。
:::

## 练习题

::: solution exr:fefl-short
1. $\mathbf{M}(T_k) = k \cdot \frac1k = 1$。两个$2k$端点不同，所以$\mathbf{M}(\partial T_k) = 2k$。
2. 对于$\omega = \omega_1 \, dx + \omega_2 \, dy$
$$ T_k(\omega) = \sum_{j=1}^k \int_0^{1/k} \omega_1(x, \tfrac jk) \, dx \to T(\omega) = \int_0^1 \omega_1(0, y) \, dy . $$
这里$\omega_1(x, \frac jk) = \omega_1(0, \frac jk) + O(\frac1k)$，其余部分是黎曼和。极限落在线段$\{0\} \times [0, 1]$上，其质量$\lVert T \rVert$等于长度，方向为$\vec{T} = e_1$。
3. 不对。线段上每一点的切向量都是$e_2$，而可整流流$\vec{T}$几乎处处是集合的切向量。质量有界，但边界的质量无界。
:::

::: solution exr:fefl-triangle
设 $\phi = dx^1 \wedge dx^2$，并将 $\Delta$定向，使得 $[\![\Delta]\!](\phi) = a$。

1. 电流$[\![\Delta]\!]$对$\phi$是校准的，质量为$a$。应用@prop:fefl-calibration。

2. 假设$\mathbf{M}(T) = a$。则$T$对$\phi$也是校准的，所以$\vec{T} = e_1 \wedge e_2$几乎处处成立。令$N = T \llcorner x_3^2$。由@eq:curr-product-rule，
$$ \partial N = (\partial T) \llcorner x_3^2 - T \llcorner (2 x_3 \, dx^3) = 0 . $$
第一项是$0$，因为$\partial T$位于平面$x_3 = 0$中。第二项是$0$，因为$\langle dx^3 \wedge \alpha, e_1 \wedge e_2 \rangle = 0$对每个余向量$\alpha$成立。所以$N$是一个带紧支撑的循环，且$N = \partial R$由@cor:curr-cone得出。由于$d\phi = 0$，
$$ 0 = R(d\phi) = N(\phi) = \int x_3^2 \, d\lVert T \rVert . $$
所以$\lVert T \rVert$位于平面上，而$\operatorname{supp} T$在其中。这与假设相矛盾。
:::

::: solution exr:fefl-segment
设 $e = \frac{q - p}{|q - p|}$ 和 $\phi = \sum_i e_i \, dx^i$。此形式是闭合的，其余量为 $|e| = 1$，且 $[\![p, q]\!](\phi) = \langle e, q - p \rangle = |q - p| = \mathbf{M}([\![p, q]\!])$。

设$\phi = \sum_i a_i \, dx^i$（其中$a_i$为常数）为另一个这样的形式。则$|a| \le 1$，且$\langle a, e \rangle = 1$。由柯西–施瓦茨不等式的等号情形，$a = e$。所以只有一个。
:::

::: solution exr:fefl-polygon
设$E_k$是$S$与$P_k$之间的区域。则$[\![S]\!] - [\![P_k]\!] = \partial [\![E_k]\!]$。这个多边形由$k$个三角形组成，每个三角形面积为$\frac12 \sin \frac{2\pi}{k}$。所以
$$ \mathbf{F}_{\mathbb{Z}}([\![S]\!] - [\![P_k]\!]) \le \pi - \frac k2 \sin \frac{2\pi}{k} \to 0 . $$
当$k = 6$时，界为$\pi - \frac{3 \sqrt3}{2} \approx 0.544$。圆与多边形只在$6$个点相交，所以$\mathbf{M}([\![S]\!] - [\![P_6]\!]) = 2\pi + 6 \approx 12.28$。两条曲线彼此靠近，但质量看不出这一点。
:::

::: solution exr:fefl-curve-grid
设$N$为满足$N \ge \frac \ell\varepsilon$的最小整数，因此$N \le \frac \ell\varepsilon + 1$。在$a = x_0, x_1, \dots, x_N = b$处把曲线切成$N$段，每段长度至多为$\varepsilon$。设$v_i$为距$x_i$最近的格点。则$v_i - x_i$的每个坐标绝对值至多为$\frac \varepsilon2$，且$|v_i - x_i| \le \frac{\varepsilon}{\sqrt2}$。

*边。* 对$x_i - x_{i-1}$，各坐标绝对值之和至多为$\sqrt2 \, \varepsilon$。因此对$v_i - v_{i-1}$，它至多为$(\sqrt2 + 2) \, \varepsilon < 4 \varepsilon$。它是$\varepsilon$的整数倍，所以至多为$3 \varepsilon$。因此存在一条沿边从$v_{i-1}$到$v_i$的路径$Q_i$，长度至多为$3 \varepsilon$。令$P = \sum_i Q_i$，则$\mathbf{M}(P) \le 3 \varepsilon N \le 3 (\ell + \varepsilon)$。

*回路。* 设$L_i$为闭曲线：沿第$i$段走到$x_i$，再到$v_i$，沿$Q_i$回到$v_{i-1}$，最后走到$x_{i-1}$。其长度至多为$\varepsilon + \sqrt2 \, \varepsilon + 3 \varepsilon < 6 \varepsilon$。我们取$Q_i$在以$v_{i-1}$和$v_i$为对角顶点的矩形内。则$L_i$的所有点到$x_i$的距离至多为$\varepsilon + \frac{\varepsilon}{\sqrt2} < 2 \varepsilon$。因此以该点为顶点、以$L_i$为底的锥面$R_i$满足$\partial R_i = L_i$和$\mathbf{M}(R_i) \le \frac12 \cdot 2 \varepsilon \cdot 6 \varepsilon = 6 \varepsilon^2$。对$R = \sum_i R_i$求和得$\mathbf{M}(R) \le 6 \varepsilon^2 N \le 6 \varepsilon (\ell + \varepsilon)$。

*求和。* 在$\sum_i L_i$中，对$0 < i < N$，$x_i$与$v_i$之间的线段两两相消。因此$\partial R = T + [\![b, v_N]\!] - [\![a, v_0]\!] - P$，且
$$ T = P + \partial R + S , \qquad S = [\![a, v_0]\!] - [\![b, v_N]\!] , \qquad \mathbf{M}(S) \le \sqrt2 \, \varepsilon . $$
最后一个界对$a \ne b$的形式为$c \, \varepsilon \, \mathbf{M}(\partial T)$。另两个多出一项$\varepsilon$。这只在$\ell < \varepsilon$时才有影响：短曲线可能穿过两个角之间的中线，此时$P$是一整条边。在@thm:fefl-deformation中，网格处于良好位置，避免了这种情况。
:::

::: solution exr:fefl-centers
当$0 \le t \le 1$时，集合$\{\lambda < t\}$是边长为$t$的立方体。所以$\lambda$在$[0, 1]$上的密度为$n t^{n-1}$，且对$k < n$，$\lambda^{-k}$的平均值为$\int_0^1 n \, t^{n-1-k} \, dt = \frac{n}{n - k}$。

1. 对于$n = 2$和$k = 1$来说，这是$2$。
2. 对于$k = n - 1$来说是$n$。
3. 它是无穷大。将长度放大为$\frac1\lambda$倍的映射，可以把$n$维质量放大$\lambda^{-n}$倍；无论网格如何放置，对一般电流，这个积分都不可能对所有电流都有限。必然如此。立方体边界的$\mathcal{H}^n = 0$，所以由@thm:curr-absolute，其上唯一的$n$维法向电流是$0$。推向边界会丢失整个电流。扫出的$R$是$n + 1$维的，因此也是$0$，不能替代丢失的部分。
:::

::: solution exr:fefl-dust
$\mathbf{M}(T_k) = k^2 \cdot k^{-2} = 1$. 对于$k \ge 2$，线段是互不相交的，因为$k^{-2} < \frac1k$。所以$\mathbf{M}(\partial T_k) = 2k^2$，且这对$k = 1$也成立。对于$\omega = \omega_1 \, dx + \omega_2 \, dy$
$$ T_k(\omega) = \sum_{i,j=1}^k \int_0^{k^{-2}} \omega_1( \tfrac ik + t, \tfrac jk ) \, dt \to \int_{[0, 1]^2} \omega_1 \, dx \, dy , $$
因为$k^{-2} \omega_1(\frac ik, \frac jk)$之和是黎曼和，其余部分是$O(k^{-2})$。极限是@ex:curr-spread的流动，它不是可整流的。所有重数都是$1$，但边界的质量不有界，而闭包定理需要这个界。
:::

::: solution exr:fefl-annulus
设$\phi = dx^1 \wedge dx^2$，设$p$为到平面的投影，设$D_r$是半径为$r$的圆盘。

1. 对于平面中的$A = \{1 \le |x| \le 2\}$，已证$\partial [\![A]\!] = [\![S_2]\!] - [\![S_1]\!]$和$[\![A]\!](\phi) = 3 \pi = \mathbf{M}([\![A]\!])$。因此$[\![A]\!]$是校准的且质量最小。设$T$是另一个质量最小的填充。由@prop:fefl-calibration可知，它针对$\phi$是校准的，而@exr:fefl-triangle的论证表明$\operatorname{supp} T$位于该平面内。则$T - [\![A]\!]$是$\mathbb{R}^2$中带有紧支撑的$2$维闭链。由@cor:curr-constancy可知它等于$0$。

2. 现行$[\![D_2]\!] + [\![D_1]\!]$在$D_1$上的重数为$2$，在环上的重数为$1$。它的质量是$4 \pi + \pi = 5 \pi$，这也等于$\phi$在它上的值。所以它是校准的，并且用同样的论证可知它是唯一的极小元。
:::

::: solution exr:fefl-hull
若$\partial T = 0$，则$0$为填充，所以$T = 0$，且$\operatorname{supp} T = \varnothing \subset C$。于是设$\partial T \ne 0$。此时$C$紧致且非空。给定$T$，由$E$、$\theta$和$\tau$确定。

1. 设$x \in \operatorname{supp} T \setminus C$。由严格分离，存在单位向量$e$和数$a$，使得对$z \in C$和$\langle e, x \rangle > a$都有$\langle e, z \rangle \le a$。集合$\{f > 0\}$是$x$的邻域，因此对$\lVert T \rVert$有正测度。

2. 映射$p$是到半空间$\{f \le 0\}$的最近点映射。它的Lipschitz常数为$1$，且固定$C$，所以$p_\# T$是$\partial T$的整填充。在$\{f \le 0\}$上它是恒等映射。在$\{f \ge 0\}$上它是$z \mapsto Pz + ae$，其中线性映射为$Pv = v - \langle v, e \rangle e$。设$x \in E$满足$f(x) > 0$，设$V = T_xE$，并设$g = \nabla^E f(x)$为$e$到$V$的投影。取$V$的一组标准正交基$v_1, \dots, v_m$，其中$g = |g| v_1$。则对$i \ge 2$有$Pv_i = v_i$，而$Pv_1 = v_1 - |g| e$与这些$v_i$正交，长度为$\sqrt{1 - |g|^2}$。因此$|\Lambda_m P \, \tau| = \sqrt{1 - |g|^2}$，并且由@eq:curr-rectifiable-image得到
$$ \mathbf{M}(p_\# T) \le \int_{E \cap \{f \le 0\}} \theta \, d\mathcal{H}^m + \int_{E \cap \{f > 0\}} \sqrt{1 - |\nabla^E f|^2} \; \theta \, d\mathcal{H}^m . $$
由于$\mathbf{M}(T) \le \mathbf{M}(p_\# T)$，根在$E \cap \{f > 0\}$上几乎处处为$1$。所以那里有$\nabla^E f = 0$。

3. 对$s > 0$，按$f$的切片等于按$f^+ = \max(f, 0)$的切片。在$\{f > 0\}$上有$\nabla^E f^+ = \nabla^E f$，在$E$的其余部分几乎处处有$\nabla^E f^+ = 0$。由@prop:curr-integral-slices（取$f^+$），得$\int_0^\infty \mathbf{M}(\langle T, f, s \rangle) \, ds = \int_E |\nabla^E f^+| \, \theta \, d\mathcal{H}^m = 0$。所以对几乎每个$s > 0$都有$\langle T, f, s \rangle = 0$，于是
$$ \partial( T \llcorner \{f \le s\} ) = (\partial T) \llcorner \{f \le s\} + \langle T, f, s \rangle = \partial T . $$
所以$T \llcorner \{f \le s\}$是$\partial T$的一个积分填充。它的质量是$\mathbf{M}(T) - \lVert T \rVert(\{f > s\})$，对于小的$s$，小于$\mathbf{M}(T)$。这是一矛盾。因此，每个质量最小化电流的支撑集包含在其边界的支撑集的凸包中。
:::

::: solution exr:fefl-catenoid
`plateau`中的程序`Catenoid`在给定$c$时返回$h$和面积；`Root`用二分法求$c$。

| $h$ | $c$ | 面积 |
| --- | --- | --- |
| $0.5$ | $0.9675$ | $3.108$ |
| $1.0$ | $0.8483$ | $5.992$ |
| $1.1$ | $0.8046$ | $6.512$ |
| $1.2$ | $0.7451$ | $7.000$ |
| $1.3$ | $0.6416$ | $7.440$ |

这些圆盘有$2 \pi = 6.283$。两者的面积在$h = 1.0554$处相等。

对于最大距离，取$t = \frac{h}{2c}$。该方程给出$c = \frac{1}{\cosh t}$，因此$h = \frac{2t}{\cosh t}$。导数是$0$，其中$t \tanh t = 1$；其解为$t = 1.1997$。所以最大距离是$1.3255$。对较小的$h$，有两个解，其中较小的$t$对应较大的$c$。
:::

::: solution exr:fefl-omega
1. 形式$\alpha_j = dx^j \wedge dy^j$可交换，且其平方为$0$。所以$\frac12 \Omega^2 = \sum_{j < k} \alpha_j \wedge \alpha_k$。在$\mathbb{C}^2$中，它是$dx^1 \wedge dy^1 \wedge dx^2 \wedge dy^2$，即体积形式。在$\mathbb{C}^3$中，它是三项$\alpha_1 \wedge \alpha_2$、$\alpha_1 \wedge \alpha_3$和$\alpha_2 \wedge \alpha_3$的和。它们至多相差一个符号，但彼此是不同的基形式，因此欧几里得范数为$\sqrt3$。由@thm:fefl-wirtinger可知，共质量为$1$。

2. 这四个向量是标准正交的。含$\alpha_3$的项含$dy^3$，而它在四个向量上均为$0$。第一项的值为$\cos \alpha$。所以该值为$\cos \alpha$，只有当$\alpha = 0$时它才等于$1$，此时平面为$\mathbb{C}^2 \times \{0\}$。
:::

::: solution exr:fefl-lines
两个圆盘交于一点，所以这两个流的质量都是$2 \pi$。在$D_1$上形式$\Omega$等于$dx^1 \wedge dy^1$，在$D_2$上它等于$dx^2 \wedge dy^2$。所以$([\![D_1]\!] + [\![D_2]\!])(\Omega) = 2 \pi$，且其和由$\Omega$校准。

对于差值，设$\Omega' = dx^1 \wedge dy^1 - dx^2 \wedge dy^2$。等距映射$(z, w) \mapsto (z, \overline{w})$将$\Omega$映到$\Omega'$，所以$\Omega'$也是一个校准。它在$[\![D_1]\!] - [\![D_2]\!]$上的值为$\pi + \pi = 2 \pi$。

支撑集$D_1 \cup D_2$在$0$附近不是曲面。在曲面中，$0$的任意小邻域在去掉$0$后仍连通。而$0$的每个小邻域都会分裂为属于$D_1$和$D_2$的两部分。所以质量最小化的流可以有$2$余维的交叉。
:::

::: solution exr:fefl-code
取`Box(2, 2, 2)`以及三个面上的链$c$，每个面上有四个正方形。`Least`返回$12$，即$c$本身的质量。

在证明中，设$i \in \{1, 2, 3\}$。与$e_i$正交的$c$的所有正方形都位于同一个面上，且对$e_i$有相同的符号$\sigma_i$。设$w^i$在每个与$e_i$正交的盒子面上等于$\sigma_i$，而对方块的其他面等于$0$。它是一个常数形式，度量沿$e_i$方向的投影。它满足$D^{\mathsf T} w^i = 0$，因为每个立方体有两个这样的面，符号相反。如@prop:fefl-grid第1部分所述，与$e_i$正交的$c + Dy$的正方形总质量至少为$\sum_e w^i_e c_e = 4$。三个方向合起来至少给出$12$。

立方体的三个相对面配上正确的符号，有相同的边界，质量也都是$12$。所以极小元不唯一。
:::

::: solution exr:fefl-unimodular
$D$的每个块都具有与$D$相同的性质。所以只需证明，这种类型的方阵$A$的行列式为$0$、$1$或$-1$。我们对阶数作归纳。阶数为$1$时，行列式就是该元素本身。阶数更大时有三种情形。

- 一行$A$是$0$。然后$\det A = 0$。
- 一行中除了$0$外只有一个元素。沿此行展开。因此$\det A$等于$\pm 1$乘以一个相同类型的较小行列式。
- 每行有一个$1$和一个$-1$。因此各行之和为$0$，于是$\det A = 0$。

设$A$是非奇异的方块，设$b$为整数。由Cramer法则$x_i = \frac{\det A_i}{\det A}$，其中$A_i$是把第$i$列换成$b$得到的矩阵。分子是整数，分母为$\pm 1$。所以$x$是整数。线性规划的角点满足这类方程，这也是@prop:fefl-grid第2部分的另一个理由。
:::

::: solution exr:fefl-closure-one
设$K = \sup_j ( \mathbf{M}(T_j) + \mathbf{M}(\partial T_j) )$。

1. 将每条边$F$按多重性$p_F$替换为$|p_F|$条方向与$p_F$符号一致的平行箭头。在每个顶点处，$\partial P$的系数等于指向该顶点的箭头数量减去从该顶点出发的箭头数量。若$\partial P \ne 0$，则从一个具有负系数的顶点开始，沿未使用的箭头持续前进，直到无法继续为止。这条路径只能在具有正系数的顶点处终止。移除该路径。边界质量减少$2$，其余部分仍为这种链结构。经过$\frac12 \mathbf{M}(\partial P)$步后，边界变为$0$。此后，所有沿未使用箭头前进的路径都将回到起点，我们移除闭合路径，直至没有箭头剩余。每条箭头都被使用一次，因此所有路径的总长度为$\sum_F |p_F| \varepsilon = \mathbf{M}(P)$。

2. 由@thm:fefl-deformation（取$\varepsilon = \frac1j$）及其后的注记，得$T_j = P_j + \partial R_j + S_j$，且$\mathbf{M}(R_j) + \mathbf{M}(S_j) \le \frac{cK}{j} \to 0$。所以$P_j \to T$也弱收敛。所有$P_j$都在同一个球内，且$\mathbf{M}(P_j) + \mathbf{M}(\partial P_j) \le K'$，其中$K' = cK$。由第1部分，$P_j$是至多$\frac12 K'$条路径与闭路径$\gamma_{j,1}, \gamma_{j,2}, \dots$之和，其中$\ell_{j,1} \ge \ell_{j,2} \ge \dots$。用常值路径补齐这两个列表。由于$\sum_i \ell_{j,i} \le K'$，有$\ell_{j,i} \le \frac{K'}{i}$。

把每条路径在$[0, 1]$上按常速参数化。所有这些映射的Lipschitz常数都是$K'$，且取值都在同一个球内。由@thm:asc-arzela-ascoli和对角线序列，可设对每个$i$，映射$\gamma_{j,i}$一致收敛到Lipschitz映射$\gamma_i$。对其余各条路径，我们也可作同样的假设。由于有一致的Lipschitz常数，一致收敛推出$[\![0, 1]\!]$所对应像的弱收敛。由@eq:curr-homotopy和@eq:curr-affine-homotopy，差是某个流的质量至多为$K' \sup |\gamma_{j,i} - \gamma_i|$的边界加上两端的两条短线段。

3. 设$\gamma$为经过点$x_0$、长度为$\ell$的闭路径，设$L_\omega$是$\omega$的一个Lipschitz常数。常系数形式是某个函数的外微分，所以它沿$\gamma$的积分为$0$。减去常值形式$\omega(x_0)$：
$$ \Big| \int_\gamma \omega \Big| = \Big| \int_\gamma \big( \omega - \omega(x_0) \big) \Big| \le L_\omega \, \ell^2 . $$
所以具有$i > N$的闭合路径最多贡献
$$ L_\omega \sum_{i > N} \ell_{j,i}^2 \le L_\omega \, \ell_{j,N+1} \, K' \le \frac{L_\omega K'^2}{N + 1} $$
对每个$j$。$\gamma_i$的长度至多为$\liminf_j \ell_{j,i}$。由关于求和的Fatou引理，$\sum_i \operatorname{length}(\gamma_i) \le K'$，而对极限的尾部也有同样的界。

*结束。* 设$T'$为至多$\frac12 K'$条路径的极限与所有$[\![\gamma_i]\!] = \gamma_{i\#} [\![0, 1]\!]$之和。该和在质量意义下收敛。由第3部分可知，$j \to \infty$与$N \to \infty$的极限可以交换，因此有$P_j \to T'$和$T = T'$。由@prop:curr-rectifiable-image可知，每一项都是可求长的，所以$T$是可求长的。$\gamma_i$是闭的，因此$\partial T$是其余路径的有限多个端点（带符号）之和。所以$T$是整的。

小闭路径只有在它们的数目和总长度都保持较大时才能消失。但长度为$\ell$的闭路径只以$\ell^2$计入，这正是它们在极限中消失的原因。
:::

::: solution exr:fefl-two-fillings
1. 设$A$是由满足$\langle T, x_3, t \rangle = 0$的$t \in (0, h)$组成的集合，并假设$A$不是零集。那么存在$t \in A$，使得$T_1 = T \llcorner \{x_3 \le t\}$是正常的。它的边界是$(\partial T) \llcorner \{x_3 \le t\}$，即带符号的较小圆。所以$T - T_1$填充较大的圆。由校准$\pm dx^1 \wedge dx^2$可知，水平面内单位圆的填充质量至少为$\pi$。所以$\mathbf{M}(T) = \mathbf{M}(T_1) + \mathbf{M}(T - T_1) \ge 2 \pi$，矛盾。

2. 设$T_s = T \llcorner \{ |x_3 - \frac h2| < s \}$在$0 < s < \frac h2$时成立，设$\ell(s)$为位于$\frac h2 + s$和$\frac h2 - s$处的切片的质量之和。对几乎所有的$s$，这些切片是$1$维的整电流，且$\partial T_s$是它们的差。它们是循环，因为$\partial T$位于平面$x_3 = 0$和$x_3 = h$内。由@thm:fefl-isoperimetric知，它们有填充，其质量之和至多为$c^2 \ell(s)^2$。若用这些填充之差代替$T_s$，就得到$S_h$的另一个填充。由于$T$的质量最小，
$$ g(s) \le c^2 \, \ell(s)^2 . $$
由@thm:curr-slicing，对几乎每个$s$有$\ell(s) \le g'(s)$。由第1部分，$\ell > 0$几乎处处成立，所以当$s > 0$时$g(s) \ge \int_0^s \ell > 0$。因此$\frac{g'}{\sqrt g} \ge \frac1c$，这意味着$(\sqrt g)' \ge \frac{1}{2c}$几乎处处成立。函数$\sqrt g$递增，所以它的增长至少是其导数的积分。因此$\sqrt{g(s)} \ge \frac{s}{2c}$，从而$\delta = \frac{1}{4c^2}$。

3. 设$H$为这样的$h > 0$组成的集合：两个圆盘连同它们的质量$2\pi$是最小化质量的。

*$H$非空，且有下界$1$。* 当$h < 1$时，圆柱的面积为$2 \pi h < 2 \pi$，所以$h \notin H$。设$h \notin H$。由@thm:fefl-plateau知，存在质量最小的填充$T$，且$\mathbf{M}(T) < 2\pi$。对$s \to \frac h2$应用第2部分，得到$\frac{\delta h^2}{4} \le 2 \pi$。所以每个$h > \sqrt{8 \pi / \delta}$都属于$H$。

*$H$有最小元素。* 设$h_j \in H$且$h_j \to h > 0$。对应$h_j$的圆盘弱收敛到对应$h$的圆盘。由@cor:fefl-limits知这些圆盘最小化质量，所以$h \in H$。因此$H$在$(0, \infty)$中是闭的，并且它有最小元素$h_0 \ge 1$。

*两个填充。* 取满足$h_j \to h_0$的$h_j < h_0$，并设$T_j$为$S_{h_j}$的最小质量填充。由于$h_j \notin H$，有$\mathbf{M}(T_j) < 2\pi$。其支撑位于圆的凸包内，因此都在同一个球内。由@thm:fefl-compactness，一个子列收敛到整电流$T$，且$\partial T = S_{h_0}$。由@cor:fefl-limits可知，它最小化质量，并且$\mathbf{M}(T_j) \to \mathbf{M}(T)$。由于$h_0 \in H$，有$\mathbf{M}(T) = 2\pi$。

设$A$是这个球内的闭集$\{ |x_3 - \frac{h_0}{2}| \le \frac{h_0}{4} \}$。当$j$很大时，它包含$\operatorname{supp} T_j$中满足$|x_3 - \frac{h_j}{2}| < \frac{h_0}{8}$的部分。所以由第2部分得$\lVert T_j \rVert(A) \ge \frac{\delta h_0^2}{64}$。由@exr:curr-semicontinuity可得$\lVert T_j \rVert \to \lVert T \rVert$弱*收敛，而@prop:hcov-weak-limits的第2部分给出
$$ \lVert T \rVert(A) \ge \limsup_j \lVert T_j \rVert(A) \ge \frac{\delta h_0^2}{64} > 0 . $$
两个圆盘在$A$中没有质量。因此$T$是$S_{h_0}$的另一个填充，其质量最小，为$2 \pi$。
:::

::: solution exr:fefl-lean
Mathlib 用行与列的单射选择来定义`IsTotallyUnimodular`，而`isTotallyUnimodular_iff_fintype`则去掉了“单射”二字。引理`fromRows_one_isTotallyUnimodular_iff`说明单位矩阵的行可以相加。伴随矩阵的一个元素是这类行的行列式，所以它是$0$或$\pm 1$。矩阵$A$的行列式为$\pm 1$，其逆矩阵也是。

```lean
import Mathlib.LinearAlgebra.Matrix.Determinant.TotallyUnimodular
import Mathlib.LinearAlgebra.Matrix.NonsingularInverse

open Matrix

/-- An entry of the adjugate is a minor of `A` with the rows of `1` added. -/
theorem adjugate_mem {n : Type*} [Fintype n] [DecidableEq n]
    {A : Matrix n n ℤ} (hA : A.IsTotallyUnimodular) (i j : n) :
    A.adjugate i j ∈ Set.range SignType.cast := by
  have hB := (fromRows_one_isTotallyUnimodular_iff A).mpr hA
  have h : A.updateRow j (Pi.single i 1) =
      (fromRows A (1 : Matrix n n ℤ)).submatrix
        (fun k => if k = j then Sum.inr i else Sum.inl k) id := by
    ext k l
    by_cases hk : k = j
    · have h1 : (1 : Matrix n n ℤ) i l = if i = l then 1 else 0 :=
        Matrix.one_apply
      simp [hk, h1, Pi.single_apply, eq_comm]
    · simp [hk]
  rw [adjugate_apply, h]
  exact (isTotallyUnimodular_iff_fintype _).mp hB n _ _

theorem inv_entries {n : Type*} [Fintype n] [DecidableEq n]
    {A : Matrix n n ℤ} (hA : A.IsTotallyUnimodular) (hd : A.det ≠ 0)
    (i j : n) : A⁻¹ i j = 0 ∨ A⁻¹ i j = 1 ∨ A⁻¹ i j = -1 := by
  obtain ⟨s, hs⟩ := (isTotallyUnimodular_iff_fintype A).mp hA n id id
  obtain ⟨t, ht⟩ := adjugate_mem hA i j
  rw [submatrix_id_id] at hs
  have hu : A.det = 1 ∨ A.det = -1 := by
    rw [← hs] at hd ⊢
    cases s <;> simp at hd ⊢
  have h1 : Ring.inverse A.det * A.det = 1 :=
    Ring.inverse_mul_cancel _ (Int.isUnit_iff.mpr hu)
  have h2 : Ring.inverse A.det = 1 ∨ Ring.inverse A.det = -1 := by
    generalize Ring.inverse A.det = r at h1 ⊢
    rcases hu with h | h <;> rw [h] at h1 <;> omega
  have h3 : A⁻¹ i j = Ring.inverse A.det * A.adjugate i j := by
    rw [inv_def]
    rfl
  rw [h3, ← ht]
  rcases h2 with h | h <;> rw [h] <;> cases t <;> simp
```
:::

::: solution exr:fefl-lagrangian
设$v_1, \dots, v_m$在$\mathbb{R}^{2m}$中正交归一，并设$A$是以这些向量为列的复$m \times m$矩阵。则$\langle dz_1 \wedge \dots \wedge dz_m, v_1 \wedge \dots \wedge v_m \rangle = \det A$，所以$\langle \phi, v_1 \wedge \dots \wedge v_m \rangle = \operatorname{Re} \det A$。

*校准。* 对列在$\mathbb{C}$上应用格拉姆-施密特过程。它从每一列减去前面各列的线性组合，这不改变行列式。新的列$w_j$关于埃尔米特积两两正交，且$|w_j| \le |v_j| = 1$。以这些列为列的矩阵$W$满足$|\det W|^2 = \det(W^* W) = \prod_j |w_j|^2$。所以$|\det A| = \prod_j |w_j| \le 1$，并且$\operatorname{Re} \det A \le 1$。形式$\phi$的系数为常数，所以它是闭的。

*等号情形。* 设$\operatorname{Re} \det A = 1$。由于$|\det A| \le 1$，我们有$\det A = 1$，并且所有$|w_j| = 1 = |v_j|$。列$v_j$是$w_j$与一个正交向量之和，所以$w_j = v_j$。因此$v_j$关于埃尔米特积正交归一。所以$A$是酉矩阵，满足$\det A = 1$，并且$V = A(\mathbb{R}^m)$保持$Ae_1, \dots, Ae_m$的定向。

反过来，设$U$是酉矩阵，满足$\det U = 1$和$V = U(\mathbb{R}^m)$。实内积是埃尔米特积的实部。所以$U$的列是$V$的正交归一基，且$\phi$的值为$\operatorname{Re} \det U = 1$。

关于$\phi$被校准的电流称为*特殊拉格朗日电流*。Harvey 和 Lawson 在@harveylawson1982中引入了它们。
:::
