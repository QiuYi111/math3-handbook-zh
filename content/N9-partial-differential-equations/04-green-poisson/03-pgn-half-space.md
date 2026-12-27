---
title: 半空间
---

## 一个电荷及其像电荷

设 $\mathbb{R}^n_+ = \{ x \in \mathbb{R}^n : x_n > 0 \}$。一个电荷位于 $x \in \mathbb{R}^n_+$，边界平面为电势为 $0$的导体。我们寻找一个在半空间内调和且在平面上等于 $\Phi(y - x)$的函数。设
$$ x^* = (x_1, \dots, x_{n-1}, -x_n) $$
是$x$的镜像。平面上一点$y$到$x$的距离等于到$x^*$的距离。因此$\Phi(y - x^*)$在平面上具有正确的值。其奇点位于$x^*$，在半空间之外。这是**镜像法**：用位于区域外的电荷代替导体（@fig:pgn-images）。

::: figure fig:pgn-images {fig=n9-pgn-images width=0.95}
(a) 点 $+1$ 在 $x$ 处的电荷及其在 $x^*$ 处的像 $-1$，上半平面的等势曲线。在平面上，这两个电势相互抵消。 (b) 半平面的泊松核相对于 $y$，对于位于高度 $1$、$\frac12$ 和 $\frac14$ 的点。每条曲线下方的面积均为 $1$。
:::

