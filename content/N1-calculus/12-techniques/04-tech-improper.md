---
title: 反常积分
---

第10章的黎曼积分需要一个在闭有界区间上的有界函数。对于从1到无穷大的$1/x^2$下的面积，或从0到1的无界函数$1/\sqrt x$下的面积，我们先在较小的区间上积分，该积分存在，然后让区间逐渐扩大。

## 两类广义积分

再看一遍@fig:tech-improper-tail。对每一个$b > 1$，
$$ \int_1^b \frac{dx}{x^2} = \Big[ -\frac1x \Big]_1^b = 1 - \frac1b , \qquad \int_1^b \frac{dx}{x} = \ln b . $$
当$b \to \infty$时，第一个趋于1，第二个无界增大。对于$(0, 1]$上的无界函数$1/\sqrt x$，它在$[c, 1]$上的积分对每个$c \in (0, 1)$都存在，因为函数在那里连续。@fig:tech-improper-singular展示了这一区域。

::: figure fig:tech-improper-singular {fig=n1-improper-singular width=0.8}
$1/\sqrt x$在$(0, 1]$上的图像，在0附近无界。在$[c, 1]$上方、满足$c = 0.04$的区域被涂色，其面积为$2 - 2\sqrt c = 1.6$。当$c \to 0^+$时，面积趋近于2，且靠近轴的细长尖峰所贡献的面积越来越少。
:::

反导数 $2 \sqrt x$ 得到 $\int_c^1 dx/\sqrt x = 2 - 2 \sqrt c$，当 $c \to 0^+$ 趋于 2。这些极限就是定义。

