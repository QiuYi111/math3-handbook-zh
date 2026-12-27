---
title: 线性规划的路径追踪法
---

对于线性规划问题，障碍法有更精确的形式。考虑标准形式@eq:lpsx-standard及其对偶形式@eq:lpsx-dual，其中对偶松弛变量为$s = c - A^{\mathsf T} y$。设$A$的秩为$m$。$x \ge 0$的障碍函数为$-\sum_j \log x_j$，我们将参数记为$\mu = 1/t$，因此中心化问题可表述为“在约束条件$Ax = b$下最小化$\langle c, x \rangle - \mu \sum_j \log x_j$”。其最优性条件将$x$、$y$和$s$同等对待。

::: proposition prop:ipm-relaxed-kkt (线性规划的中心路径) {lean="none: the proof needs Lagrange multipliers for linear constraints with a long argument on the range of the transpose"}
设$\mu > 0$且$x > 0$，满足$Ax = b$。则$x$在$\{ Ax = b \}$上最小化$\langle c, x \rangle - \mu \sum_j \log x_j$，当且仅当存在$y$和$s$使得
$$ A^{\mathsf T} y + s = c , \qquad x_j s_j = \mu \quad (j = 1, \dots, n) . $$ {#eq:ipm-relaxed-kkt}
则$s > 0$，且这对变量的间隙@eq:lpsx-gap为$\langle c, x \rangle - \langle b, y \rangle = \langle x, s \rangle = n \mu$。
:::

::: proof
函数$F(x) = \langle c, x \rangle - \mu \sum_j \log x_j$是凸函数，其梯度为$c - \mu X^{-1} e$，其中$X = \operatorname{diag}(x)$，$e = (1, \dots, 1)$。点$x$在仿射集上最小化$F$，当且仅当该梯度与$A$的零空间正交，即它位于$A^{\mathsf T}$的值域中。因此对某个$y$有$c - \mu X^{-1} e = A^{\mathsf T} y$。令$s = \mu X^{-1} e$：则$A^{\mathsf T} y + s = c$且$x_j s_j = \mu$，反之亦然。间隙为$\langle c, x \rangle - \langle Ax, y \rangle = \langle x, c - A^{\mathsf T} y \rangle = \langle x, s \rangle$。
:::

所以中心路径是由三元组$(x(\mu), y(\mu), s(\mu))$构成的曲线，条件@eq:ipm-relaxed-kkt是线性规划的 KKT 条件，其中互补松弛条件$x_j s_j = 0$被放松为$x_j s_j = \mu$。对于每个满足$x, s > 0$的点，数
$$ \mu = \frac{\langle x, s \rangle}{n} $$
是对偶性度量。在中心路径上，它就等于参数；在可行点处，它等于间隙除以$n$。**路径跟踪法**使迭代点保持在路径附近，并驱动$\mu$趋于$0$。它对“接近”的衡量方式如下。

::: definition def:ipm-neighbourhood (中央路径的邻域)
对$\theta \in (0, 1)$，邻域$\mathcal{N}_2(\theta)$是满足$Ax = b$、$A^{\mathsf T} y + s = c$、$x > 0$、$s > 0$的三元组$(x, y, s)$的集合，且
$$ \lVert XSe - \mu e \rVert \le \theta \mu , $$
其中$\mu = \langle x, s \rangle / n$和$S = \operatorname{diag}(s)$。
:::

::: lean def:ipm-neighbourhood
:::

在$\mathcal{N}_2(\theta)$中，每个乘积$x_j s_j$都位于$(1 - \theta) \mu$和$(1 + \theta) \mu$之间。宽邻域只要求$x_j s_j \ge \gamma \mu$对小$\gamma$成立，并允许更大的步长[@wright1997，第5章]。

## 牛顿步

把@eq:ipm-relaxed-kkt中的目标$\sigma \mu$替换$\mu$，取中心化参数$\sigma \in [0, 1]$，得到关于$(x, y, s)$的$n + m + n$个方程。除$XSe = \sigma \mu e$外，这些方程都是线性的。从$(x, y, s)$出发的一步牛顿迭代求解
$$ \begin{bmatrix} A & 0 & 0 \\ 0 & A^{\mathsf T} & I \\ S & 0 & X \end{bmatrix} \begin{bmatrix} \Delta x \\ \Delta y \\ \Delta s \end{bmatrix} = \begin{bmatrix} r_p \\ r_d \\ r_c \end{bmatrix} , $$ {#eq:ipm-newton-system}
残差为$r_p = b - Ax$、$r_d = c - A^{\mathsf T} y - s$和$r_c = \sigma \mu e - XSe$。在可行点处，$r_p = 0$且$r_d = 0$。取$\sigma = 1$旨在达到路径上具有相同$\mu$的点，取$\sigma = 0$旨在达到解。短步法取接近$1$的$\sigma$，并用全步长。

::: algorithm alg:ipm-short-step (短步长路径跟踪) {lean="none: the routine works with floating point numbers and a tolerance, and Mathlib has no specification for its output"}
输入：点$(x, y, s) \in \mathcal{N}_2(0.4)$，容差$\varepsilon > 0$。
1. 置$\sigma = 1 - 0.4/\sqrt n$
2. 当$\mu = \langle x, s \rangle / n \ge \varepsilon$时：
3. | 用 $r_p = 0$、$r_d = 0$ 和 $r_c = \sigma \mu e - XSe$ 解 @eq:ipm-newton-system
4. | 置$(x, y, s) = (x + \Delta x, y + \Delta y, s + \Delta s)$
:::

在`examples/C4/interior/`的`ShortStep`中，循环体为

```go file=examples/C4/interior/primaldual.go region=short-step
rc := make([]float64, len(x)) // σμe − XSe
for j := range rc {
    rc[j] = sigma*mu - x[j]*s[j]
}
dx, dy, ds := Newton(lp.A, Factor(lp.A, x, s), x, s, zp, zd, rc) // rp = 0, rd = 0
x, y, s = step(x, 1, dx), step(y, 1, dy), step(s, 1, ds)
```

函数`Newton`通过本章末尾链接部分的正规方程求解@eq:ipm-newton-system。

## 分析

这一步使乘积$x_j s_j$的变化分为线性部分和二阶部分$\Delta x_j \Delta s_j$。线性部分由方程组确定，分析给出二阶部分的界。

::: proposition prop:ipm-newton-stays-near (二阶项) {lean="none: the norm bounds on the Newton step need a long chain of estimates that Mathlib does not have"}
设$(x, y, s) \in \mathcal{N}_2(\theta)$，并设$(\Delta x, \Delta y, \Delta s)$满足$r_p = 0$、$r_d = 0$和$r_c = \sigma \mu e - XSe$，求解@eq:ipm-newton-system。则$\langle \Delta x, \Delta s \rangle = 0$，且
$$ \lVert \Delta X \Delta S e \rVert \le \frac{\theta^2 + n (1 - \sigma)^2}{2^{3/2} (1 - \theta)} \, \mu . $$
:::

证明计划分三步进行，细节见@exr:ipm-newton-stays-near-proof。

1. $A \Delta x = 0$和$\Delta s = -A^{\mathsf T} \Delta y$得出$\langle \Delta x, \Delta s \rangle = 0$。
2. 对于满足$\langle u, v \rangle \ge 0$的向量$u$和$v$，由界（不等式）$u_j v_j \le \frac14 (u_j + v_j)^2$可得$\lVert UVe \rVert \le 2^{-3/2} \lVert u + v \rVert^2$，其中$U = \operatorname{diag}(u)$，$V = \operatorname{diag}(v)$。令$D = XS^{-1}$，将其用于$u = D^{-1/2} \Delta x$和$v = D^{1/2} \Delta s$，由第三行可知$u + v = (XS)^{-1/2} r_c$。
3. 由于$\sum_j x_j s_j = n \mu$，向量$XSe - \mu e$和$e$互相垂直，且$\lVert r_c \rVert^2 = \lVert XSe - \mu e \rVert^2 + n (1 - \sigma)^2 \mu^2 \le (\theta^2 + n(1 - \sigma)^2) \mu^2$。除以$\min_j x_j s_j \ge (1 - \theta) \mu$。

::: theorem thm:ipm-short-step (短步法) {lean="none: Mathlib has no convergence results for interior point methods"}
设@alg:ipm-short-step从$(x_0, y_0, s_0) \in \mathcal{N}_2(0.4)$出发，对偶性度量为$\mu_0$。则每个迭代点都位于$\mathcal{N}_2(0.4)$中，第$k$个迭代点的对偶性度量为$\mu_k = \sigma^k \mu_0$，且对所有迭代点有$\mu_k < \varepsilon$。
$$ k \ge 2.5 \sqrt n \, \log \frac{\mu_0}{\varepsilon} . $$
:::

证明计划分三步进行，细节见@exr:ipm-short-step-proof。

1. @eq:ipm-newton-system的第三行给出$(x_j + \Delta x_j)(s_j + \Delta s_j) = \sigma \mu + \Delta x_j \Delta s_j$。对满足$\langle \Delta x, \Delta s \rangle = 0$的$j$求和，得$\mu_+ = \sigma \mu$，从而$X_+ S_+ e - \mu_+ e = \Delta X \Delta S e$。
2. 取$\theta = 0.4$和$n(1 - \sigma)^2 = 0.16$时，@prop:ipm-newton-stays-near把$\lVert \Delta X \Delta S e \rVert$限制在$0.1886 \mu$以内，而由$\sigma \ge 0.6$可知该值至多为$\theta \sigma \mu = \theta \mu_+$。同一界沿从$(x, s)$到$(x_+, s_+)$的线段成立，并保持所有乘积为正，因此$x_+ > 0$且$s_+ > 0$。
3. $\sigma^k \le e^{-0.4 k / \sqrt n}$，且在所述$k$条件下，其值最多为$\varepsilon / \mu_0$。

该界增长如$\sqrt n$，每步需解一个线性方程组。@fig:ipm-short-step展示了$n = 2$时在乘积$x_j s_j$平面中的运行结果。

::: figure fig:ipm-short-step {fig=c4-ipm-short-step width=0.75}
短步法求解“最小化$x_1 + 2 x_2$，满足$x_1 + x_2 = 1$、$x \ge 0$”，从$x = (\frac12, \frac12)$、$y = -1$、$s = (2, 3)$出发。每个点是一对乘积$(x_1 s_1, x_2 s_2)$，坐标轴取对数坐标。虚线对角线是中心路径，着色带是$\mathcal{N}_2(0.4)$。该方法需$22$步到达$\mu < 10^{-3}$，且从第一步起各点就靠近对角线。
:::

该保证在实践中很慢。取$\sigma = 1 - 0.4/\sqrt n$，每步只把$\mu$缩小一个很小的因子。以标准形式取第5章的饮食问题，其中$n = 5$。该方法从中心路径上$\mu = 1$的点出发，需$94$步达到$\mu < 10^{-8}$，而定理的界为$103$（`TestShortStep`）。@fig:ipm-gap将此运行与下一节的方法比较，后者只需$6$步。

::: figure fig:ipm-gap {fig=c4-ipm-gap width=0.8}
在饮食问题上，对偶性度量$\mu_k$关于步数$k$在对数尺度下的图像。第一条线是从中心点、$\mu = 1$出发的短步法对应的线，是一条斜率为$\log \sigma$的直线，其中$\sigma = 0.821$。标出的点是从$x = s = e$、$y = 0$出发的@sec:ipm-primal-dual的Mehrotra方法，它在$6$步内达到$\mu \approx 4.9 \cdot 10^{-11}$。
:::

::: check chk:ipm-path-following
对于@fig:ipm-short-step的问题，检查初始点是否位于$\mathcal{N}_2(0.4)$中，计算$\sigma$以及经过$10$步后的对偶性度量。然后写出该问题在未知数为$x_1$、$x_2$和$y$时的方程@eq:ipm-relaxed-kkt。
:::
