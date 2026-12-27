---
title: 主特征值
---

## 漂移

一滴墨水位于通道中，水流向右流动，速度为$b$。通道两端的壁吸收墨水。很长时间后，墨水的量按$e^{-\lambda t}$衰减。衰减有多快？

::: example ex:eei-drift (区间上的漂移)
设$Lu = -u'' + bu'$是$(0, 1)$上的算子，其中$b$为常数。令$u = e^{bx/2} v$。则$Lu = e^{bx/2} \big( -v'' + \frac{b^2}{4} v \big)$。因此，$Lu = \lambda u$与$u(0) = u(1) = 0$等价于$-v'' = \big( \lambda - \frac{b^2}4 \big) v$，并且
$$ \lambda_k = k^2 \pi^2 + \frac{b^2}{4} , \qquad u_k = e^{bx/2} \sin k \pi x . $$ {#eq:eei-drift}
当$b = 4$时，第一个值是$\pi^2 + 4 = 13.8696$，其中$u_1 = e^{2x} \sin \pi x > 0$。漂移把墨水推向墙壁，因此它消失得更快（@fig:eei-principal）。
:::

::: figure fig:eei-principal {fig=n11-eei-principal width=0.8}
$-u'' + bu'$在$(0, 1)$上关于$b = 0$、$4$和$12$的正特征函数，最大值为$1$。特征值分别是$9.870$、$13.87$和$45.87$。
:::

在一维中，变换未知函数可以消去漂移。在平面中，只有当$b$是梯度时才行（@exr:eei-gradient-drift）。有旋的漂移会产生另一种效果。

::: example ex:eei-rotation (搅拌)
设$U$为单位圆盘，且$Lu = -\Delta u + \beta \, \partial_\theta u$，其中$\partial_\theta = x \partial_y - y \partial_x$是沿圆周的导数。属于@thm:psv-disc的函数$u = J_m(j_{m,k} r) \, e^{\pm i m \theta}$满足$-\Delta u = j_{m,k}^2 u$和$\partial_\theta u = \pm i m u$。因此，特征值为
$$ \lambda = j_{m,k}^2 \pm i \beta m , \qquad m \ge 0 , \ k \ge 1 . $$ {#eq:eei-rotation}
当$\beta \ne 0$时，只有满足$m = 0$的是实数。最小实部属于$j_{0,1}^2 = 5.783$。这个数是实数，它的特征函数$J_0(j_{0,1} r)$为正，且不依赖于$\beta$（@fig:eei-complex）。
:::

::: figure fig:eei-complex {fig=n11-eei-complex width=0.95}
复平面上的特征值。(a) 单位圆盘中的$-\Delta + \beta \partial_\theta$，其中$\beta = 6$，来自@eq:eei-rotation。(b) 单位正方形中的$-\Delta + b \cdot \nabla$，其中$b = 60 \, (\frac12 - y, x - \frac14)$，在每个方向用$40$步的网格计算得到。大圆点为主特征值$5.783$和$34.95$。其余所有特征值都在虚线右侧。
:::

这并非偶然。在两个例子中，一个特征值是实数，对应一个正特征函数，并且位于所有其他特征值的左侧。

## 正函数

本节中设$U$有界且连通，边界属于类$C^\infty$，并且设
$$ Lu = -\sum_{i,j=1}^n a_{ij} \, \partial_{ij} u + b \cdot \nabla u + cu $$ {#eq:eei-operator}
是一致椭圆的，其中$a_{ij} = a_{ji}$、$b_i$和$c$属于$C^{0,\gamma}(\bar U)$，$0 < \gamma < 1$。$c$的符号任意。一个复数$\lambda$是$L$的*特征值*，如果存在$\bar U$上的$C^2$类复值函数$u \ne 0$，满足$Lu = \lambda u$在$U$中成立，且$u = 0$在$\partial U$上成立。其中$\nu$是外法向量。

我们说，在$\bar U$上的$C^1$类函数$g$是*严格正的*，如果$g > 0$在$U$中成立，且$g = 0$和$\partial_\nu g < 0$在$\partial U$上成立。根据@cor:emx-positive，$\bar U$上的$C^2$类函数$u$若满足$u \ge 0$和$Lu \ge 0$在$U$中成立、$u = 0$在$\partial U$上成立，则它是$0$或严格正的。这对$c$的每种符号都成立。霍普夫引理在此用到，并在下面第3部分的证明中再次用到。

::: lemma lem:eei-order (严格正函数占优)
设$g$严格为正，设$h$是$\bar U$上的$C^1$类函数，且在$\partial U$上满足$h = 0$。存在一个数$M$，使得$|h| \le M g$在$U$中成立。
:::

::: proof
设$m > 0$是$-\partial_\nu g$在$\partial U$上的最小值。边界光滑，且$\nabla g$一致连续。因此存在$t_0 > 0$，使得每个到$\partial U$距离为$t < t_0$的$x \in U$都可写成$x = y - t \nu(y)$，其中$y \in \partial U$，从$y$到$x$的线段位于$\bar U$中，且在其上$-\nabla g \cdot \nu(y) \ge \frac m2$成立。于是有$g(x) \ge \frac m2 t$和$|h(x)| \le t \max |\nabla h|$。所以在边界附近有$|h| \le \frac2m \max |\nabla h| \, g$。$U$的其他点构成一个紧集，$g$在该紧集上有正的最小值。
:::

在下面的证明中，我们取一个位于$h$上方的倍数$tg$，并把它降低，直到不能再降低。引理说明这是可以做到的。如果$tg - h$仍然严格为正，它还可以继续降低。

::: theorem thm:eei-principal (主特征值)
设$U$和$L$如上所述。

1. 存在$L$的一个实特征值$\lambda_1$，以及与之对应的严格正的特征函数$\varphi_1 \in C^{2,\gamma}(\bar U)$。
2. $\lambda_1$是简单的：对$\lambda_1$的每个特征函数都是$\varphi_1$的倍数，且$(L - \lambda_1) u = \varphi_1$在$\bar U$上没有满足$u = 0$（在$\partial U$上）的$C^2$类解$u$。
3. $L$的每个特征值$\lambda \ne \lambda_1$都满足$\operatorname{Re} \lambda > \lambda_1$。
4. 对另一特征值的特征函数都不满足$\ge 0$在$U$中成立。
:::

数$\lambda_1 = \lambda_1(L)$是$L$的**主特征值**，而$\varphi_1$是*主特征函数*。证明思路：将$L$平移后得到的逆算子把正函数映为严格正函数。我们在正函数集合中寻找逆算子的不动点，Schauder定理保证其存在。其余部分通过与$\varphi_1$作比较来证明。

::: proof
*第1部分。*设$K \ge 0$，且$c + K \ge 0$。把$L$替换为$L + K$时，特征函数不变，而$\lambda$变为$\lambda + K$。因此设$c \ge 0$。

设$X$为在$\bar U$上属于$C^1$类、在$\partial U$上为$0$的函数空间，赋予$C^1(\bar U)$范数。$X$中的有界集在$C^{0,\gamma}(\bar U)$中有界。对$f \in X$，设$Gf \in C^{2,\gamma}(\bar U)$是$L(Gf) = f$在$U$中、在$\partial U$上满足$Gf = 0$（@thm:esc-solvability）的解。由@eq:esc-solvability，$G$把$X$的有界集映为$C^{2,\gamma}(\bar U)$的有界集。由@prop:esc-compact，这些集合在$X$中具有紧的闭包。因此$G \colon X \to X$是线性且紧的。若$f \ge 0$且$f \ne 0$，则$Gf$是严格正的：由@prop:emx-bound，对$-Gf$它是$\ge 0$，并且它不是$0$。因此$f \le g$给出$Gf \le Gg$。

设$P = \{ u \in X : u \ge 0 \}$，设$w$为$Lw = 1$在$U$中、$w = 0$上$\partial U$的解。它属于$P$而不属于$0$。由@lem:eei-order可知存在$M > 0$满足$w \le M \, Gw$。

*因子取太大的情形。* 设$\mu > M$。我们断言，不存在满足$u = \mu \, G(u + w)$的$u \in P$。若有这样的$u$，我们将有$u \ge \mu \, Gw \ge \frac\mu M w$。若$u \ge s w$对某个$s > 0$成立，则$u \ge \mu \, Gu \ge \mu s \, Gw \ge \frac{\mu}{M} s \, w$。因此$u \ge \big( \frac\mu M \big)^k w$对所有$k$成立，这是不可能的。

*大球上的不动点。* 固定$\mu = 2M$，令$S(u) = \mu \, G(u + w)$，其中$u \in P$。对每个$R > 0$，令$P_R = \{ u \in P : \lVert u \rVert \le R \}$，并取$X$的范数。这个集合是闭的、有界的、凸的。映射
$$ S_R(u) = \begin{cases} S(u) , & \lVert S(u) \rVert \le R , \\ R \, S(u) / \lVert S(u) \rVert , & \lVert S(u) \rVert > R , \end{cases} $$
将 $P_R$ 映射到自身。它连续，且其值域的闭包是紧致的，因为 $S(P_R)$ 是紧致的。由 @thm:fred-schauder-fixed-point 知存在 $u_R \in P_R$ 满足 $S_R(u_R) = u_R$。第一种情形被上述结论排除。因此 $u_R = t_R S(u_R)$ 满足 $0 < t_R < 1$，且 $\lVert u_R \rVert = R$。

*极限.* 设 $v_R = u_R / R$ 和 $\mu_R = 2M t_R$。则 $\lVert v_R \rVert = 1$、$v_R \ge 0$ 和
$$ v_R = \mu_R \, G\Big( v_R + \frac wR \Big) , \qquad 0 < \mu_R < 2M . $$ {#eq:eei-fixed}
设 $R \to \infty$。对于一组值 $R$，数值 $\mu_R$收敛于某个 $\mu_0$，函数 $G(v_R + \frac wR)$在 $X$中收敛，因为 $G$是紧集。所以 $v_R$在 $X$中收敛到一个函数 $v \ge 0$，其具有性质 $\lVert v \rVert = 1$和 $v = \mu_0 Gv$。由于 $v \ne 0$，我们有 $\mu_0 > 0$。因此 $Lv = \mu_0 v$，且 $v$严格为正。取 $\varphi_1 = v$和 $\lambda_1 = \mu_0$。对于移位前的算子，其特征值为 $\mu_0 - K$。

*第2部分。* 设$u$是$\lambda_1$的实特征函数。在某点改变$u > 0$的符号。设$t$是满足$t \varphi_1 \ge u$的最小数。它由@lem:eei-order而存在，且$t > 0$成立。函数$z = t \varphi_1 - u \ge 0$满足$(L - \lambda_1) z = 0$。若$z \ne 0$，则它严格为正，因此由引理知存在$\delta > 0$，使得$z \ge \delta \varphi_1$，而$t$可以更小。所以$u = t \varphi_1$。对复的$u$，分别取其实际部和虚部。

假设 $(L - \lambda_1) u = \varphi_1$ 在 $u = 0$ 上满足 $\partial U$。我们可以取 $u$ 为实数。函数 $u + s \varphi_1$ 满足相同的方程。设 $s$ 是满足 $z = u + s \varphi_1 \ge 0$ 的最小数。则 $(L - \lambda_1) z = \varphi_1 \ge 0$ 且 $z \ne 0$。因此 $z$ 严格为正，而 $s$ 可能更小。

*第三部分.* 设 $Lu = \lambda u$，其中复数为 $u \ne 0$ 和 $\operatorname{Re} \lambda \le \lambda_1$。我们证明 $\lambda = \lambda_1$。在具有 $u \ne 0$ 的点附近，将 $u = r e^{i \vartheta}$ 写成实值函数 $r > 0$ 和 $\vartheta$ 的形式，且属于类 $C^2$。乘积法则与链式法则给出
$$ e^{-i\vartheta} L(r e^{i\vartheta}) = Lr + r \, A \nabla \vartheta \cdot \nabla \vartheta + i q $$
其中实函数$q$。左边是$\lambda r$。所以实部给出
$$ (L - \lambda_1) r = (\operatorname{Re} \lambda - \lambda_1) \, r - r \, A \nabla \vartheta \cdot \nabla \vartheta \le 0 \qquad \text{where } u \ne 0 . $$ {#eq:eei-modulus}
由@lem:eei-order，对于$u$的实部和虚部，商$|u| / \varphi_1$在$U$中有界。设$t > 0$为其上确界，且设$z = t \varphi_1 - |u| \ge 0$。

首先假设$z = 0$在$U$的某一点成立。在该点处$u \ne 0$，且$(L - \lambda_1) z \ge 0$在该点附近的某个邻域内成立。由@cor:emx-positive可知$z = 0$在此邻域内成立。因此集合$\{ z = 0 \}$在$U$中既是开集又是闭集，且它是$U$。现在$r = |u| = t \varphi_1$在$U$中成立，且@eq:eei-modulus的左边是$0$。其右边的两项都是$\le 0$，所以两者都是$0$。第二项给出$\nabla \vartheta = 0$。因此$u$是常数乘以$\varphi_1$，且$\lambda = \lambda_1$成立。

现在假设$z > 0$在$U$中成立。则存在$x_j \in U$满足$|u(x_j)| / \varphi_1(x_j) \to t$，且经过子列后有$x_j \to x_0 \in \partial U$。在$\partial U$上，函数$\varphi_1$及其两个部分$u$的梯度均沿$\nu$方向。如同引理的证明，商项收敛于$|\partial_\nu u(x_0)| / |\partial_\nu \varphi_1(x_0)|$。因此$|\partial_\nu u(x_0)| = t \, |\partial_\nu \varphi_1(x_0)| > 0$。故$u \ne 0$在$B_\delta(x_0) \cap U$中对某个$\delta > 0$成立，且在该处有$(L - \lambda_1) z \ge 0$和$z > 0$，满足$z(x_0) = 0$。选取一个球$B \subset B_\delta(x_0) \cap U$，使其在$\partial U$处相切于$x_0$。由@lem:emx-hopf，情形3，可知对$-z$成立。
$$ \liminf_{\tau \to 0^+} \frac{z(x_0 - \tau \nu)}{\tau} > 0 . $$
但这个极限是$t \, |\partial_\nu \varphi_1(x_0)| - |\partial_\nu u(x_0)| = 0$。因此这种情况不会发生。

*第四部分.* 设 $Lu = \lambda u$ 与 $u \ge 0$, $u \ne 0$。则 $\lambda$ 为实数，且 $\lambda \ge \lambda_1$（由第3部分）。由于 $(L - \lambda) u = 0$，$u$ 严格为正。设 $s$ 为满足 $z = u - s \varphi_1 \ge 0$ 的最大数。由引理可知它存在且 $s > 0$。我们有 $(L - \lambda_1) z = (\lambda - \lambda_1) u \ge 0$。若 $z$ 严格为正，则 $s$ 可以更大。所以 $z = 0$，且 $\lambda = \lambda_1$。
:::

第1和第2部分关于正矩阵的结论是珀尔松（Perron）定理，对于将正函数映射为严格正函数的紧算子，是克雷因与鲁坦（Krein and Rutman）的定理（@exr:eei-perron）。若$L$是对称的，并且具有@sec:eei-symmetric的形式，其中$\rho = 1$成立，则$\lambda_1$是该情形下的第一个特征值。函数$\varphi_1$也是@eq:eei-weak意义下的一个特征函数。该情形下的第一个特征函数具有单一符号（@exr:eei-simple），因此二者不正交，且属于同一个特征值。

## 主特征值的符号

第5章曾问：对哪些满足$c < 0$的算子，最大值原理成立？这里给出答案。

::: theorem thm:eei-maximum (最大值原理与主特征值)
设$U$和$L$如@thm:eei-principal所述。下列条件等价。

1. $\lambda_1(L) > 0$.
2. 存在一个在$\bar U$上的$C^2$类函数$w$，在$\bar U$上满足$w > 0$，在$U$中满足$Lw \ge 0$。
3. *最大值原理成立：* 设$u$在$U$上属于类$C^2$，并在$\bar U$上连续，其中$Lu \le 0$在$U$内，$u \le 0$在$\partial U$上。则$u \le 0$在$U$内。
:::

::: proof
*从1推出2。* 由@thm:eei-principal的第3部分，$0$不是特征值。由@cor:esc-fredholm知存在$w \in C^{2,\gamma}(\bar U)$，满足$Lw = 0$在$U$内且$w = 1$在$\partial U$上。令$s \ge 0$为满足$z = w + s \varphi_1 \ge 0$在$U$内的最小数。它存在，因为$w > 0$在靠近$\partial U$和$\varphi_1$处为正，且在$U$的紧子集上取到正的最小值。我们有$Lz = s \lambda_1 \varphi_1 \ge 0$，且$z = 1$在$\partial U$上成立。由@cor:emx-positive知$z > 0$在$U$内，因此$z$在$\bar U$上取到正的最小值。若$s > 0$，则$s$可以更小。所以$s = 0$在$\bar U$上成立，且$w = z > 0$。

从2到3。这是@prop:emx-supersolution。

从3到1。若$\lambda_1 \le 0$，则$L \varphi_1 = \lambda_1 \varphi_1 \le 0$在$U$中，且$\varphi_1 = 0$在$\partial U$上。但$\varphi_1 > 0$，因此最大值原理不成立。
:::

当$c \ge 0$时，函数$w = 1$说明$\lambda_1 > 0$。对$(0, 1)$上的$-u'' - \mu u$，我们有$\lambda_1 = \pi^2 - \mu$；该定理给出@ex:emx-threshold的极限$\mu < \pi^2$。漂移项有帮助：对$-u'' + 4u' - \mu u$，最大值原理在$\mu < 13.8696$前成立。

怎样不解方程就能找到$\lambda_1$？对对称算子，由瑞利商，每个试探函数都给出一个上界。下面的公式不需要对称性，而且给出下界。

::: corollary cor:eei-min-max (一个由正函数构成的公式)
设$U$和$L$如@thm:eei-principal所述。则
$$ \lambda_1(L) = \max_{w} \ \inf_{x \in U} \frac{Lw(x)}{w(x)} , $$ {#eq:eei-min-max}
其中$w$遍历在$U$上属于$C^2$类、且$w > 0$在$U$中的函数。因此每个这样的$w$都给出了$\lambda_1$的一个下界。
:::

::: proof
当$w = \varphi_1$时，下确界是$\lambda_1$。设$w > 0$在$U$上属于$C^2$类，且$\lambda = \inf_U \frac{Lw}{w} > \lambda_1$。则$(L - \lambda_1) w \ge (\lambda - \lambda_1) w > 0$。

*条带。* 我们需要最大原理在边界附近对$L - \lambda_1$成立，此时$w$可以是任意值，但只要它是负的。存在$\delta > 0$和$C^2$类函数$g$，满足$1 \le g \le 2$，且在$N = \{ x \in U : \operatorname{dist}(x, \partial U) < \delta \}$上$(L - \lambda_1) g \ge 0$。设$d$为到$\partial U$的距离，它在$\partial U$附近属于$C^2$类，且$|\nabla d| = 1$，并取$g = 2 - (1 - d/\delta)^2$。则$A \nabla d \cdot \nabla d \ge a_0$，且
$$ (L - \lambda_1) g \ge \frac{2 a_0}{\delta^2} - \frac{C}{\delta} - C \ge 0 $$
对小$\delta$，其中$C$依赖于$U$、$\lambda_1$以及系数的界。

*命题.* 若$s > 0$和$sw \ge \varphi_1$在$U \setminus N$上成立，则$sw \ge \varphi_1$在$U$中成立。对于$\varepsilon > 0$，设$u = \varphi_1 - sw - \varepsilon g$在$N$中成立。则$(L - \lambda_1) u \le 0$成立。在$N$的内边界上，有$u \le 0$。由于$w > 0$和$\varphi_1 = 0$在$\partial U$上成立，因此当$\eta$较小时，在满足$d(x) \le \eta$的所有点上都有$u < 0$。所以$u \le 0$在$\{ \eta < d < \delta \}$的边界上成立，并且由@prop:emx-supersolution及函数$g$在内部也成立。设$\eta \to 0$，然后得到$\varepsilon \to 0$。

*结束。* $U \setminus N$是紧致的，且在上面有$w > 0$。根据上述结论，存在最小的$s$，使得$sw \ge \varphi_1$在$U$中，且$s > 0$。设$z = sw - \varphi_1 \ge 0$。则$(L - \lambda_1) z > 0$。因此$z \ne 0$，且$z > 0$在$U$中由@cor:emx-positive得到。在紧集$U \setminus N$上，我们可以稍微降低$s$，仍保持$sw \ge \varphi_1$。根据上述结论，这在$U$中成立，这与$s$的选择矛盾。
:::

::: example ex:eei-barta (一个下界在一行中)
对于单位圆盘内的$-\Delta$，设$w = 1 - r^4$。则$-\Delta w = 16 r^2$，下确界为$0$，这毫无意义。对于$w = 1 - r^2$，它是$\inf \frac{4}{1 - r^2} = 4$。混合方案更优：$w = (1 - r^2)(3 - r^2) = 3 - 4r^2 + r^4$具有$-\Delta w = 16 (1 - r^2)$，所以
$$ \frac{-\Delta w}{w} = \frac{16}{3 - r^2} \ge \frac{16}3 = 5.333 . $$
真值是$5.783$。这个函数并非猜测：$-\Delta w$等于$16$乘以试探函数$1 - r^2$。用$L$的逆运算做一步迭代，界就变好了；@sec:eei-computing使这成为一个算法。
:::

::: check chk:eei-principal
1. 在@ex:eei-drift中，当$b = -4$时求$\lambda_1$。为什么这与$b = 4$时相同？
2. 兰兰在证明第一部分时，为何使用了$M$是有限的这一条件？
3. 我们给$L$加上一个常数$\beta$。$\lambda_1$和$\varphi_1$会怎样变化？
4. 设$\lambda_1(L) > 0$。证明：$Lu = f$在$\partial U$上满足$u = 0$时，对每个$f \in C^{0,\gamma}(\bar U)$有且仅有一个解，且由$f \ge 0$可得$u \ge 0$。
5. @cor:eei-min-max是否在$w$可能改变符号且下确界取遍满足$w \ne 0$的点时仍然成立？
:::
