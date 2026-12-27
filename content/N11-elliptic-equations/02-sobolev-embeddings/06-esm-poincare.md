---
title: 庞加莱不等式
---

梯度小的函数应该几乎是常数。它离常数有多远？是哪个常数？对边界值为零的函数，常数是$0$，由 N9 的@prop:psv-poincare可得$\lVert u \rVert_{L^2} \le \frac d\pi \lVert \nabla u \rVert_{L^2}$。没有边界值时，均值是自然的选择。

## 均值为零

::: theorem thm:esm-poincare-wirtinger (Poincaré-Wirtinger 不等式)
设$U$为连通 Lipschitz 域，且$1 \le p < \infty$。存在常数$C$，它只依赖于$U$和$p$，使得对所有$u \in W^{1,p}(U)$，**Poincaré-Wirtinger 不等式**成立：
$$ \lVert u - u_U \rVert_{L^p(U)} \le C \, \lVert \nabla u \rVert_{L^p(U)} . $$ {#eq:esm-poincare-wirtinger}
:::

::: proof
思路：若存在违反不等式的序列，它就收敛到一个均值$0$、范数$1$的常函数。

假设不存在这样的$C$。则对每个$j$，存在$u_j$满足$\lVert u_j - (u_j)_U \rVert_{L^p} > j \lVert \nabla u_j \rVert_{L^p}$。减去均值，再除以左边的范数。新的函数$v_j$满足
$$ (v_j)_U = 0 , \qquad \lVert v_j \rVert_{L^p(U)} = 1 , \qquad \lVert \nabla v_j \rVert_{L^p(U)} < \frac1j . $$
它们在$W^{1,p}(U)$中有界。由@thm:esm-rellich-kondrachov，其子列在$L^p(U)$中收敛到函数$v$，且$v_U = 0$、$\lVert v \rVert_{L^p} = 1$。对检验函数$\varphi$，有$\int_U v \, \partial_i \varphi \, dx = \lim_j \int_U v_j \, \partial_i \varphi \, dx = - \lim_j \int_U \partial_i v_j \, \varphi \, dx = 0$。所以$\nabla v = 0$在弱意义下成立。由于$U$连通，$v$为常数（@prop:esb-constant）。其均值为$0$，所以$v = 0$，但$\lVert v \rVert_{L^p} = 1$。
:::

证明中两个假设都是必需的。若$U$是两个分离球的并，则在第一个球上取$1$、在另一个球上取$-1$的函数，梯度为$0$，并非常数。另外，若没有延拓算子，紧性可能失效。

::: example ex:esm-wirtinger (区间上的最佳常数)
设$U = (0, \pi)$且$p = 2$。对$u \in C^1([0, \pi])$，令$f(\theta) = u(|\theta|) - u_U$，其中$|\theta| \le \pi$。该函数在圆上连续，分段$C^1$，且均值为$0$。Wirtinger 不等式（@thm:fwrk-wirtinger）表明$\int_{-\pi}^\pi f^2 \le \int_{-\pi}^\pi f'^2$。两个积分都是在$(0, \pi)$上积分的两倍，所以
$$ \int_0^\pi (u - u_U)^2 \, dx \le \int_0^\pi u'^2 \, dx , $$ {#eq:esm-wirtinger}
由稠密性，这对所有$u \in H^1(0, \pi)$成立。对$u = \cos x$，两边都等于$\frac\pi2$。所以最佳常数是$C = 1$。
:::

对$p = 2$，最佳常数有明确含义。数$C^{-2}$是$\int_U |\nabla u|^2 / \int_U u^2$在均值为$0$的函数上的下确界。第 8 章说明，该下确界是$-\Delta$在边界条件$\frac{\partial u}{\partial \nu} = 0$下的第二特征值，第一特征值为$0$。在$(0, \pi)$上它是$1$，特征函数为$\cos x$。

## 常数看到形状

反证法表明$C$是有限的。它没有说明其大小，而@fig:esm-dumbbell显示它在某个无害的定义域上可以很大。

::: figure fig:esm-dumbbell {fig=n11-esm-dumbbell width=0.95}
两个单位正方形由长为$1$、宽为$w = \frac18$的走廊连接。(a) 函数$u$在左房间为$-1$，在右房间为$1$，在走廊中为线性。(b) 沿中线的$u$的图像。这里$\int |\nabla u|^2 = 4w = 0.5$、$\int u^2 = 2 + \frac w3 = 2.0417$，所以商为$0.245$，且$C \ge 2.02$。
:::

::: example ex:esm-dumbbell (两个房间和一条走廊)
设$U_w$是图中宽为$w$的走廊所对应的区域。函数$u$由对称性均值为$0$。在走廊中其斜率为$2$，所以$\int |\nabla u|^2 = 4w$。在该处$\int u^2 = w \int_0^1 (2t - 1)^2 \, dt = \frac w3$。因此
$$ C^2 \ge \frac{2 + w/3}{4 w} > \frac{1}{2w} . $$ {#eq:esm-dumbbell}
当$w \to 0$时，该常数趋于$\infty$，而$U_w$的直径和面积保持有界。热量需要很长时间才能从一个房间传到另一个房间。
:::

所以，对所有区域而言，仅依赖直径的常数不可能存在。在凸集上却存在：@exr:esm-convex给出$C = 2^{n/p} d$。对于$p = 2$，仅依赖$d$的最佳常数是$\frac d\pi$[@payneweinberger1960; @bebendorf2003]。在球上，我们已经知道$C$如何依赖于半径，而且还能提高左边的幂次。

::: corollary cor:esm-sobolev-poincare (球上的索伯列夫-庞加莱不等式)
设 $1 \le p < n$。存在仅依赖 $n$ 和 $p$ 的常数 $C$，使得对每个球 $B = B_r(x_0)$ 和所有 $u \in W^{1,p}(B)$，都有
$$ \lVert u - u_B \rVert_{L^{p^*}(B)} \le C \, \lVert \nabla u \rVert_{L^p(B)} . $$ {#eq:esm-sobolev-poincare}
对于$1 \le p < \infty$，也存在仅依赖$n$和$p$的$C$，满足$\lVert u - u_B \rVert_{L^p(B)} \le C r \, \lVert \nabla u \rVert_{L^p(B)}$。
:::

::: proof
首先设 $B = B_1$。由 @thm:esm-embedding 和 @thm:esm-poincare-wirtinger
$$ \lVert u - u_B \rVert_{L^{p^*}(B)} \le C \big( \lVert u - u_B \rVert_{L^p(B)} + \lVert \nabla u \rVert_{L^p(B)} \big) \le C \lVert \nabla u \rVert_{L^p(B)} . $$
对于$B = B_r(x_0)$，把这一方法用于$B_1$上的$v(y) = u(x_0 + ry)$。如同@eq:esm-scaling所示，左边有因子$r^{-n/p^*}$，右边有因子$r^{1 - n/p}$。两者相等。在第二个不等式中，两个因子是$r^{-n/p}$和$r^{1 - n/p}$，约去后剩下$r$。
:::

第一个常数与$r$无关。因此第九章可以对小球使用不等式，并在所有尺度上比较结果。

## 在较大集合上为零

::: proposition prop:esm-zero-set (在较大集合上为零的函数)
设$U$为连通的利普希茨区域，设$1 \le p < \infty$，并设$C$为@eq:esm-poincare-wirtinger中的常数。若$u \in W^{1,p}(U)$在可测集$Z \subset U$上几乎处处等于$0$，且$|Z| > 0$，则
$$ \lVert u \rVert_{L^p(U)} \le C \Big( 1 + \Big( \frac{|U|}{|Z|} \Big)^{1/p} \Big) \, \lVert \nabla u \rVert_{L^p(U)} . $$ {#eq:esm-zero-set}
:::

证明见 @exr:esm-zero-set。思路：在 $Z$ 上，我们知道 $|u - u_U| = |u_U|$。因此，如果 $u - u_U$ 在 $L^p$ 中很小，均值就不会很大。诸如 $(u - k)_+$ 这样的截断项在很大的集合上为零，第9章用这一点处理系数粗糙的方程的解。

::: check chk:esm-poincare
$p = 2$在$(0, L)$上的最佳常数是多少？@thm:esm-poincare-wirtinger的哪个假设在$(0, 1) \cup (2, 3)$上被违反了？
:::
