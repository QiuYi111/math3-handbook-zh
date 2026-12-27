---
title: 单调性公式
---

设$V$是平稳的，考察以点$x$为中心的球中的质量。对于过$x$的平面，质量为$\omega_m r^m$。对平稳变流形，当$r$增大时，质量与$r^m$的商不会减小。这一事实控制着密度、面积的下界和极限。证明中沿从$x$出发的射线平移。

::: theorem thm:vrfd-monotonicity (单调性公式) {lean="none: Mathlib has no varifolds"}
设$V$是$U$中的变流形，平均曲率有界于$\Lambda$，设$x \in U$和$B(x, R) \subset U$。则
$$ r \mapsto e^{\Lambda r} \, r^{-m} \, \lVert V \rVert(B(x, r)) $$ {#eq:vrfd-quotient}
在$(0, R)$上不减小。对于$0 < \rho < \sigma < R$，它从$\rho$到$\sigma$的增量至少为
$$ \int_{(B(x, \sigma) \setminus B(x, \rho)) \times \mathbf{G}(n, m)} \frac{|P_{S^\perp}(y - x)|^2}{|y - x|^{m + 2}} \, dV(y, S) . $$ {#eq:vrfd-increase}
如果$V$是平稳的，那么$r^{-m} \lVert V \rVert(B(x, r))$的增量等于@eq:vrfd-increase。
:::

我们称之为**面积单调性公式**。当切平面包含指向$x$的方向时，被积函数为$0$。所以当曲面由从$x$出发的射线构成时，该商为常数。

::: proof
设$x = 0$和$\mu = \lVert V \rVert$。设$\gamma \colon \mathbb{R} \to [0, 1]$属于$C^1$类且非增，在$(-\infty, \frac12]$上$\gamma = 1$，在$[1, \infty)$上$\gamma = 0$。对$0 < r < R$，取域$X(y) = \gamma(\frac{|y|}{r}) y$。它属于$C^1$类，其支撑包含在$\overline{B}(0, r) \subset U$中。设
$$ q(y, S) = \frac{|P_{S^\perp} y|^2}{|y|^2} \quad (q = 0 \text{ for } y = 0) , \qquad I(r) = \int \gamma \Big( \frac{|y|}{r} \Big) d\mu , \qquad J(r) = \int \gamma \Big( \frac{|y|}{r} \Big) q \, dV . $$

*散度。* 我们有$\operatorname{div}_S y = m$和$y \cdot P_S y = |P_S y|^2 = |y|^2(1 - q)$。所以
$$ \operatorname{div}_S X = m \gamma \Big( \frac{|y|}{r} \Big) + \gamma' \Big( \frac{|y|}{r} \Big) \frac{|y|}{r} (1 - q) = m \gamma \Big( \frac{|y|}{r} \Big) - (1 - q) \, r \, \frac{\partial}{\partial r} \gamma \Big( \frac{|y|}{r} \Big) . $$
$r$的导数在$r$所在的紧区间上有界，因此可以积分：
$$ \delta V(X) = m I(r) - r I'(r) + r J'(r) . $$ {#eq:vrfd-derivative-identity}

*不等式。* 由@eq:vrfd-derivative-identity得$(r^{-m} I)' = r^{-m} J' - r^{-m-1} \delta V(X)$。由@eq:vrfd-bounded-curvature得$|\delta V(X)| \le \Lambda \int \gamma(\frac{|y|}{r}) |y| \, d\mu \le \Lambda r I(r)$。因此
$$ \big( e^{\Lambda r} r^{-m} I(r) \big)' \ge e^{\Lambda r} r^{-m} J'(r) \ge r^{-m} J'(r) \ge 0 , $$ {#eq:vrfd-smooth-monotone}
因为$\gamma(\frac{|y|}{r})$在$r$上不减。若$\delta V = 0$，则$(r^{-m} I)' = r^{-m} J'$。

*积分。* 将@eq:vrfd-smooth-monotone从$\rho$积分到$\sigma$。右边等于$\int g \, q \, dV$，其中
$$ g(y) = \int_\rho^\sigma r^{-m} \frac{\partial}{\partial r} \gamma \Big( \frac{|y|}{r} \Big) dr = \Big[ r^{-m} \gamma \Big( \frac{|y|}{r} \Big) \Big]_{r = \rho}^{r = \sigma} + m \int_\rho^\sigma r^{-m-1} \gamma \Big( \frac{|y|}{r} \Big) dr . $$

*极限。* 取一列函数$\gamma$，递增趋于集合$(-\infty, 1)$的指示函数。只用到$0$附近的$\gamma = 1$性质，所以过渡可以靠近$1$。于是对*每个*$r \in (0, R)$都有$I(r) \to \mu(B(0, r))$。函数$g$以$3 \rho^{-m}$为界，且在$B(0, \sigma)$外为零。其极限在$|y| < \rho$和$|y| \ge \sigma$时为$0$。对$\rho \le |y| < \sigma$它为$\sigma^{-m} + (|y|^{-m} - \sigma^{-m}) = |y|^{-m}$。所以由控制收敛定理，$\int g q \, dV$趋于@eq:vrfd-increase。
:::

@fig:vrfd-monotonicity展示了三个曲面的商。

::: figure fig:vrfd-monotonicity {fig=n20-vrfd-monotonicity width=0.95}
空间中三个静止曲面的商$\frac{\lVert V \rVert(B(x, r))}{\pi r^2}$。对于平面，它为$1$。对于悬链面及其颈部的一点，它从$1$上升至$2$。对于三个半平面及距棱为$1$的一点，它在$r = 1$之前为$1$，随后上升至$\frac32$。
:::

::: corollary cor:vrfd-density (密度与支撑集) {lean="none: Mathlib has no varifolds"}
设$V$在$U$中的平均曲率以$\Lambda$为界。

1. 在每一个$x \in U$处，密度$\Theta^m(\lVert V \rVert, x)$存在且有限。若$B(x, r) \subset U$，则$\lVert V \rVert(B(x, r)) \ge e^{-\Lambda r} \, \Theta^m(\lVert V \rVert, x) \, \omega_m r^m$。
2. 密度是上半连续的：若在$U$中$x_j \to x$，则$\limsup_j \Theta^m(\lVert V \rVert, x_j) \le \Theta^m(\lVert V \rVert, x)$。
3. 假设$\Theta^m(\lVert V \rVert, x) \ge 1$对$\lVert V \rVert$-几乎处处$x$成立，例如$V$是积分变分集。那么对$\lVert V \rVert$的支撑中的每一点$x$，这都成立，且
$$ \lVert V \rVert(B(x, r)) \ge e^{-\Lambda r} \omega_m r^m \qquad \text{if } B(x, r) \subset U . $$ {#eq:vrfd-lower-mass}
支撑$M$在$U$的紧子集上有有限测度$\mathcal{H}^m$，而积分$V$是$\mathbf{v}(M, \Theta^m(\lVert V \rVert, \cdot))$。
:::

::: proof
设$\mu = \lVert V \rVert$。*第一部分。* 商@eq:vrfd-quotient在$r \to 0$时有极限，且$e^{\Lambda r} \to 1$。所以$\frac{\mu(B(x, r))}{\omega_m r^m}$有相同的极限，只差因子$\omega_m$。闭球给出相同的极限，因为对每个$\varepsilon > 0$都有$B(x, r) \subset \overline{B}(x, r) \subset B(x, (1 + \varepsilon) r)$。该极限不超过商在$r$处的值。对$B(x, r) \subset U$，取趋于$r$的半径。

*第二部分。* 设$B(x, 2r) \subset U$和$|x_j - x| < r$。由第一部分
$$ \Theta^m(\mu, x_j) \, \omega_m r^m \le e^{\Lambda r} \mu(B(x_j, r)) \le e^{\Lambda r} \mu \big( B(x, r + |x_j - x|) \big) . $$
当$j \to \infty$时，右边趋于至多$e^{\Lambda r} \mu(\overline{B}(x, r))$。除以$\omega_m r^m$并令$r \to 0$。

*第三部分。* 密度至少为$1$的点在支撑中稠密，因为支撑中每点周围的球都有正权重。由第二部分，支撑中所有点的密度都至少为$1$，第一部分给出@eq:vrfd-lower-mass。由@thm:hcov-density-comparison，对紧的$K$有$\mathcal{H}^m(M \cap K) \le \mu(K) < \infty$。设$V = \mathbf{v}(M', \theta)$是积分的。除去一个零测集，$M'$是密度为正的点集。所以除去一个零测集它是$M$的子集，且$M$中所有点都有正密度。
:::

可求长变分集可以稠密而不填满任何东西，如@ex:rcfb-dense。第三部分排除了平均曲率有界的积分变分集出现这种情形：它生活在一个局部面积有限的闭集上。第三部分还表明，通过球心、内部无边界的整数重数的静止曲面，其面积至少等于一个平坦圆盘的面积。

::: example ex:vrfd-three-halves (三个半平面)
设$V$由$\mathbb{R}^3$中的三个半平面组成，它们有公共棱，夹角为$120°$。由@ex:vrfd-rays它静止。棱上一点周围的球内包含三个半圆盘，所以该处的密度为$\frac32$。离开棱，密度在各片上为$1$。

它不是整数，但$V$仍是积分的。定义只要求在几乎处处为整数，而棱的$\mathcal{H}^2$测度为零。棱上的密度$\frac32$至少等于附近密度$1$的极限。因此这个例子显示了跃变，这正是@cor:vrfd-density第二部分所允许的方向。
:::

::: example ex:vrfd-catenoid (悬链面的商)
悬链面$x_1^2 + x_2^2 = \cosh^2 x_3$具有$\vec H = 0$。取颈部的点$p = (1, 0, 0)$。在柱坐标系中，面积元素为$\cosh^2 z \, d\omega \, dz$。点$(\cosh z \cos \omega, \cosh z \sin \omega, z)$位于$B(p, r)$中，当且仅当$\cosh^2 z - 2 \cosh z \cos \omega + 1 + z^2 < r^2$。软件包`varifolds`中的程序`CatenoidRatio`对$\omega$求解，并对$z$积分：

| $r$ | $0.1$ | $1$ | $2$ | $5$ | $10$ | $20$ |
| --- | --- | --- | --- | --- | --- | --- |
| 商 | $1.001$ | $1.113$ | $1.455$ | $1.749$ | $1.875$ | $1.948$ |

对于$r \to 0$，曲面看起来像它的切平面。对于$r \to \infty$，两部分看起来像两个平行的平面，它们除以$r$后合到一起：高度只按$\log r$增长。所以极限是$2$。
:::

::: check chk:vrfd-monotonicity
1. 在证明中，$\gamma$的哪个性质使得$J' \ge 0$成立？
2. $B(0, 1)$中一个驻定的整变分场，其质量为$1.9 \, \omega_m$。点$0$可以有哪些密度？
3. 设$V = \mathcal{H}^2 \llcorner D \otimes \delta_S$，其中$D \subset \mathbb{R}^2$是圆盘，$S$是直线，$n = 2$且$m = 1$。在$D$的点上，哪一个密度对$V$成立？$V$在$D$内部是否驻定？
:::
