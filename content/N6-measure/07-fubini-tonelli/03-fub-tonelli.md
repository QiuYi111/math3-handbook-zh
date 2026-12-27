---
title: Tonelli 定理
---

曲面下的体积可以通过沿任一方向切片来求得。@fig:fub-tonelli展示了位于单位正方形上的$f(x, y) = \frac12 + x^2 y$所形成的立体。在固定$x$处的切片具有面积
$$ A(x) = \int_0^1 \Big(\frac12 + x^2 y\Big) \, dy = \frac12 + \frac{x^2}{2} , $$
在固定$y$处的切片面积为$B(y) = \frac12 + \frac{y}{3}$。两者积分均得到体积：$\int_0^1 A = \frac12 + \frac16 = \frac23$和$\int_0^1 B = \frac12 + \frac16 = \frac23$。

::: figure fig:fub-tonelli {fig=n6-fub-tonelli width=0.95}
$z = \frac12 + x^2 y$在单位正方形上方所围的立体。左图：固定$x$的切片，面积为$A(x) = \frac12 + \frac{x^2}{2}$。右图：固定$y$的切片，面积为$B(y) = \frac12 + \frac{y}{3}$。$\int_0^1 A$和$\int_0^1 B$都等于体积$\frac23$。
:::

对于函数$f \ge 0$和σ-有限测度，顺序无关紧要，无需积分条件。

::: theorem thm:fub-tonelli (Tonelli 定理)
设$\mu$和$\nu$为σ-有限的，且$f : X \times Y \to [0, \infty]$是$\mathcal{A} \otimes \mathcal{B}$-可测的。则$x \mapsto \int_Y f_x \, d\nu$是$\mathcal{A}$-可测的，$y \mapsto \int_X f^y \, d\mu$是$\mathcal{B}$-可测的，且在$[0, \infty]$
$$ \int_{X \times Y} f \, d(\mu \otimes \nu) = \int_X \Big( \int_Y f(x, y) \, d\nu(y) \Big) d\mu(x) = \int_Y \Big( \int_X f(x, y) \, d\mu(x) \Big) d\nu(y) . $$ {#eq:fub-tonelli}
:::

::: proof
当$f = \mathbf{1}_E$时，内层积分分别是$\nu(E_x)$和$\mu(E^y)$，且@eq:fub-tonelli等于@thm:fub-product-measure。@eq:fub-tonelli两边在$f$上可加，且保持与常数$c \ge 0$的乘法（@thm:lint-additive及@def:lint-nonnegative之后的规则），所以它对简单函数成立（$f \ge 0$）。对一般的$f$，取简单函数$\varphi_n \ge 0$递增趋于$f$（@thm:mfn-simple-approx）。对每个$x$，由@thm:mct-monotone，$\int \varphi_n(x, y) \, d\nu(y)$递增趋于$\int f(x, y) \, d\nu(y)$，所以极限关于$x$可测（@thm:mfn-limits）。对外层积分和@eq:fub-tonelli的左边再次使用@thm:mct-monotone。另一种次序同理。
:::

对于$\mathbb{N}$上的计数测度，Tonelli定理说明：项为$a_{mn} \ge 0$的双重级数可以按行或按列求和，在$[0, \infty]$中结果相同。@sec:fub-counterexamples的Go测试用$a_{mn} = 2^{-m} 3^{-n}$检验了这一点。

::: example ex:fub-frullani
对于$0 < a < b$，
$$ \int_0^\infty \frac{e^{-ax} - e^{-bx}}{x} \, dx = \ln \frac{b}{a} . $$
被积函数在$x$中没有初等原函数，但它是一个关于第二个变量的积分：$\frac{e^{-ax} - e^{-bx}}{x} = \int_a^b e^{-xy} \, dy$。函数$e^{-xy}$在$(0, \infty) \times [a, b]$上连续且为正，因此可以应用托内利定理改变积分顺序：
$$ \int_0^\infty \int_a^b e^{-xy} \, dy \, dx = \int_a^b \int_0^\infty e^{-xy} \, dx \, dy = \int_a^b \frac{dy}{y} = \ln \frac{b}{a} . $$
对于$a = 1$和$b = 2$，值为$\ln 2 \approx 0.6931$。
:::

::: check chk:fub-tonelli
1. 按两种次序计算$\int_0^1 \int_0^1 (x + y)^2 \, dx \, dy$。
2. 利用托内利定理证明$\int_0^1 \int_0^1 \frac{dx \, dy}{(x + y)^{3/2}}$是有限的。
3. 为什么@thm:fub-tonelli的证明需要$f \ge 0$？
:::
