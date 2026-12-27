---
title: 积分方程与 Weyl 定律
---

第9章用弗雷德霍姆二择一定理求解了紧算子$T$的方程$f - \lambda T f = g$，但没有给出$f$的公式。对于自伴算子$T$，特征函数给出了这个公式。

## 希尔伯特-施密特定理

::: theorem thm:cst-hilbert-schmidt-solution (希尔伯特-施密特定理) {lean="none: Mathlib has no integral operators with a kernel on L2 and no uniform expansion of their values in eigenfunctions"}
设$k$在$[a, b]^2$上连续，且$k(y, x) = \overline{k(x, y)}$；设$T = T_k$在$L^2[a, b]$上成立；并设$\mu_n$和$e_n$如@thm:cst-spectral中所述，其中$e_n$连续。

1. 对于每一个$f \in L^2[a, b]$，级数$T f = \sum_n \mu_n \langle e_n, f \rangle e_n$在$[a, b]$上绝对且一致收敛。
2. 设$\lambda \in \mathbb{C}$，且对所有$n$都有$\lambda \mu_n \ne 1$。那么对每个$g \in L^2[a, b]$，方程$f - \lambda T f = g$恰有一个解，
$$ f = g + \lambda \sum_n \frac{\mu_n}{1 - \lambda \mu_n} \, \langle e_n, g \rangle \, e_n . $$ {#eq:cst-solution}
3. 若对某个$n$有$\lambda \mu_n = 1$，则方程有解当且仅当对每个这样的$n$都有$\langle e_n, g \rangle = 0$。此时解由@eq:cst-solution给出，其中这些$n$对应的项换成$e_n$的任意倍数。
:::

::: proof
第1部分：设$M = \max |k|$，固定$x$，并设$k_x(y) = \overline{k(x, y)}$。则$\langle e_n, k_x \rangle = \overline{T e_n(x)} = \mu_n \overline{e_n(x)}$，由贝塞尔不等式得$\sum_n \mu_n^2 |e_n(x)|^2 \le \lVert k_x \rVert^2 \le M^2 (b - a)$。由柯西-施瓦茨不等式，
$$ \sum_{n > N} |\mu_n \langle e_n, f \rangle e_n(x)| \le M \sqrt{b - a} \, \Big( \sum_{n > N} |\langle e_n, f \rangle|^2 \Big)^{1/2} , $$
它在$x$上一致趋于$0$。一致极限是连续的，且由@eq:cst-expansion可知，它在$L^2$中等于$T f$。两者都连续，因此在每一点上都相等。

对于第2和第3部分，由@thm:cst-spectral的第3部分，写出$g = \sum_n \langle e_n, g \rangle e_n + g_0$，其中$g_0 \in \ker T$，对$f$也一样。由于$T e_n = \mu_n e_n$且$T f_0 = 0$，方程$f - \lambda T f = g$成立当且仅当$f_0 = g_0$且
$$ (1 - \lambda \mu_n) \langle e_n, f \rangle = \langle e_n, g \rangle \quad \text{for each } n . $$
若没有因子$1 - \lambda \mu_n$等于$0$，这就确定了每个$\langle e_n, f \rangle$。数$1/(1 - \lambda \mu_n)$趋于$1$，所以它们有界，且$f$的级数收敛。然后$1/(1 - \lambda \mu_n) = 1 + \lambda \mu_n / (1 - \lambda \mu_n)$给出@eq:cst-solution。若$1 - \lambda \mu_n = 0$，则这个$n$对应的方程需要$\langle e_n, g \rangle = 0$，而$\langle e_n, f \rangle$可以任取。
:::

这就是**希尔伯特-施密特定理**。它就是第9章的弗雷德霍姆二择一定理（@thm:fred-alternative），现在着眼于特征值。若$1/\lambda$是特征值，则$g$必须与其特征子空间正交，如@prop:fred-solvability中所述。由第1部分，$f - g = \lambda T f$连续。

对于$K$和$g(x) = x$，解有闭式表达式。若$f - \lambda K f = x$，则$f = x + \lambda K f$连续，所以$-f'' = \lambda f$，其中$f(0) = 0$且$f(1) = 1$。因此当$\sin\sqrt\lambda \ne 0$时$f = \sin(\sqrt\lambda \, x)/\sin\sqrt\lambda$。另一方面，$\langle e_n, x \rangle = \sqrt2 (-1)^{n+1}/(n \pi)$，而由@eq:cst-solution得
$$ \frac{\sin(\sqrt\lambda \, x)}{\sin\sqrt\lambda} = x + \sum_{n=1}^{\infty} \frac{2 \lambda (-1)^{n+1} \sin(n \pi x)}{n \pi (n^2 \pi^2 - \lambda)} . $$
在$\lambda = n^2 \pi^2$处，系数$\langle e_n, x \rangle$不为$0$，所以无解，而且确实有$\sin\sqrt\lambda = 0$。

## 弦的 Weyl 定律

设$N(t)$是满足$-u'' = \lambda u$且使问题$u(0) = u(1) = 0$有解$u \ne 0$的$\lambda \le t$的个数。由@prop:cst-string可知，$N(t)$是$K$的特征值$\mu_n$中满足$\mu_n \ge 1/t$的个数。

::: proposition prop:cst-weyl-string (弦的 Weyl 定律)
对于$t \ge 0$，$N(t) = \lfloor \sqrt{t} / \pi \rfloor$。特别地，当$t \to \infty$时，$N(t) / \sqrt{t} \to 1/\pi$。
:::

::: proof
对$n \ge 1$，特征值是$n^2 \pi^2$，而$n^2 \pi^2 \le t$当且仅当$n \le \sqrt{t}/\pi$。于是$\sqrt t/\pi - 1 < N(t) \le \sqrt t/\pi$。
:::

::: lean prop:cst-weyl-string
:::

@fig:cst-weyl显示计数函数呈阶梯状，位于直线$\sqrt t/\pi$下方。

::: figure fig:cst-weyl {fig=n7-cst-weyl width=0.6}
$0 \le t \le 400$时弦的特征值计数函数$N(t)$（阶梯状，每级台阶位于$n^2 \pi^2$处），与曲线$\sqrt{t}/\pi$（虚线）的对比。阶梯函数始终位于曲线下方，差小于$1$。
:::

Weyl 证明了膜的同一规律。设$\Omega$是平面上的有界区域，面积为$|\Omega|$，并设$N(t)$是$-\Delta u = \lambda u$的特征值$\lambda \le t$中满足边界条件$u = 0$的特征值的个数，则
$$ N(t) \sim \frac{|\Omega|}{4 \pi} \, t \quad \text{as } t \to \infty . $$ {#eq:cst-weyl}
我们不加证明地叙述它@weyl1912。Weyl 用极小-极大原理把$\Omega$与一些小正方形的并作比较，而@exr:cst-weyl-square在正方形上验证了这一规律。

::: check chk:cst-integral-equations
1. 对哪些$\lambda$，$f - \lambda K f = \sin(2 \pi x)$有解？求出解。
2. 求弦的$N(100)$。
3. 在@eq:cst-solution中，当$\lambda$趋于$\pi^2$时，对于$g(x) = x$，解会怎样？
:::
