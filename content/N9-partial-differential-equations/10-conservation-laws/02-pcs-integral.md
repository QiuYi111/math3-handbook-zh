---
title: 积分解
---

如同@sec:pfo-generalized，我们将方程乘以一个具有紧支集的函数$\psi \in C^1(\mathbb{R} \times [0, \infty))$，该函数在$t = 0$处的取值不必是$0$。若$u$是在$\mathbb{R} \times [0, \infty)$上属于类$C^1$的解，则分部积分将所有导数移至$\psi$。剩下的方程对有界函数仍有意义。

::: definition def:pcs-integral-solution (积分解)
设$f \in C^1(\mathbb{R})$，且设$g$在$\mathbb{R}$上有界且可测。函数$u$在$\mathbb{R} \times (0, \infty)$上为有界可测函数，若其是@eq:pcs-law的**积分解**，则
$$ \iint \big( u\psi_t + f(u)\psi_x \big) \, dx \, dt + \int_{-\infty}^\infty g(x)\psi(x, 0) \, dx = 0 $$ {#eq:pcs-integral}
对每个在$\mathbb{R} \times [0, \infty)$上具紧支集的$C^1$函数$\psi$。
:::

::: lean def:pcs-integral-solution
:::

许多书籍称“弱解”。该定义忽略了在测度为$0$的集合上的$u$的变化。一类在开集上属于$C^1$的积分解，满足该方程：对这个集合上的测试函数$\psi$，有@eq:pcs-integral给出$\iint (u_t + f(u)_x)\psi = 0$，因此连续函数$u_t + f(u)_x$是$0$。

实际中，我们分别检验方程$t > 0$和数据。对于函数$w(t)$，我们写$w(t) \to c$为$t \to 0$*对几乎所有的$t$*，如果存在一个测度为$0$的集合$N \subset (0, \infty)$，使得$w(t) \to c$当$t \to 0$时成立，且$t \notin N$。

::: lemma lem:pcs-start (初值条件) {lean="none: needs a cutoff in time with integrals of the data over bounded intervals, a computation not done here"}
设$u$有界且可测，对所有在$\mathbb{R} \times (0, \infty)$上的测试函数$\psi$，有$\iint (u\psi_t + f(u)\psi_x) \, dx \, dt = 0$，且
$$ \int_{-R}^R |u(x, t) - g(x)| \, dx \to 0 \quad \text{as } t \to 0 \text{ for almost all } t , \text{ for each } R > 0 . $$ {#eq:pcs-data}
则$u$是@eq:pcs-law的一个积分解。
:::

::: proof
设$\psi$如定义所示，设$\chi_\delta \in C^1(\mathbb{R})$是一个非减函数，当$t \le \delta$时取值为$0$，当$t \ge 2\delta$时取值为$1$。则$\psi\chi_\delta$是一个测试函数，所以
$$ \iint \big( u\psi_t + f(u)\psi_x \big) \chi_\delta \, dx \, dt + \int_\delta^{2\delta} \chi_\delta'(t) \Big( \int u\psi \, dx \Big) dt = 0 . $$
如$\delta \to 0$，第一项在没有$\chi_\delta$的情况下趋于积分，由控制收敛定理可知。由@eq:pcs-data可知，第二项的内积分在$t \to 0$下对几乎所有的$t$趋于$\int g(x)\psi(x, 0) \, dx$。由于$\chi_\delta' \ge 0$和$\int \chi_\delta' = 1$，第二项是这些值在$[\delta, 2\delta]$上的平均，因而具有相同的极限。
:::

## 跳跃的速度

现在让$u$沿曲线$x = \sigma(t)$移动，其中$\sigma$在开区间$I$上属于类$C^1$。设$D \subset \mathbb{R} \times I$是包含曲线一段的开集，设$D_-$和$D_+$分别为$D$在$x < \sigma(t)$和$x > \sigma(t)$处的部分。我们说$u$在$D$处沿曲线有跳跃，如果

- $u$有界，并且在$D_-$和$D_+$中属于$C^1$类，具有$u_t + f(u)_x = 0$。
- $u_-(t)$和$u_+(t)$是$u(x, t)$在$x \to \sigma(t)$处从左右两侧的极限，存在于曲线$D$上的每一点，并且在$t$内连续。

跳跃可能是$0$：我们允许$u_- = u_+$。对于一个量$q$，我们用$[q] = q_+ - q_-$表示右端值减去左端值。例如$[f(u)] = f(u_+) - f(u_-)$。@fig:pcs-jump展示了这种情况。

::: figure fig:pcs-jump {fig=n9-pcs-jump width=0.6}
$(x, t)$平面中的曲线$x = \sigma(t)$，左侧极限为$u_-$，右侧极限为$u_+$。向量$(1, -\sigma'(t))$垂直于该曲线。圆盘是测试函数的支撑集。
:::

::: theorem thm:pcs-rankine-hugoniot (跳跃的速度) {lean="none: needs the divergence theorem on the two sides of a C1 curve in the plane, which Mathlib does not have"}
设$f \in C^1(\mathbb{R})$，且设$u$沿曲线$x = \sigma(t)$在$D$中存在跳跃。则
$$ \iint \big( u\psi_t + f(u)\psi_x \big) \, dx \, dt = \int_I \big( \sigma'(t) \, [u] - [f(u)] \big) \, \psi(\sigma(t), t) \, dt $$ {#eq:pcs-jump-integral}
对$D$上的每个测试函数$\psi$。因此对所有这样的$\psi$，左边为$0$当且仅当
$$ \sigma'(t) \, [u] = [f(u)] $$ {#eq:pcs-rankine-hugoniot}
在曲线$D$上的每一点处。
:::

::: proof
我们先对$x < \sigma(t) - \varepsilon$积分，然后令$\varepsilon \to 0$，并在右边做同样的处理。

设$\psi$为定义在$D$上的检验函数，且在$D$之外设定$u\psi = 0$。在$D_-$上，方程给出$u\psi_t + f(u)\psi_x = (u\psi)_t + (f(u)\psi)_x$。

对$\varepsilon > 0$和$t \in I$，令$m(t) = \int_{-\infty}^{\sigma(t) - \varepsilon} u\psi \, dx$。函数$u\psi$在$x < \sigma(t)$上属于$C^1$类，且对大的$|x|$有$0$。因此$m$可导，并且在$I$的两端附近为$0$。导数为
$$ m'(t) = \int_{-\infty}^{\sigma(t) - \varepsilon} (u\psi)_t \, dx + \sigma'(t) \, (u\psi)(\sigma(t) - \varepsilon, t) . $$
$(f(u)\psi)_x$在相同半直线上的积分是$(f(u)\psi)(\sigma(t) - \varepsilon, t)$。我们将两项相加，并在$t$上积分。由于$\int_I m' \, dt = 0$，
$$ \int_I \int_{-\infty}^{\sigma(t) - \varepsilon} \big( u\psi_t + f(u)\psi_x \big) \, dx \, dt = \int_I \big( f(u) - \sigma'(t)u \big) \, \psi \, \Big|_{x = \sigma(t) - \varepsilon} \, dt . $$
现在令 $\varepsilon \to 0$。所有被积函数有界且在某个固定的紧集外恒为零。因此，控制收敛定理给出左边积分在 $x < \sigma(t)$ 上的结果，以及右边的 $f(u_-) - \sigma'u_-$ 乘以 $\psi(\sigma(t), t)$。

在半直线 $x > \sigma(t)$ 上，边界项具有相反的符号，因此这一部分给出 $-(f(u_+) - \sigma'u_+)$。和为 @eq:pcs-jump-integral。如果 @eq:pcs-jump-integral 中的括号等于 $0$，那么左侧也是如此。如果该曲线在某点处的括号不等于 $0$，则它在该点附近具有确定的符号，因为它是连续的。对于在 $\psi \ge 0$ 该点附近具有小支集且在该处 $\psi > 0$ 的检验函数，该积分不等于 $0$。
:::

方程@eq:pcs-rankine-hugoniot是**Rankine-Hugoniot条件**。对于$[u] \ne 0$，它说明跳跃的速度$s = \sigma'$为
$$ s = \frac{f(u_+) - f(u_-)}{u_+ - u_-} , $$ {#eq:pcs-speed}
弦$f$在$u_-$与$u_+$之间的斜率。根据中值定理，它等于某一点$w$处的速度$f'(w)$，该点位于$u_-$与$u_+$之间。

::: example ex:pcs-speeds (两种通量)
1. 对于 Burgers 方程 $s = \frac{u_+^2 - u_-^2}{2(u_+ - u_-)} = \frac12 (u_- + u_+)$，取两个值的平均值。数据 $1$对应于 $x < 0$，数据 $0$对应于 $x > 0$，具有积分解 $u = 1$对应于 $x < \frac t2$，以及 $u = 0$对应于 $x > \frac t2$。这些数据是按 @eq:pcs-data的意义给出的，因为 $\int |u(x, t) - g| \, dx = \frac t2$。
2. 对于交通流，通量为$s = 1 - u_- - u_+$。代入$u_- = \alpha$和$u_+ = 1$，得$-\alpha$，这正是@sec:pcs-opening中队尾的速度。
:::

若$[u] = 0$，则该条件对每条曲线都成立。因此，一个在曲线两侧满足方程的连续函数即使其导数发生跳跃，也满足积分方程。

后来，几条曲线会在一点相交 $p$。一个点并无妨害。设 $u$ 有界，且积分方程对所有支持集避开 $p$ 的检验函数成立。设 $\omega_r$ 是一个 $C^1$ 函数，在以 $p$ 为中心、半径为 $r$ 的圆盘上满足 $0$，在半径为 $2r$ 的圆盘之外满足 $1$，且满足 $0 \le \omega_r \le 1$ 和 $|\nabla \omega_r| \le \frac2r$。我们使用 $\psi\omega_r$。含有 $\nabla \omega_r$ 的项在面积为 $4\pi r^2$ 的集合上最多是常数倍的 $\frac1r$，因此当 $r$ 增大时，这些项趋于 $0$。$\psi$ 的积分方程由此成立。同样的论证也适用于 @sec:pcs-entropy 的不等式。

::: pitfall pit:pcs-multiply (相同的光滑方程，另一条法则)
将 Burgers 方程乘以 $u$。对于光滑的 $u$，结果 $(\frac12 u^2)_t + (\frac13 u^3)_x = 0$等价于其中 $u \ne 0$。对于跳跃情况，则是另一条规律，具有另一速度（@exr:pcs-other-law）。所守恒的量决定了哪一条规律是正确的。
:::

::: check chk:pcs-integral
1. 求从$u_- = 2$到$u_+ = -1$的跃迁速度，对应通量$\frac12 u^2$和$u^3$。
2. 设 $f(u) = bu$。哪些速度是可能的？与 @ex:pfo-jump比较。
3. 若在$u = 0$时取$x < \frac t2$、在$u = 1$时取$x > \frac t2$，这是 Burgers 方程的积分解吗？
:::
