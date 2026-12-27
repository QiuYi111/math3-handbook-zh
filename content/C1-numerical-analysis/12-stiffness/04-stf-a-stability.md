---
title: A-稳定性与L-稳定性
---

刚性问题有实部为很大负数的特征值 $\lambda$，而我们只想按精度来选取 $h$。这时 $h \lambda$ 可以位于左半平面中的任意位置，方法在那里都应当稳定。Dahlquist 在 1963 年给这一性质命名 [@dahlquist1963]。

::: definition def:stf-a-stable (A-稳定方法)
如果一种方法的绝对稳定区域包含闭左半平面，就称该方法是 **A-稳定** 的：
$$ \mathbb{C}^{-} = \{ z \in \mathbb{C} : \operatorname{Re} z \le 0 \} \subseteq \mathcal{S} . $$
:::

::: lean def:stf-a-stable
:::

由@prop:stf-linear-system可知，将A-稳定的龙格-库塔方法应用于$y' = J y$，当$J$为可对角化的矩阵且其特征值具有$\operatorname{Re} \lambda_i \le 0$时，对每一个$h > 0$均有$\lVert y_n \rVert_2 \le \kappa(V) \lVert y_0 \rVert_2$。稳定性不产生步长限制。

## 隐式欧拉法和梯形法

::: proposition prop:stf-trapezoid-a-stable (两种A-稳定方法)
隐式欧拉法和梯形法都是 A-稳定的。梯形法的区域恰好是 $\mathbb{C}^{-}$，隐式欧拉法的区域是圆盘 $\lvert z - 1 \rvert < 1$ 的外部。
:::

::: proof
对隐式欧拉法，$\lvert R(z) \rvert = 1/\lvert 1 - z \rvert \le 1$ 当且仅当 $\lvert z - 1 \rvert \ge 1$；并且对每个满足 $\operatorname{Re} z \le 0$ 的 $z$，都有 $\lvert z - 1 \rvert \ge 1$。对梯形法，
$$ \lvert R(z) \rvert = \frac{\lvert 2 + z \rvert}{\lvert 2 - z \rvert} = \frac{\lvert z - (-2) \rvert}{\lvert z - 2 \rvert} , $$
它至多为 1，当且仅当 $z$ 到 $-2$ 的距离不大于到 $2$ 的距离，也就是当 $\operatorname{Re} z \le 0$ 时。
:::

::: lean prop:stf-trapezoid-a-stable
:::

显式方法做不到这一点。原因很简单：它们的稳定性函数是多项式，而非常数多项式是无界的。

::: theorem thm:stf-explicit-not-a-stable (显式方法不是 A-稳定的)
相容的显式龙格-库塔方法，或相容且零稳定的显式线性多步方法，其绝对稳定区域是有界的。特别地，这样的方法都不是 A-稳定的。
:::

::: proof
对显式龙格-库塔方法，由 @thm:stf-stability-function 知 $R$ 是多项式，并且 $R(z) = 1 + z + O(z^{2})$。所以 $R$ 不是常数，且当 $\lvert z \rvert \to \infty$ 时 $\lvert R(z) \rvert \to \infty$。于是某个圆盘之外有 $\lvert R(z) \rvert > 1$，而 $\mathcal{S}$ 位于这个圆盘内。

对显式多步法，$\beta_k = 0$ 且 $\alpha_k = 1$，所以对每个 $z$，$\rho - z \sigma$ 的次数为 $k$ 且首项系数为 1。由相容性得 $\sigma(1) = \rho'(1)$，而由零稳定性知 $\rho$ 的根 1 是单根，所以 $\sigma(1) \ne 0$。设 $\beta_m \ne 0$ 是 $\sigma$ 中下标最大的非零系数，下标为 $m$；那么 $m < k$。$\rho - z \sigma$ 中 $\zeta^{m}$ 的系数是 $\alpha_m - z \beta_m$。由韦达公式，它等于（差一个符号）$k$ 个根中每 $k - m$ 个的乘积之和。若所有根都在闭单位圆盘内，这个和的大小至多为 $\binom{k}{m}$。但当 $\lvert z \rvert \to \infty$ 时 $\lvert \alpha_m - z \beta_m \rvert \to \infty$。因此当 $\lvert z \rvert$ 很大时，有某个根在圆盘外，于是 $z \notin \mathcal{S}$。
:::

::: lean thm:stf-explicit-not-a-stable
:::

## 最大原理检验

检查有理函数 $R$ 是否 A-稳定，不必检验半平面的每个点，只看边界就够了。

::: proposition prop:stf-maximum-principle (在虚轴上的测试) {lean="none: the proof needs the maximum modulus principle for a rational function on the left half plane, and it is long"}
若一个龙格-库塔方法的稳定性函数为 $R$，则它是 A-稳定的，当且仅当 $R$ 在 $\mathbb{C}^{-}$ 中没有极点，且对所有实数 $y$ 都有 $\lvert R(i y) \rvert \le 1$。
:::

