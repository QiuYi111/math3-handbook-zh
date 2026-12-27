---
title: 三线定理
---

设$S = \{ z \in \mathbb{C} : 0 \le \operatorname{Re} z \le 1 \}$，这是一个闭带状区域。在$S(\mu)$和$S(\nu)$中，字母仍表示简单函数。最大模原理用函数在边界上的值来控制它在有界区域内的值。这个带状区域无界，所以下面的证明要把函数乘以一个在无穷远处趋于$0$的因子。

::: theorem thm:hip-three-lines (三线定理)
设$F$在$S$上连续有界，且在$S$内全纯。对$0 \le x \le 1$，令$M_x = \sup_{y \in \mathbb{R}} |F(x + iy)|$。则
$$ M_x \le M_0^{1 - x} M_1^{x} \qquad (0 < x < 1) . $$ {#eq:hip-three-lines}
:::

::: proof
设$\delta > 0$，并令$m_0 = M_0 + \delta$和$m_1 = M_1 + \delta$，使这些数都不等于$0$。对$\varepsilon > 0$，设
$$ G(z) = F(z) \, m_0^{z - 1} m_1^{-z} , \qquad G_\varepsilon(z) = G(z) \, e^{\varepsilon (z^2 - 1)} . $$
取$z = x + iy$，有$|m_0^{z-1} m_1^{-z}| = m_0^{x-1} m_1^{-x}$。所以$G$有界，比如$|G| \le K$，并且在带状区域的$x = 0$和$x = 1$两条边上有$|G| \le 1$。

其次，在$S$上有$\operatorname{Re}(z^2 - 1) = x^2 - 1 - y^2 \le -y^2$，所以$|G_\varepsilon(z)| \le |G(z)| \, e^{-\varepsilon y^2}$。取$R$，使$K e^{-\varepsilon R^2} \le 1$。则$|G_\varepsilon| \le 1$在矩形$0 \le x \le 1$的四条边上成立，在$|y| \le R$上也成立；由@cor:cif-maximum-boundary可知在内部也成立。当$|y| \ge R$时，由$R$的选取，同样的界也成立。所以对每个$\varepsilon > 0$，$|G_\varepsilon| \le 1$在$S$上成立。

对固定的$z$，令$\varepsilon \to 0$。则$|G(z)| \le 1$，即$|F(z)| \le m_0^{1-x} m_1^{x}$。现在令$\delta \to 0$。
:::

::: lean thm:hip-three-lines
:::

这是哈达玛的**三条线定理**。在进行代换$z \mapsto a + (b - a) z$后，该定理对每一个带状区域$a \le \operatorname{Re} z \le b$都成立。因此，若$F$不是$0$，则$x \mapsto \log M_x$在$[0, 1]$上是凸的。

::: example ex:hip-three-lines (两个函数)
设$m_0, m_1 > 0$和$F(z) = m_0^{1-z} m_1^{z}$。则$M_x = m_0^{1-x} m_1^x$，所以该定理给出了仅用$M_0$和$M_1$的最佳界。

设$F(z) = e^{3z^2 - 2z}$。这里$M_x = e^{3x^2 - 2x}$，$M_0 = 1$，且$M_1 = e$。定理表明$M_x \le e^x$。在$x = \frac13$处，@eq:hip-three-lines的两边分别是$0.7165$和$1.3956$。@fig:hip-three-lines显示这两条曲线。
:::

::: figure fig:hip-three-lines {fig=n13-hip-three-lines width=0.7}
$M_x$在直线$\operatorname{Re} z = x$上的上确界$|e^{3z^2 - 2z}|$，用对数尺度表示。曲线$\log M_x = 3x^2 - 2x$是凸的，并位于从$x = 0$到$x = 1$的弦的下方。
:::

## 允许多大的增长

若对$F$的增长不加条件，定理就不成立。取$F(z) = e^{-i e^{\pi i z}}$。当$z = x + iy$时，有$-i e^{\pi i z} = e^{-\pi y} (\sin \pi x - i \cos \pi x)$，所以
$$ |F(x + iy)| = \exp\big( e^{-\pi y} \sin \pi x \big) . $$ {#eq:hip-bad-growth}
在带状区域的两条边$|F| = 1$上。在直线$x = \frac12$上，当$y < 0$时其大小为$\exp(e^{\pi |y|})$。

::: proposition prop:hip-growth (带增长条件的三线定理) {lean="none: Mathlib has the bounded case, and its Phragmen-Lindelof file has a strip version with other hypotheses"}
设$F$在$S$上连续，在$S$内全纯。假设存在常数$A \ge 0$和$0 \le a < \pi$，使
$$ |F(x + iy)| \le \exp\big( A e^{a |y|} \big) \qquad (0 \le x \le 1, \ y \in \mathbb{R}) . $$ {#eq:hip-growth}
若在$\operatorname{Re} z = 0$上有$|F| \le M_0$，且在$\operatorname{Re} z = 1$上有$|F| \le M_1$，则@eq:hip-three-lines成立。
:::

::: proof
设$G$如上一个证明中那样。它满足@eq:hip-growth，其中的$A$是另一个常数。设$a < b < \pi$，令$G_\varepsilon(z) = G(z) \exp\big( {-2\varepsilon} \cos( b (z - \frac12) ) \big)$。$\cos(b(z - \frac12))$的实部为$\cos(b(x - \frac12)) \cosh(by) \ge \cos(\frac b2) \cosh(by)$，并且$c = \cos \frac b2 > 0$，因为$b < \pi$。所以
$$ |G_\varepsilon(x + iy)| \le |G(x + iy)| \, e^{-2\varepsilon c \cosh(by)} \le \exp\big( A e^{a|y|} - \varepsilon c \, e^{b|y|} \big) . $$
当$|y| \to \infty$时，右边趋于$0$，因为$b > a$；在带状区域的两条边上，$|G_\varepsilon| \le |G| \le 1$。如前所述，最大模原理给出$|G_\varepsilon| \le 1$在$S$上成立，$\varepsilon \to 0$又给出$|G| \le 1$。
:::

函数@eq:hip-bad-growth满足$a = \pi$，所以$a < \pi$不能减弱为$a \le \pi$。映射$z \mapsto e^{i\theta z}$把带状区域映成角度为$\theta$的扇形。在无穷远处，条件变成@prop:uncp-phragmen-lindelof中的条件。

::: check chk:hip-three-lines
1. 设$F(z) = \frac{1}{1 + z}$。求$M_x$，并验证$\log M_x$是凸函数。
2. 假设$F$如定理中那样，且$M_0 = 0$。$F$是多少？
3. 函数$e^{z^2}$和$e^{-z^2}$中，哪一个在$S$上有界？@prop:hip-growth是否适用于另一个？
:::
