---
title: 加藤-雷利希定理
---

::: theorem thm:krel-kato-rellich (加藤-雷利希定理)
设$A$自伴，$B$对称且是$A$-有界的，相对界小于$1$，即@eq:krel-relative对某个$a < 1$成立。

1. $A + B$，定义域为$D(A)$，是自伴算子。
2. 若$D$是$A$的核心，则$A + B$在$D$上本质自伴，其闭包为第1部分中的$A + B$。
3. 若$A \ge m$，即$\langle x, A x \rangle \ge m \lVert x \rVert^2$在$D(A)$上成立，则$A + B \ge m - \frac{a|m| + b}{1 - a}$。
:::

这就是**加藤-雷利希定理**。界$a < 1$不能放宽到$a = 1$：$B = -A$的相对界为$1$，且当$A$无界时，$A + B = 0$在$D(A)$上不闭。

::: proof
*第1部分.* $A + B$在稠密定义域$D(A)$上对称，因为$A$和$B$都对称。由@prop:krel-relative-resolvent，存在$\mu > 0$，使$\lVert B (A \mp i\mu)^{-1} \rVert \le c < 1$对两个符号都成立。则$I + B (A \mp i\mu)^{-1}$在$\mathcal{H}$上可逆（由诺伊曼级数），并且
$$ A + B \mp i\mu = \big( I + B (A \mp i\mu)^{-1} \big) (A \mp i\mu) $$
将$D(A)$映到$\mathcal{H}$上。所以$\mu^{-1}(A + B)$对称，且$\operatorname{ran}(\mu^{-1}(A + B) \mp i) = \mathcal{H}$成立；由@thm:sadj-basic-criterion知它自伴，$A + B$也自伴。

*第2部分.* 对$x \in D(A)$，取$x_n \in D$，使$x_n \to x$和$A x_n \to A x$成立。由@eq:krel-relative，有$B x_n \to B x$，所以$(A + B) x_n \to (A + B) x$。因此$A + B$在$D$上的闭包包含$A + B$在$D(A)$上的图像，后者由第1部分知是闭的，所以二者相等。

