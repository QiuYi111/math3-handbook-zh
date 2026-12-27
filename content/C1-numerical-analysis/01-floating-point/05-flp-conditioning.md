---
title: 条件数
---

计算$f(x) = x - 1$在$x = 1.000001$处的值。存储的输入有接近$10^{-16}$的绝对误差，减法根据@lem:flp-sterbenz是精确的，结果$10^{-6}$保留这一误差，相对误差接近$10^{-10}$。任何方法都无法做得更好：存储输入的精确值$f$本身就有这一误差。本节衡量一个问题如何放大其数据的变化。

## 相对条件数

::: definition def:flp-condition-number (相对条件数)
设$f$是在$x \ne 0$附近、具有$f(x) \ne 0$的实值函数。函数$f$在$x$处的**相对条件数**是
$$ \kappa_f(x) = \lim_{\varepsilon \to 0} \ \sup_{0 < \lvert \Delta x \rvert \le \varepsilon \lvert x \rvert} \frac{\lvert f(x + \Delta x) - f(x) \rvert / \lvert f(x) \rvert}{\lvert \Delta x \rvert / \lvert x \rvert} . $$ {#eq:flp-kappa}
对于数据为$x \in \mathbb{R}^n$、结果为$f(x) \in \mathbb{R}^m$的问题，用范数代替绝对值的同一公式定义了$\kappa_f(x)$。
:::

::: lean def:flp-condition-number
:::

它表示数据发生小的相对变化时，结果可能被放大的最大因子。若$\kappa_f(x)$较小，则问题在$x$处是良态的；若较大，则为病态的，相对于精度而言：使用$\kappa = 10^{8}$双精度时，可保留约8位正确数字，单精度则无。

::: proposition prop:flp-kappa-derivative (可微函数的条件数)
如果$f$在$x \ne 0$处可微，且$f(x) \ne 0$，那么
$$ \kappa_f(x) = \Bigl\lvert \frac{x f'(x)}{f(x)} \Bigr\rvert . $$ {#eq:flp-kappa-derivative}
:::

::: proof
将 $f(x + \Delta x) - f(x) = f'(x) \Delta x + r(\Delta x) \Delta x$ 用 $r(\Delta x) \to 0$ 表示为 $\Delta x \to 0$。那么 @eq:flp-kappa 中的商是
$$ \frac{\lvert f'(x) + r(\Delta x) \rvert \, \lvert \Delta x \rvert / \lvert f(x) \rvert}{\lvert \Delta x \rvert / \lvert x \rvert} = \Bigl\lvert \frac{x}{f(x)} \Bigr\rvert \, \lvert f'(x) + r(\Delta x) \rvert . $$
当$\varepsilon \to 0$时，关于$0 < \lvert \Delta x \rvert \le \varepsilon \lvert x \rvert$的上确界趋于$\lvert x f'(x)/f(x) \rvert$。
:::

::: lean prop:flp-kappa-derivative
:::

::: example ex:flp-kappa-examples (简单函数的条件数)
- 对于$f(x) = x - 1$，$\kappa_f(x) = \lvert x/(x - 1) \rvert$，在$x = 1.000001$处是$10^{6}$，如同开头的例子。
- 对于$f(x) = \sqrt{x}$，对每个$x > 0$都有$\kappa_f(x) = 1/2$：平方根使相对误差减半。
- 对于$f(x) = e^{x}$，$\kappa_f(x) = \lvert x \rvert$，所以$e^{700}$的条件数为$\kappa = 700$。
- 对于$b \mapsto A^{-1} b$，矩阵 A^{-1} 的 A1 条件数$\kappa(A) = \lVert A \rVert \lVert A^{-1} \rVert$（@def:condition-number）同时给出了@eq:flp-kappa中对每个$b$的放大因子（@thm:man-perturbation）。
:::

反例：@sec:flp-cancellation的$f(x) = (1 - \cos x)/x^2$满足$f'(x) \approx -x/12$，所以$\kappa_f(x) \approx x^2/6$，很小。@fig:flp-cancellation中的错误值来自错误的公式，而不是问题本身。

## 多项式的根

设$r$是$p(x) = \sum_{k = 0}^{n} a_k x^k$的一个单根。对于小的$\Delta a_k$，多项式$p(x) + \Delta a_k x^k$有一个接近$r$的根$r + \Delta r$（@exr:flp-root-condition），且$0 \approx p'(r) \Delta r + \Delta a_k r^k$，所以
$$ \Delta r \approx - \frac{\Delta a_k \, r^{k}}{p'(r)} , \qquad \kappa = \Bigl\lvert \frac{a_k r^{k - 1}}{p'(r)} \Bigr\rvert , $$ {#eq:flp-root-shift}
其中$\kappa$是根关于$a_k$的相对条件数。在二重根$p'(r) \approx 0$附近，当发生改变$\Delta a_k$时，根会移动约$\sqrt{\lvert \Delta a_k \rvert}$。因此当$b^2 \approx 4ac$时，没有任何公式能提供帮助。

J. 威尔金森在20世纪50年代发现，彼此相距很远的根也可能病态[@wilkinson1959]。他的多项式是
$$ w(x) = (x - 1)(x - 2) \cdots (x - 20) = x^{20} - 210 x^{19} + 20615 x^{18} - \dots + 20! , $$ {#eq:flp-wilkinson}
它的根$1, 2, \dots, 20$彼此分隔得很开。把系数$-210$改变$-2^{-23}$，相对变化为$5.7 \cdot 10^{-10}$。根据@eq:flp-root-shift，根$r$移动约$2^{-23} r^{19}/w'(r)$。对于$r = 5$，这是$-7.2 \cdot 10^{-8}$。对于$r = 16$，则是$287$，其中$\kappa = 3.2 \cdot 10^{10}$，远超出一阶估计的范围：根离开了实轴，如@fig:flp-wilkinson所示。

::: figure fig:flp-wilkinson {fig=c1-flp-wilkinson width=0.95}
威尔金森多项式$w(x) = (x - 1) \cdots (x - 20)$在将$x^{19}$的系数$-210$改为$-2^{-23}$后，其根在复平面上的分布情况。空心点为$1, \dots, 20$根$w$。十个根保持为实数，位于$1$到$8.917$和$20.847$之间。其余十个根构成五对复数根；其中$16.73 \pm 2.81 i$这对根偏离实轴最远。这些根是通过80位小数精度计算得到的。
:::

$w$的五个系数不能表示为双精度数，它们的舍入会使根14变为$14.00055$。因此，存储这些系数的任何程序，求根精度都不能超过四位数字：这些系数不是描述根的好方法。第二章将回到根的条件数。

::: pitfall pit:flp-blame-algorithm
不要为病态的问题责怪算法。如果$\kappa_f(x) = 10^{12}$，那么无论用什么方法，数据的舍入都会带来接近$10^{-4}$的误差。先算条件数，再评判方法。
:::

::: check chk:flp-conditioning
1. 求 $\kappa_f(x)$ 在 $f(x) = 1/x$ 和 $f(x) = \sin x$ 中于 $x = \pi$ 处的双精度值，其中 $\operatorname{fl}(\pi) \ne \pi$。
2. 对于哪个$x$，$f(x) = x - 1$是病态的？
3. 用@eq:flp-root-shift估计上面$a_{19}$变化时$w$的根$20$的变化。
:::
