---
title: 集合上的积分与变量替换
---

本节对空间的一部分进行积分，并将积分沿一个映射移动。最后的结果表明，可积函数在任意小测度的集合上的积分都很小。

## 一个集合上的积分

::: definition def:lint-set-integral (一个集合上的积分)
设$A$是可测集。对可测的$f \ge 0$和可积的$f$，
$$ \int_A f \, d\mu = \int_X f \mathbf{1}_A \, d\mu . $$
:::

对于$f \ge 0$，映射$A \mapsto \int_A f \, d\mu$在不相交集合上是可加的，依据@thm:lint-additive，因为$f \mathbf{1}_{A \cup B} = f \mathbf{1}_A + f \mathbf{1}_B$。第六章表明它是测度。对于一个简单$f$，这就是@sec:lint-simple的测度$\nu$。对于$f$在$[a, b]$上的情况，我们记作$\int_a^b f(x) \, dx$，如@thm:lint-riemann所示。

## 像测度

像测度 $T_*\mu$ 对 @def:mfn-image 的像会将 $\mu$ 的质量沿 $T$ 移动。要对 $g$ 对 $T_*\mu$ 进行积分，我们可以对 $g \circ T$ 对 $\mu$ 进行积分。

::: proposition prop:lint-translation (变量替换)
1. 设$T : X \to Y$可测，且$g : Y \to [0, \infty]$可测。则$\int_Y g \, d(T_*\mu) = \int_X g \circ T \, d\mu$。对每个关于$T_*\mu$可积的$g$，这也成立，且此时$g \circ T$关于$\mu$也可积。
2. 对于$f$在$\mathbb{R}^n$和$y \in \mathbb{R}^n$上可积，$\int f(x + y) \, dx = \int f(x) \, dx$。
3. 对于$f$在$\mathbb{R}^n$和$r \ne 0$上可积，$\int f(rx) \, dx = |r|^{-n} \int f(x) \, dx$。
:::

::: proof
1. 对$g = \mathbf{1}_B$，两边都是$\mu(T^{-1}(B)) = T_*\mu(B)$，因为$\mathbf{1}_B \circ T = \mathbf{1}_{T^{-1}(B)}$。两边关于$g$都是线性的：对简单函数$g \ge 0$（@prop:lint-well-defined）成立，所以对简单函数$g$也一致。对可测的$g \ge 0$，取阶梯函数$\varphi_n \uparrow g$（@thm:mfn-simple-approx）。则$\varphi_n \circ T$是简单函数，并递增到$g \circ T$，而@thm:lint-simple-increasing使两边有相同的极限。对可积的$g$，把这一结论用于$|g|$、$g^+$和$g^-$，并注意$(g \circ T)^+ = g^+ \circ T$。
2. 设$T(x) = x + y$。则$T_*m(E) = m(E - y) = m(E)$由@prop:omeas-dilation得到，所以$T_*m = m$。第 1 部分给出$\int f \circ T \, dm = \int f \, d(T_*m) = \int f \, dm$。
3. 设$T(x) = rx$。则$T_*m(E) = m(r^{-1}E) = |r|^{-n} m(E)$，所以$T_*m = |r|^{-n} m$。对常数$c > 0$，$\int f \, d(cm) = c \int f \, dm$：先对指示函数，再对简单函数，最后由阶梯函数推出。第 1 部分完成证明。
:::

例如，由第 3 部分，取$r = 2$和$f = \sqrt{u} \, \mathbf{1}_{[0, 2]}(u)$，得$\int_0^1 \sqrt{2x} \, dx = \frac12 \int_0^2 \sqrt{u} \, du$。两边都等于$\frac{\sqrt{2}\cdot 2}{3}$。在概率中，第 1 部分就是随机变量$X$服从分布$\mu_X$时的法则$\mathbb{E}[g(X)] = \int g \, d\mu_X$。

## 绝对连续性

可积函数可以很大，但只能在测度很小的集合上很大。@fig:lint-absolute-continuity以$f(x) = x^{-1/2}$在$(0, 1]$上为例说明了这一点，这个函数无界。它在$(0, \delta)$上的积分是
$$ \int_0^\delta x^{-1/2} \, dx = 2 \sqrt{\delta} , $$
它随$\delta$趋于$0$。每个可积函数都是如此。

::: figure fig:lint-absolute-continuity {fig=n6-lint-absolute-continuity width=0.8}
函数$x^{-1/2}$在$(0, 0.2]$上绘制，并在高度$8$处截断，其中$(0, \delta)$上方的部分被阴影标出，对应$\delta = 0.04$和$\delta = 0.01$。该函数在$0$附近无界，但这些区域的面积分别为$0.4$和$0.2$，且随着$\delta$趋近于$0$。
:::

::: theorem thm:lint-absolute-continuity (积分的绝对连续性)
设$f$可积。对每个$\varepsilon > 0$，存在$\delta > 0$，使得对每个满足$\mu(A) < \delta$的可测集$A$，都有$\int_A |f| \, d\mu < \varepsilon$。
:::

::: proof
由@def:lint-nonnegative，存在简单函数$\varphi$，使$0 \le \varphi \le |f|$且$\int \varphi \, d\mu > \int |f| \, d\mu - \varepsilon/2$。于是$\int (|f| - \varphi) \, d\mu < \varepsilon/2$，因为由@thm:lint-additive有$\int |f| = \int (|f| - \varphi) + \int \varphi$。简单函数只取有限多个值，所以对某个$M > 0$有$\varphi \le M$。令$\delta = \varepsilon / (2M)$。若$\mu(A) < \delta$，则
$$ \int_A |f| \, d\mu = \int_A (|f| - \varphi) \, d\mu + \int_A \varphi \, d\mu < \frac{\varepsilon}{2} + M \mu(A) < \varepsilon . $$
:::

这个性质叫**积分的绝对连续性**。证明把$|f|$拆成有界部分和积分很小的部分。用这个性质可以很快证明：对可积的$f$，$F(x) = \int_a^x f(t) \, dt$是连续的，因为$|F(y) - F(x)| \le \int_x^y |f| \, dt$，且$m([x, y]) = y - x$。

::: check chk:lint-functional
1. 由$\int_{\mathbb{R}} e^{-|x|} \, dx = 2$计算$\int_{\mathbb{R}} e^{-|x - 5|} \, dx$。
2. 设$T(x) = x^2$在$[0, 1]$上，以勒贝格测度为准。$\int_{[0, 1]} y \, d(T_*m)(y)$是什么？
3. 在@thm:lint-absolute-continuity中给出$f = x^{-1/2}$在$(0, 1]$上对应$\varepsilon = 0.1$时的$\delta$。
:::