*第3部分.* 因为$\lVert A x \rVert \le \lVert (A - m) x \rVert + |m| \lVert x \rVert$，@eq:krel-relative对$B$和$A' = A - m \ge 0$成立，其中$a$和$b' = a|m| + b$。对$\lambda < 0$，函数演算给出$\lVert A' (A' - \lambda)^{-1} \rVert \le \sup_{t \ge 0} \frac{t}{t - \lambda} \le 1$和$\lVert (A' - \lambda)^{-1} \rVert \le \frac{1}{|\lambda|}$（@prop:ston-calculus-rules）。所以
$$ \lVert B (A' - \lambda)^{-1} \rVert \le a + \frac{b'}{|\lambda|} < 1 \qquad \text{for } \lambda < -\frac{b'}{1 - a} . $$
对这样的$\lambda$，$A' + B - \lambda = (I + B (A' - \lambda)^{-1})(A' - \lambda)$是$D(A)$到$\mathcal{H}$的双射，且有有界逆。所以$\sigma(A' + B) \subset [-\frac{b'}{1 - a}, \infty)$成立，且对$A' + B$的谱测度$\mu_x$，有$\langle x, (A' + B) x \rangle = \int \lambda \, d\mu_x \ge -\frac{b'}{1 - a} \lVert x \rVert^2$（@prop:spub-integral）。加上$m$即得第3部分。
:::

## 加藤定理

对$-\Delta + V$，我们需要用$\lVert \Delta u \rVert$来界定$\lVert V u \rVert$。在三维情形中，属于$H^2$的函数是有界的。

::: lemma lem:krel-sobolev-infinity (在$H^2(\mathbb{R}^3)$中的有界函数)
每个$u \in H^2(\mathbb{R}^3)$都有$\hat u \in L^1(\mathbb{R}^3)$，所以$u$几乎处处等于一个有界连续函数。对每个$a > 0$，
$$ \lVert u \rVert_\infty \le a \lVert \Delta u \rVert + \frac{1}{64 \pi^2 a^3} \lVert u \rVert . $$ {#eq:krel-sobolev-infinity}
:::

连续性是@thm:tdis-sobolev-embedding中取$s = 2 > \frac32$的情形。新的一点是$a$可以任意小；@exr:krel-sobolev-infinity利用对$\int |\hat u|$的柯西-施瓦茨不等式证明了@eq:krel-sobolev-infinity。

::: theorem thm:krel-kato (加藤定理)
设$V = V_1 + V_2$为实数，且满足$V_1 \in L^2(\mathbb{R}^3)$和$V_2 \in L^\infty(\mathbb{R}^3)$。则$V$关于$H_0 = -\Delta$有相对界$0$，且$H = -\Delta + V$在$H^2(\mathbb{R}^3)$上是自伴算子，在$C_c^\infty(\mathbb{R}^3)$上本质上是自伴的，并且有下界。
:::

::: proof
对于$u \in H^2(\mathbb{R}^3)$，@lem:krel-sobolev-infinity得出$V_1 u \in L^2$，且
$$ \lVert V u \rVert \le \lVert V_1 \rVert_2 \lVert u \rVert_\infty + \lVert V_2 \rVert_\infty \lVert u \rVert \le a \lVert V_1 \rVert_2 \lVert \Delta u \rVert + \Big( \frac{\lVert V_1 \rVert_2}{64 \pi^2 a^3} + \lVert V_2 \rVert_\infty \Big) \lVert u \rVert $$ {#eq:krel-kato-bound}
对每个$a > 0$都成立。因此有$H^2 \subset D(M_V)$，且$M_V$的相对界为$0$。$M_V$是对称的，因为$V$是实值的。$H_0$在$H^2$上是自伴算子（@prop:sadj-laplacian），并且$C_c^\infty$是它的核心（@prop:ubd-laplacian-core）。其余结论由Kato–Rellich定理给出，其中$m = 0$。
:::

这是**Kato关于Schrödinger算子的定理**。@exr:krel-atoms将其推广到$\mathbb{R}^{3N}$中的原子，如同Kato的论文中所述。

::: example ex:krel-hydrogen (氢)
在半径$1$处把$V = -1/|x|$分成$V_1 = V \chi_{\{|x| < 1\}}$和$V_2 = V \chi_{\{|x| \ge 1\}}$两部分（@fig:krel-split）。由极坐标得$\lVert V_1 \rVert_2^2 = 4\pi \int_0^1 r^{-2} r^2 \, dr = 4\pi$和$\lVert V_2 \rVert_\infty = 1$。所以氢原子算子@eq:krel-hydrogen是本质自伴的，其闭包是作用在$H^2(\mathbb{R}^3)$上的$-\Delta - 1/|x|$。

取$\lVert \Delta u \rVert$中$\frac12$的系数，即@eq:krel-kato-bound中的$a \lVert V_1 \rVert_2 = 2\sqrt\pi \, a = \frac12$。则有$64 \pi^2 a^3 = \sqrt\pi$，所以$b = \frac{2\sqrt\pi}{\sqrt\pi} + 1 = 3$，由@thm:krel-kato-rellich的第3部分得$H \ge -\frac{3}{1/2} = -6$。真正的下界是$-\frac14$（第十章）。该方法给出一个界，而非精确常数。
:::

::: figure fig:krel-split {fig=n12-krel-split width=0.95}
(a) @ex:krel-hydrogen中$V = -1/r$的两部分：$r < 1$上的$V_1$，以及有界的其余部分$V_2$。(b) $V_1$关于$r$、以极坐标的权$4\pi r^2$为权的平方，等于常数$4\pi$；它的面积是$\lVert V_1 \rVert_2^2 = 4\pi$。
:::

::: check chk:krel-kato-rellich
1. 在半径$R$处而不是$1$处把$V = -1/|x|$分成两部分。求$\lVert V_1 \rVert_2$和$\lVert V_2 \rVert_\infty$。
2. 设$A$是自伴算子，$B$是有界对称算子。第3部分给出怎样的$a$和$b$？它是否就是界$A + B \ge m - \lVert B \rVert$？
:::