::: proof
如果该方法是A-稳定的，则$\lvert R \rvert \le 1$在$\mathbb{C}^{-}$上成立。于是$R$在该处没有极点，虚轴落在$\mathbb{C}^{-}$中。反之，若这两个条件都成立，则$R$在包含$\mathbb{C}^{-}$的一个开集上全纯。因为$R$是有理函数，极限$R(\infty) = \lim_{\lvert z \rvert \to \infty} R(z)$在$\mathbb{C} \cup \{ \infty \}$中存在，并且$\lvert R(\infty) \rvert = \lim_{y \to \infty} \lvert R(i y) \rvert \le 1$。取$\varepsilon > 0$，并取足够大的$r$，使$\lvert R(z) \rvert \le 1 + \varepsilon$对$\lvert z \rvert \ge r$成立。在闭半圆盘$\{ \lvert z \rvert \le r , \ \operatorname{Re} z \le 0 \}$上，由最大模原理可知，$\lvert R \rvert$的模不超过它在边界上的最大值，而这个最大值至多为$1 + \varepsilon$：在虚轴的那段上不超过1，在弧上不超过$1 + \varepsilon$。由于$\varepsilon$和$r$是任意的，所以$\lvert R(z) \rvert \le 1$在$\mathbb{C}^{-}$上成立。
:::

高斯法带有两个阶段，取@sec:stf-implicit-rk时，有$R(z) = (1 + z/2 + z^{2}/12)/(1 - z/2 + z^{2}/12)$。分母的根是$3 \pm i \sqrt{3}$，它们位于右半平面。在$i y$处，分子的值等于分母在$i y$处值的复共轭，因此$\lvert R(i y) \rvert = 1$。由@prop:stf-maximum-principle，该方法是A-稳定的，阶数为4。

## L-稳定性

A-稳定性本身并不能使快速分量消失。梯形法具有$R(z) \to -1$作为$z \to -\infty$。在具有$h \lambda = -1000$的分量上，它每步将误差乘以$R(-1000) = -0.996$：误差在每步改变符号且缓慢衰减，而精确分量在一步之后便消失了。隐式欧拉法具有$R(-1000) = 1/1001$。

::: definition def:stf-l-stable (L-稳定方法)
如果龙格-库塔方法是A-稳定的，并且满足$\lim_{z \to \infty} R(z) = 0$，就称它是**L-稳定**的。
:::

::: lean def:stf-l-stable
:::

隐式欧拉法是L-稳定的，梯形法和所有高斯法都不是。@fig:stf-l-stability对四种方法比较了$\lvert R(-x) \rvert$和$e^{-x}$。当$x \le 1$时，四种方法都与指数解一致；当$x$较大时，它们出现差异，这时只有L-稳定的方法起阻尼作用。L-稳定方法在$x$为中等大小时，阻尼可能较弱：五阶Radau IIA方法有$R(z) \approx -3/z$，这个值大于隐式欧拉法在$x > 15$时的值$1/(1 + x)$，但它趋于0。

::: figure fig:stf-l-stability {fig=c1-stf-l-stability width=0.8}
在对数尺度上，$\lvert R(-x) \rvert$表示$0.1 \le x \le 10^{4}$，其中$e^{-x}$（灰色）。隐式欧拉法给出$1/(1 + x)$，而五阶Radau IIA法衰减如$3/x$。梯形法在$x = 2$处为零，之后趋近于1。四阶高斯法在$x = 3.46$处取得最小值$0.072$，之后趋近于1。
:::

## A($\alpha$)-稳定性

对于多步法，@sec:stf-second-barrier中的第二个障碍排除了阶数高于2的A稳定性。O. Widlund 提出了一种较弱的性质[@widlund1967]。许多刚性问题的特征值接近负实轴，因此通常只需一个围绕该区域的扇形即可。

::: definition def:stf-a-alpha (A(α)-稳定方法)
设$0 < \alpha \le \pi/2$。若方法的区域包含扇区$\{ z \ne 0 : \lvert \arg(-z) \rvert \le \alpha \}$，则称该方法是**A(α)-稳定**的。
:::

::: lean def:stf-a-alpha
:::

A-稳定性就是A($\pi/2$)-稳定性。在@fig:stf-bdf-regions中，虚线标出了BDF1到BDF6最大的这种扇区。这个角度是$\lvert \arg(-z) \rvert$在边界轨迹上位于左半平面的点$z$处所取的最小值。BDF1和BDF2是A-稳定的，BDF3到BDF6则对应$\alpha = 86.03°$、$73.35°$、$51.84°$和$17.84°$。小的$\alpha$是一种真实的限制：特征值满足$\arg(-\lambda)$接近$90°$时（例如轻阻尼振动），步长中等时用BDF6可能不稳定。

::: pitfall pit:stf-a-stable-not-enough (A-稳定并不等同于优秀。)
A-稳定方法在刚性线性问题上不会无限增长，但仍可能给出差的结果。用梯形法并取大步长时，快速分量每步都变号，并且衰减缓慢，如@fig:stf-l-stability所示。求解刚性问题的求解器需要在无穷远处有强阻尼，也就是要用L-稳定方法，或者让起始更平滑。
:::

::: check chk:stf-a-stability
1. 求隐式欧拉法的$\lvert R(i y) \rvert$。该方法是 L-稳定的吗？
2. 证明$\theta$法$y_{n + 1} = y_n + h ((1 - \theta) f_n + \theta f_{n + 1})$具有$R(z) = (1 + (1 - \theta) z)/(1 - \theta z)$，并求出$R(\infty)$。
3. 一个系统具有特征值$-10^{4}$和$-1 \pm 100 i$。对于每一个$h > 0$，BDF5在该系统上是否稳定？
:::