我们定义
$$ G(x, y) = \Phi(y - x) - \Phi(y - x^*) , \qquad x \in \mathbb{R}^n_+ , \ y \in \overline{\mathbb{R}^n_+} , \ y \ne x . $$ {#eq:pgn-half-space-green}
这个半空间是无界的，所以@def:pgn-green无法覆盖它。但$G$具有相同的性质。它在$y_n = 0$处为零。在内部为正，因为$y$比到$x$和$x^*$的距离更近，而$\Phi$随距离减小。它具有对称性，因为$|y - x^*| = |y^* - x|$。对于所有$n \ge 2$，当$|y| \to \infty$趋于无穷时，它趋近于$0$。

法向量是 $-e_n$，所以 $-\partial_\nu G$是 $G$关于 $y_n$的导数。由 @eq:pgn-gradient，对 $y_n = 0$，
$$ -\partial_\nu G(x, y) = \frac{x_n}{n\omega_n |x - y|^n} + \frac{x_n}{n\omega_n |x^* - y|^n} = \frac{2 x_n}{n \omega_n |x - y|^n} . $$ {#eq:pgn-half-space-kernel}
我们称这个函数为$P(x, y)$，其中$x \in \mathbb{R}^n_+$和$y \in \mathbb{R}^{n-1}$是平面上的一个点。这里$-P(x, y)$是$x$将电荷分布到平面上的密度。

## 泊松公式

公式@eq:pgn-green-solution提示了解法$\int P(x, y) g(y) \, dy$。该公式对无界集合未被证明，因此我们直接验证结果。

kernel的质量总和是$1$。为了看出这一点，将$y = x' + x_n w$与$x' = (x_1, \dots, x_{n-1})$相乘。因子$x_n$得以约去，且在$\mathbb{R}^{n-1}$中使用极坐标与$|w| = \tan\theta$相结合得到
$$ \int_{\mathbb{R}^{n-1}} P(x, y) \, dy = \frac{2}{n\omega_n} \int_{\mathbb{R}^{n-1}} \frac{dw}{(1 + |w|^2)^{n/2}} = \frac{2 (n - 1) \omega_{n-1}}{n \omega_n} \int_0^{\pi/2} \sin^{n-2}\theta \, d\theta . $$ {#eq:pgn-half-space-mass}
设 $W_m = \int_0^{\pi/2} \sin^m \theta \, d\theta$。单位球的切片得到 $\omega_n = 2\omega_{n-1} W_n$，且分部积分得到 $n W_n = (n - 1) W_{n-2}$。因此 $n \omega_n = 2 (n - 1) \omega_{n-1} W_{n-2}$，质量为 $1$。

::: proposition prop:pgn-half-space (半空间的泊松公式) {lean="none: Mathlib has no Poisson kernel of the half-space and no boundary limits of its integral"}
设$g$在$\mathbb{R}^{n-1}$上有界且连续，且
$$ u(x) = \int_{\mathbb{R}^{n-1}} P(x, y) \, g(y) \, dy = \frac{2 x_n}{n\omega_n} \int_{\mathbb{R}^{n-1}} \frac{g(y)}{|x - y|^n} \, dy , \qquad x_n > 0 . $$ {#eq:pgn-half-space-formula}
然后$u$在$\mathbb{R}^n_+$、$|u| \le \sup |g|$和$u(x) \to g(y_0)$上是调和的，且在$x \to (y_0, 0)$中成立，对每一个$y_0 \in \mathbb{R}^{n-1}$而言。在有界函数中，这是在$\mathbb{R}^n_+$上具有这些边界值的唯一调和函数。
:::

@exr:pgn-half-space 要求给出证明。存在性部分的步骤与 @thm:pgn-poisson-ball 中球的情况证明相同，下一节会完整给出。唯一性部分使用了 @prop:pgn-reflection，其证明依赖于球的公式，而不依赖于本节内容。

没有“有界”这个词，该命题是错误的：函数$x_n$是调和的，且在平面上是$0$的。

::: example ex:pgn-half-plane (半平面)
对于$n = 2$我们有$n\omega_n = 2\pi$。上半平面的格林函数及其泊松核是
$$ G(x, y) = \frac{1}{2\pi} \log \frac{|y - x^*|}{|y - x|} , \qquad P(x, y) = \frac{1}{\pi} \, \frac{x_2}{(x_1 - y)^2 + x_2^2} . $$ {#eq:pgn-half-plane}
设边界上的射线 $y > 0$ 的温度为 $1$，射线 $y < 0$ 的温度为 $0$。该积分等于 $u = \frac12 + \frac1\pi \arctan \frac{x_1}{x_2}$。这等于 $1 - \frac{\theta}{\pi}$，其中包含 $x$ 的极角 $\theta$。函数 $g$ 在 $0$ 处跃变，且在该点 $u$ 无极限：沿从 $0$ 出发的每条射线，它都有另一个常数值。在所有其他边界点 $u$ 处，函数取值为 $g$。
:::

## 一个以上的镜子

两个相互垂直的导体需要三个像。

::: example ex:pgn-quarter-plane (四分之一平面)
设$Q = \{ x_1 > 0, \ x_2 > 0 \}$和$x = (a, b) \in Q$。将电荷$-1$置于$(a, -b)$处，使轴$x_2 = 0$上的电势为$0$。这破坏了另一轴的对称性。将$-1$置于$(-a, b)$，并将$+1$置于$(-a, -b)$。此时两个轴成为对称轴，在这些轴上四个电势成对抵消。所以
$$ G(x, y) = \frac{1}{2\pi} \log \frac{|y - (a, -b)| \, |y - (-a, b)|}{|y - (a, b)| \, |y - (-a, -b)|} . $$ {#eq:pgn-quarter-plane}
对于$x = (1, 1)$和$y = (2, 1)$来说，这是$\frac{1}{2\pi} \log \frac{\sqrt5 \cdot 3}{1 \cdot \sqrt{13}} = 0.0988$。在半平面$x_2 > 0$中，其值为$\frac{1}{2\pi} \log \sqrt5 = 0.1281$。第二道冷壁使其降低。
:::

$60°$的一个角落需要五张图像，而一个角$\frac{\pi}{k}$需要$2k - 1$。对于大多数角度，图像永远不会闭合，或者其中一张会落入该区域本身。对于两平面之间的板状区域，存在无穷多张图像。

::: check chk:pgn-half-space
1. 一个单位电荷位于导体平面之上高度$a$处，处于$\mathbb{R}^3$中。该电荷在平面上引起的电荷密度最大值出现在何处？其大小是多少？
2. $\int_{|y| < x_n} P(x, y) \, dy$对于$x = (0, x_n)$和$n = 2$是什么？
3. 设 $g \to 0$ 等于 $|y| \to \infty$。证明 $u(0, x_n) \to 0$ 等于 $x_n \to \infty$。
:::
