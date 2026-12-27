---
title: 韦伊定律
---

$U$有多少个特征值不超过$\lambda$？对长度为$L$的弦，这个个数约为$\frac{L\sqrt\lambda}{\pi}$（@eq:strm-weyl）。在更高维时，一般没有关于$\lambda_k$的公式，但计数的极限很简单，只看$U$的体积。先从立方体开始，这时计数就是格点计数。

::: lemma lem:psv-cube (在立方体上计数) {lean="none: Mathlib has no comparison of the number of lattice points in a ball with its volume"}
设$a, \lambda > 0$和$R = \frac{a\sqrt\lambda}{\pi}$。设$N_0$为具有所有$m \in \mathbb{Z}^n$和$m_i \ge 1$的$|m| \le R$的个数，设$N_1$为具有所有$m_i \ge 0$和$|m| \le R$的个数。则$N_0$是边长为$a$的开立方体的函数$N(\lambda)$，且
$$ \frac{\omega_n}{2^n} \max(R - \sqrt n, 0)^n \le N_0 \le \frac{\omega_n}{2^n} R^n \le N_1 \le \frac{\omega_n}{2^n} (R + \sqrt n)^n . $$ {#eq:psv-cube}
:::

::: proof
立方体的特征值为$\frac{\pi^2}{a^2} |m|^2$，其中$m_i \ge 1$（见@eq:psv-box及@prop:psv-classical后的注）。这是第一个结论。设$O$为满足所有$y \in \mathbb{R}^n$和$y_i \ge 0$的点的集合。球$|y| \le \rho$在$O$中的那部分体积为$2^{-n} \omega_n \rho^n$。

对$N_0$，在每个格点$m$处附上一个单位立方体，以$m$为离$0$最远的顶点。这些立方体互不重叠，且都在$O$内、在半径为$R$的球内。它们覆盖每个满足$y \in O$且$|y| \le R - \sqrt n$的点$y_i > 0$，因为向上取整使$y$至多移动$\sqrt n$。对$N_1$，在每个格点$m$处附上一个单位立方体，以$m$为离$0$最近的顶点。由向下取整，这些立方体覆盖半径为$R$的球在$O$中的部分。它们位于$O$内和半径为$R + \sqrt n$的球内。
:::

::: theorem thm:psv-weyl (韦伊定律) {lean="none: Mathlib has no Weyl law for the Dirichlet eigenvalues"}
设$U \subset \mathbb{R}^n$有界、开且非空，设$\partial U$为零测集。则
$$ \lim_{\lambda \to \infty} \frac{N(\lambda)}{\lambda^{n/2}} = \frac{\omega_n |U|}{(2\pi)^n} . $$ {#eq:psv-weyl}
:::

这就是**韦伊定律**。证明思路如下：在$U$内的立方体给出$N(\lambda)$的下界@cor:psv-monotone。覆盖$U$的立方体给出上界，只要在每个立方体上只数余弦而不数正弦。@fig:psv-bracketing展示了这两族立方体。

::: figure fig:psv-bracketing {fig=n9-psv-bracketing width=0.95}
夹在两族正方形之间的平面区域，正方形边长为$a$。深色正方形在区域内部。浅色正方形也与区域相交。(a) $a = \frac14$。(b) $a = \frac18$。当$a \to 0$时，浅色正方形的总面积趋于$0$，因为边界是零测集。
:::

::: proof
固定$a > 0$，把$\mathbb{R}^n$分成边长为$a$、顶点在$a\mathbb{Z}^n$上的闭立方体。设$p$为包含在$U$内的这些立方体的个数，$q$为与$U$相交的立方体的个数。

*第1步，下界。* 这$p$个内立方体的内部是$U$中互不相交的开子集。由@cor:psv-monotone的第2部分及引理，
$$ N(\lambda) \ge p N_0 \ge p \, \frac{\omega_n}{2^n} \Big( \frac{a\sqrt\lambda}{\pi} - \sqrt n \Big)^n \quad \text{for large } \lambda , \qquad \liminf_{\lambda \to \infty} \frac{N(\lambda)}{\lambda^{n/2}} \ge \frac{\omega_n}{(2\pi)^n} \, p a^n . $$

*第2步，一个外立方体上的函数。* 设$u \in V(U)$，由$0$延拓。设$Q$为其中一个开的外立方体，把它移到$(0, a)^n$。对满足所有$m$的$m_i \ge 0$，令$C_m = \prod_i \cos \frac{m_i \pi x_i}{a}$和$\lambda_m = \frac{\pi^2}{a^2} |m|^2$。对$m_i \ge 1$，令$C_{m,i}$为同样的乘积，只是变量$x_i$处用正弦代替余弦。则
$$ \int_Q \partial_i u \; C_{m,i} \, dx = -\frac{m_i \pi}{a} \int_Q u \, C_m \, dx . $$ {#eq:psv-by-parts}
对试探函数$u$，这就是在$x_i$上分部积分；因为正弦在$0$上对$x_i = 0$和$x_i = a$取零值，所以没有边界项。对$u \in V(U)$，由极限可得。由@prop:psv-rectangle，$C_m$在$Q$上完备；对每个固定的$C_{m,i}$，$i$也完备。对$m_i \ge 1$，范数满足$\lVert C_{m,i} \rVert = \lVert C_m \rVert$。令$u_m = \int_Q u \, C_m \, dx \, / \, \lVert C_m \rVert$。由这两个系统的帕塞瓦尔恒等式，
$$ \int_Q u^2 \, dx = \sum_m u_m^2 , \qquad \int_Q |\nabla u|^2 \, dx = \sum_{i=1}^n \sum_m \Big( \frac{m_i \pi}{a} \Big)^2 u_m^2 = \sum_m \lambda_m u_m^2 . $$
所以，若对所有满足$u_m = 0$的$m$都有$\lambda_m \le \lambda$，则$\int_Q |\nabla u|^2 \, dx > \lambda \int_Q u^2 \, dx$，即$u = 0$在$Q$上几乎处处成立。

*第3步，上界。* 我们断言$N(\lambda) \le q N_1$。设$E$为由满足$\varphi_k$的$\lambda_k \le \lambda$张成的空间。它的维数为$N(\lambda)$，且$D(u, u) \le \lambda \lVert u \rVert^2$在$E$上成立。假设$N(\lambda) > q N_1$。在$q$个外立方体上，各有$N_1$个乘积$C_m$满足$\lambda_m \le \lambda$。要与它们全都正交，是关于$q N_1$的$u \in E$个线性方程。所以有解$u \ne 0$∈$E$。外立方体覆盖$U$，至多差一个零测集。把所有外立方体上第2步的不等式相加，得$D(u, u) > \lambda \lVert u \rVert^2$，矛盾。结合引理，
$$ N(\lambda) \le q \, \frac{\omega_n}{2^n} \Big( \frac{a\sqrt\lambda}{\pi} + \sqrt n \Big)^n , \qquad \limsup_{\lambda \to \infty} \frac{N(\lambda)}{\lambda^{n/2}} \le \frac{\omega_n}{(2\pi)^n} \, q a^n . $$

*第4步，小立方体。* 对每个固定的$\lambda$，$a$中的极限已完成。现在令$a \to 0$。只要$U$足够小，$a$中每一点都在某个内立方体中，所以由控制收敛定理，$p a^n \to |U|$。外立方体包含$U$，且都在离$a\sqrt n$距离至多$U$的点集内。当$a \to 0$时，这些集合递减到$\overline U$。因此$\limsup q a^n \le |\overline U| = |U|$，因为$\partial U$是零测集。两个界在极限中一致。
:::

第$k$个特征值对所有$N(\lambda) < k \le N(\lambda_k)$满足$\lambda < \lambda_k$。所以由@eq:psv-weyl得$\frac{k}{\lambda_k^{n/2}} \to \frac{\omega_n |U|}{(2\pi)^n}$，即
$$ \lambda_k \sim (2\pi)^2 \Big( \frac{k}{\omega_n |U|} \Big)^{2/n} \qquad (k \to \infty) . $$ {#eq:psv-weyl-k}
当$n = 1$且$\omega_1 = 2$时，这就是$\lambda_k \sim \big( \frac{k\pi}{L} \big)^2$，即弦的情形。

::: example ex:psv-count (正方形和圆盘上的计数)
当$n = 2$时，定律是$N(\lambda) \approx \frac{|U| \lambda}{4\pi}$。对于边长为$\frac{\pi\lambda}{4}$的正方形，它是$\pi$；对于单位圆盘，它是$\frac\lambda4$。

| $\lambda$ | $N$，正方形 | 定律 | $N$，圆盘 | 定律 |
|---|---|---|---|---|
| $100$ | $69$ | $78.5$ | $21$ | $25$ |
| $1000$ | $756$ | $785.4$ | $232$ | $250$ |
| $10000$ | $7754$ | $7854.0$ | $2456$ | $2500$ |

正方形的计数就是四分之一圆盘内满足$m, k \ge 1$的格点数。圆盘的计数用到@alg:psv-bessel-zeros，且对$J_m$的每个满足$m \ge 1$的零点都计两次。@fig:psv-weyl表明计数始终低于定律给出的值。
:::

::: figure fig:psv-weyl {fig=n9-psv-weyl width=0.95}
计数$N(\lambda)$（阶梯线）和韦伊定律的首项（直线），对应$0 \le \lambda \le 200$。虚线是首项减去$\frac{|\partial U| \sqrt\lambda}{4\pi}$。(a) 边长为$\pi$的正方形。(b) 单位圆盘。
:::

图中的间隙是有原因的。对正方形，首项也把坐标轴上的点算进去了，约多算一半。这是多算了$\frac12 \cdot 2\sqrt\lambda = \sqrt\lambda$，而$785.4 - 31.6 = 753.8$接近$756$。由于$|\partial U| = 4\pi$，修正为$\frac{|\partial U| \sqrt\lambda}{4\pi}$。对圆盘给出$250 - 15.8 = 234.2$，而实际是$232$。我们不对一般集合证明第二项。

所以鼓的特征值决定了它的面积。它们能决定它的形状吗？这就是Kac的著名问题@kac1966，而@exr:psv-isospectral给出了答案。

::: check chk:psv-weyl
1. $\mathbb{R}^3$中的单位球有$\omega_3 = \frac{4\pi}{3}$。按该定律，至多$\lambda$的特征值有多少个？
2. 为何在外部立方体上使用余弦？
3. 证明中在哪里用了$\partial U$是零测集？
4. 证明中先取哪个极限，$\lambda \to \infty$还是$a \to 0$？为什么？
:::
