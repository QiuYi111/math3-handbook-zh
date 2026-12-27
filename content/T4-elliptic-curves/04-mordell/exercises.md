---
title: 练习
---

::: exercise exr:mord-two-heights {level=1}
计算$H$和$h$在$-\tfrac32$和$\tfrac{129}{100}$处的值。
:::

::: exercise exr:mord-count-three {level=1}
列出满足$H(x) \leq 3$的有理数$x$。共有多少个？这个数量与@prop:mord-finite-height的证明中的界相比如何？
:::

::: exercise exr:mord-rank-x3-plus-1 {level=1}
欧拉证明了@prop:glaw-e1-z6中的六个点就是$y^2 = x^3 + 1$的全部$E(\mathbb{Q})$点。求秩和挠子群，并验证$[E(\mathbb{Q}) : 2E(\mathbb{Q})] = 2^r\,|E(\mathbb{Q})[2]|$。
:::

::: exercise exr:mord-model-heights {level=1}
变换$X = 4x$、$Y = 8y + 4$把$y^2 + y = x^3 - x$变为$Y^2 = X^3 - 16X + 16$。计算$H(x)$和$H(X)$在$5P = (\tfrac14, -\tfrac58)$和$7P = (-\tfrac59, \tfrac{8}{27})$处的值。然后证明$H(x)/4 \leq H(4x) \leq 4H(x)$对每个有理数$x$成立。
:::

::: exercise exr:mord-torsion-height-zero {level=1}
在$y^2 = x^3 + 1$上定义$P = (2, 3)$。计算$h(2^nP)/4^n$在$n = 0, 1, 2, 3$处的值，并通过@prop:mord-canonical-quadratic解释该极限。
:::

::: exercise exr:mord-lean-doubling {level=1 lean=true}
在$y^2 = x^3 - 2$上，点$P = (3, 5)$处的切线斜率为$3x^2/(2y)$。在Lean中，通过`norm_num`对$\mathbb{Q}$进行证明，可得该斜率为$\tfrac{27}{10}$，即$(\tfrac{27}{10})^2 - 2 \cdot 3 = \tfrac{129}{100}$，且$(\tfrac{129}{100}, -\tfrac{383}{1000})$位于曲线上。
:::

::: exercise exr:mord-alpha-x3-minus-x {level=2}
求$\alpha$在$y^2 = x^3 - x$上的像。@prop:mord-alpha-image中的哪些候选值会出现？
:::

::: exercise exr:mord-double-three-five {level=2}
在$y^2 = x^3 - 2$上取$P = (3, 5)$。用@ex:mord-double-three-five的$\Phi$和$\Psi$计算$h(2P) - 4h(P)$和$h(4P) - 4h(2P)$，并将它们与$\kappa'' = \log 17$比较。
:::

::: exercise exr:mord-x3-plus-1-mod-2 {level=2}
通过 2-同源计算$y^2 = x^3 + 1$的$E(\mathbb{Q})/2E(\mathbb{Q})$，不使用欧拉定理。(a) 把点$(-1, 0)$移到$(0, 0)$，并求出$a$、$b$和$\bar{E}$。(b) 证明$\alpha(\Gamma) = \{1, 3\}$。(c) 证明$\bar{\alpha}(\bar{\Gamma}) = \{1, -3\}$；对于类$-1$，将@eq:mord-quartic模 3 约化。(d) 求$[\Gamma : 2\Gamma]$和$r$。
:::

::: exercise exr:mord-x3-minus-x-rank {level=2}
用@prop:mord-index-formula证明$y^2 = x^3 - x$的秩为 0，并求出$[\Gamma : 2\Gamma]$。
:::

::: exercise exr:mord-x3-plus-x-rank {level=2}
证明$y^2 = x^3 + x$的秩为 0。其中$\alpha$很小，$\bar{\alpha}$可以达到最大值。
:::

::: exercise exr:mord-canonical-37a {level=2 compute=true}
运行 @alg:mord-canonical 对 $P = (0, 0)$ 在 $y^2 + y = x^3 - x$ 上，使用 $n \leq 12$。将 $\hat{h}(P)$ 保留至四位数字，并说明从第 $n$ 位开始，前四位数字不再改变。
:::

::: exercise exr:mord-descent-m {level=3}
设 $m \geq 2$，并将 @thm:mord-descent中的（c）和（d）替换为：对所有 $P$，有 $h(mP) \geq m^2h(P) - \kappa$，且 $\Gamma/m\Gamma$为有限值。证明 $\Gamma$仍为有限生成的。
:::

::: exercise exr:mord-second-lemma {level=3}
设$D$为$f$在@eq:mord-integral中的判别式，并定义
$$ f_1 = -12X^2Z - 8aXZ^2 + (4a^2 - 16b)Z^3 , \qquad g_1 = 3X^3 - aX^2Z - 5bXZ^2 + (2ab - 27c)Z^3 . $$
(a) 验证 $f_1\Phi + g_1\Psi = 4DZ^7$。 (b) 证明 $\gcd(\Phi(m, e^2), \Psi(m, e^2))$ 整除 $4D$。〔(c)〕用这个恒等式和一个显式的 $C$ 证明 @thm:mord-height-lemmas 的 (b) 部分，不用结式：对适当的 $A$，分别处理 $|m| \geq Ae^2$ 和 $|m| < Ae^2$。
:::

::: exercise exr:mord-alpha-hom {level=3}
证明@prop:mord-alpha-hom：$\bar{\alpha}$是同态，其核为$\phi(\Gamma)$。对于核，证明$\bar{x} = w^2$与$w \neq 0$的原像为$x = (w^2 - a + \bar{y}/w)/2$，$y = wx$。
:::

::: exercise exr:mord-index-formula {level=3}
(a) 证明$E$和$\bar{E}$的秩相同。(b)$\bar{E}$的配对曲线是$y^2 = x^3 + 4ax^2 + 16bx$。证明@prop:mord-index-formula给出的$2^r$，对$\bar{E}$和$E$来说是相同的。(c) 证明$\varepsilon\,[\Gamma : 2\Gamma] = \bar{\varepsilon}\,[\bar{\Gamma} : 2\bar{\Gamma}]$，其中当$b$是平方数时$\bar{\varepsilon}$为 1，否则为 2。
:::

::: exercise exr:mord-mordell1922 {level=4 source=mordell1922}
兰兰的降维将点对半，正如@thm:mord-descent证明中的第3步所示。设$E$为@eq:mord-integral，且$P = (x_1, y_1)$是具有$2P \neq O$的点。（a）证明具有$2Q = P$的点$Q \in E(\mathbb{C})$的$x$坐标是$\Phi(X, 1) - x_1\Psi(X, 1)$的根。（b）证明存在四个这样的$Q$，其$x$坐标各不相同。（c）在$y^2 = x^3 - 2$上取$P = (\tfrac{129}{100}, -\tfrac{383}{1000})$。求出四次方程，其有理根，并找出所有具有$2Q = P$的有理$Q$。
:::

::: exercise exr:mord-weil1929 {level=4 source=weil1929}
韦伊在每个数域上都证明了该定理。取$K = \mathbb{Q}(i)$、$E : y^2 = x^3 - 2x$和$P = (-1, 1)$。(a) 证明$[i](x, y) = (-x, iy)$是从$E$到它自身的一个允许的变量替换，因而是$E(K)$的自同构，并且$[i]^2 = -1$。(b) 对$2P$应用@thm:tors-nagell-lutz，证明$P$具有无限阶。(c) 证明$P$和$[i]P$生成$E(K)$的一个秩为 2 的子群，因此$E$在$K$上的秩至少为 2。
:::