::: definition def:improper-integral (反常积分)
1. 设$f$是定义在$[a, \infty)$上的函数，在每个$b > a$上关于$[a, b]$可积。函数$f$从$a$到$\infty$的**广义积分**是
$$ \int_a^\infty f = \lim_{b \to \infty} \int_a^b f , $$ {#eq:tech-improper-infinite}
当$\mathbb{R}$中的极限存在时。
2. 设$f$是$(a, b]$上的函数，对每个$c \in (a, b)$，它都在$[c, b]$上可积。则$f$从$a$到$b$的反常积分是
$$ \int_a^b f = \lim_{c \to a^+} \int_c^b f , $$ {#eq:tech-improper-singular}
当$\mathbb{R}$中的极限存在时。

函数在$[a, b)$上的积分$\int_{-\infty}^b f$和$\int_a^b f$是以相同的方式定义的，使用$a \to -\infty$和$c \to b^-$。
:::

极限是$b$和$c$的函数极限，如@def:limit-at-infinity和@def:one-sided-limit所述。如果$f$在$[a, b]$上按第10章的意义可积，那么@eq:tech-improper-singular与黎曼积分给出相同的数值。事实上，对$\lvert f \rvert$的一个界$B$，有$\lvert \int_a^b f - \int_c^b f \rvert = \lvert \int_a^c f \rvert \le B (c - a)$。

::: definition def:improper-converges (反常积分的收敛)
广义积分在@def:improper-integral的极限在$\mathbb{R}$中存在时*收敛*，否则*发散*。如果$\lvert f \rvert$的积分收敛，则$f$的积分*绝对收敛*。若$f$在区间$(a, b)$的两端都是广义的，其中$a$可能是$-\infty$，$b$可能是$\infty$，任取一点$m \in (a, b)$。则当$\int_a^m f$和$\int_m^b f$都收敛时，$\int_a^b f$收敛，其值为两者之和。
:::

最后一部分的值与$m$无关，因为积分具有可加性（@thm:integral-properties）。同样的规则也适用于在内部点处$f$无界的区间分割。

::: example ex:tech-power-integrals (x 的幂)
设$p$为一个实数，其实数幂参考第16章（@def:real-power）。

1. 对于$p \ne 1$和$b > 1$，$\int_1^b x^{-p} \, dx = \frac{b^{1-p} - 1}{1 - p}$。当$b \to \infty$时，若$p > 1$则$b^{1-p} \to 0$，若$p < 1$则$b^{1-p} \to \infty$。对于$p = 1$，积分是$\ln b \to \infty$。所以$\int_1^\infty x^{-p} \, dx$恰好在$p > 1$时收敛，此时其值为$\frac{1}{p - 1}$。
2. 对于$p \ne 1$和$0 < c < 1$，$\int_c^1 x^{-p} \, dx = \frac{1 - c^{1-p}}{1 - p}$。当$c \to 0^+$时，若$p < 1$则$c^{1-p} \to 0$，若$p > 1$则$c^{1-p} \to \infty$。对于$p = 1$，积分是$-\ln c \to \infty$。所以$\int_0^1 x^{-p} \, dx$恰好在$p < 1$时收敛，此时其值为$\frac{1}{1 - p}$。
3. 所以对每个$p$，$\int_0^\infty x^{-p} \, dx$都发散：总有一端出问题。
:::

::: example ex:tech-exponential-tail (指数尾部)
对于$a > 0$，当$b \to \infty$时，$\int_0^b e^{-ax} \, dx = \frac{1 - e^{-ab}}{a} \to \frac1a$，所以$\int_0^\infty e^{-ax} \, dx = \frac1a$。同样地，由第16章，$\int_0^\infty \frac{dx}{1 + x^2} = \lim_{b \to \infty} \arctan b = \frac\pi2$。由$1/(1 + x^2)$的对称性，$\int_{-\infty}^{\infty} \frac{dx}{1 + x^2} = \pi$。
:::

::: pitfall pit:tech-symmetric-limit
对于$\int_{-\infty}^{\infty} f$，两端各自趋于无穷。函数$f(x) = x$对每个$b$都有$\int_{-b}^{b} x \, dx = 0$，但$\int_0^\infty x \, dx$发散，所以$\int_{-\infty}^{\infty} x \, dx$发散。$\int_{-b}^{b} f$的极限是另一种概念，叫主值；积分发散时，它也可能存在。
:::

@pit:ftc-unbounded的积分在内点 0 处成了广义积分。它的部分$\int_0^1 dx/x^2$由@ex:tech-power-integrals的第2部分、取$p = 2$而发散。所以$\int_{-1}^{1} dx/x^2$发散，错误值$-2$来自越过一个不存在点的原函数。

## 比较

大多数广义积分没有初等形式的原函数。我们则通过与已知积分比较来判断收敛性。

::: proposition prop:improper-comparison (反常积分的比较判别法)
设$f$和$g$是定义在$[a, \infty)$上的函数，对每个$b > a$，它们在$[a, b]$上可积，且对所有$x \ge a$满足$0 \le f(x) \le g(x)$。

1. 如果$\int_a^\infty g$收敛，则$\int_a^\infty f$收敛，且$\int_a^\infty f \le \int_a^\infty g$。
2. 若$\int_a^\infty f$发散，则$\int_a^\infty g$发散。

同样的结论适用于$(a, b]$上的函数以及广义积分@eq:tech-improper-singular。
:::

::: proof
设$F(b) = \int_a^b f$，$G(b) = \int_a^b g$，其中$b > a$。由于$f \ge 0$，函数$F$递增：对$b < b'$，由@thm:integral-properties的序性质有$F(b') - F(b) = \int_b^{b'} f \ge 0$。同理，$G$，所以对每个$b$，都有$G(b) \le \lim_{b' \to \infty} G(b') = \int_a^\infty g$。由序性质，$F(b) \le G(b) \le \int_a^\infty g$。所以$F$递增且有上界。令$L = \sup_{b > a} F(b)$。对$\varepsilon > 0$，存在$b_0$使$F(b_0) > L - \varepsilon$；当$b > b_0$时得到$L - \varepsilon < F(b_0) \le F(b) \le L$。所以当$b \to \infty$时$F(b) \to L$，这就是第1部分，其中$L \le \int_a^\infty g$。第2部分是第1部分的逆否命题。对$(a, b]$上的函数，函数$c \mapsto \int_c^b f$随着$c$减小到$a$而递增，同样的证明适用。
:::

::: lean prop:improper-comparison
:::

证明还说明：对于$f \ge 0$，积分$\int_a^\infty f$收敛当且仅当积分$\int_a^b f$有界。绝对收敛能推出收敛，正如级数的情况（@prop:absolute-implies-convergent）。

::: proposition prop:tech-absolute-convergence (绝对收敛意味着收敛)
设$f$在$[a, b]$上对每个$b > a$可积。若$\int_a^\infty \lvert f \rvert$收敛，则$\int_a^\infty f$收敛，且$\big\lvert \int_a^\infty f \big\rvert \le \int_a^\infty \lvert f \rvert$。
:::

::: proof
函数$\lvert f \rvert$在每个$[a, b]$上由@thm:integral-properties可积，因此$f + \lvert f \rvert$也可积。我们有$0 \le f + \lvert f \rvert \le 2 \lvert f \rvert$。由@prop:improper-comparison可知，$\int_a^\infty (f + \lvert f \rvert)$收敛。于是$\int_a^b f = \int_a^b (f + \lvert f \rvert) - \int_a^b \lvert f \rvert$当$b \to \infty$趋于无穷时有极限。该界由$-\lvert f \rvert \le f \le \lvert f \rvert$及序性质在极限情况下得出。
:::

::: example ex:tech-comparisons (比较)
1. 对于$x \ge 1$，$0 \le e^{-x^2} \le e^{-x}$，因为$x^2 \ge x$，且$\exp$是递增的。由@ex:tech-exponential-tail可知，$\int_1^\infty e^{-x^2} \, dx$收敛，且至多为$\int_1^\infty e^{-x} \, dx = 1/e$。
2. 对于$x \ge 1$，$\lvert \sin x / x^2 \rvert \le 1/x^2$。所以由@ex:tech-power-integrals的第一部分，取$p = 2$，可知$\int_1^\infty \frac{\sin x}{x^2} \, dx$绝对收敛。
3. 对于$x \ge 2$，$\ln x < x$，因为$e^x \ge 1 + x > x$（@prop:elem-exp-positive）。所以$\frac{1}{\ln x} > \frac1x$，而由命题的第2部分可知$\int_2^\infty \frac{dx}{\ln x}$发散。
4. 在$(0, 1]$上，$0 < \frac{e^{-x}}{\sqrt x} \le \frac{1}{\sqrt x}$，所以$\int_0^1 \frac{e^{-x}}{\sqrt x} \, dx$收敛，其值至多为2。
:::

一个积分可以收敛，但不绝对收敛。@exr:tech-sin-over-x展示了$\int_1^\infty \frac{\sin x}{x} \, dx$的例子。$\sin x / x$的各个波峰面积交替变号且递减，就像交错级数的项一样（@thm:alternating-series-test）。

::: check chk:tech-improper
1. 计算$\int_0^\infty x e^{-x^2} \, dx$和$\int_0^1 \frac{dx}{\sqrt{1 - x}}$。
2. $\int_1^\infty \frac{dx}{x^3 + x}$是否收敛？$\int_0^1 \frac{dx}{x^3 + x}$是否收敛？
3. $\int_1^\infty f$的收敛是否意味着$f(x) \to 0$作为$x \to \infty$？在回答前请思考@exr:tech-tail-not-zero。
:::
