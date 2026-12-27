---
title: 练习
---

::: exercise exr:rmk-which-radon {level=1}
下列哪些$\mathbb{R}$上的博雷尔测度是拉东测度？(a)$\delta_0 + m$。(b)$\mu(E)$是$E$中整数的个数。(c)$\mu(E) = \int_{E \setminus \{0\}} x^{-2} \, dx$。
:::

::: exercise exr:rmk-urysohn-explicit {level=1}
设$K = [0, 1]$和$V = (-\frac12, 2)$。在$\mathbb{R}$的每一段上计算$f(x) = d(x, \mathbb{R} \setminus V)/(d(x, \mathbb{R} \setminus V) + d(x, K))$，并验证$K \prec f \prec (-1, 3)$。
:::

::: exercise exr:rmk-not-positive {level=1}
下列哪些$C_c(\mathbb{R})$上的线性泛函是正的？(a)$f(0) + f(1)$。(b)$\int_{-1}^{1} x f(x) \, dx$。(c)$\int_{\mathbb{R}} f \, dx - f(0)$。
:::

::: exercise exr:rmk-sum-measure {level=2}
设$\Lambda_1$和$\Lambda_2$是$C_c(X)$上的正泛函，对应的拉东测度分别为$\mu_1$和$\mu_2$，且$c \ge 0$。证明$\Lambda_1 + c \Lambda_2$对应的拉东测度为$\mu_1 + c \mu_2$。
:::

::: exercise exr:rmk-compact-space {level=2}
设$X$是紧豪斯多夫空间，$\Lambda$是$C_c(X)$上的正泛函。证明$\lVert \Lambda \rVert = \Lambda 1$对一致范数成立，且其测度满足$\mu(X) = \Lambda 1$。
:::

::: exercise exr:rmk-haar-positive-reals {level=2}
设$f \in C_c((0, \infty))$和$c > 0$。用代换$x = e^t$证明$\int_0^\infty f(cx) \, dx/x = \int_0^\infty f(x) \, dx/x$。证明$(0, \infty)$上的勒贝格测度不是群$(0, \infty)$在乘法下的哈尔测度。
:::

::: exercise exr:rmk-weak-riemann {level=2}
设$\nu_n = \frac1n \sum_{k=0}^{n-1} \delta_{k/n}$和$\rho_n = \frac1n \sum_{k=1}^{n} \delta_{(k - 1/2)/n}$是$[0, 1]$上的测度。证明它们都弱收敛于$[0, 1]$上的勒贝格测度。对$f(x) = x^2$计算误差$|\int f \, d\nu_n - \frac13|$和$|\int f \, d\rho_n - \frac13|$。
:::

::: exercise exr:rmk-dirac-limit {level=2}
证明$\delta_{1/n}$在$\mathbb{R}$上弱收敛于$\delta_0$，尽管对每个$n$都有$\delta_{1/n}((0, \infty)) = 1$。证明对每个$f \in C_c(\mathbb{R})$都有$\int f \, d\delta_n \to 0$，但$\delta_n$不弱收敛于任何有限拉东测度。
:::

::: exercise exr:rmk-cc-dense-l1 {level=2}
设$\mathbb{R}$上的$\mu = \delta_0 + m$和$f = \mathbf{1}_{\mathbb{Q} \cap [0, 1]}$。对$\varepsilon > 0$，求一个$g \in C_c(\mathbb{R})$满足$\int |f - g| \, d\mu < \varepsilon$。
:::

::: exercise exr:rmk-cc-not-dense-linf {level=2}
证明$\lVert \mathbf{1}_{[0, \infty)} - g \rVert_\infty \ge \frac12$对$L^\infty(m)$中的每个连续函数$g : \mathbb{R} \to \mathbb{R}$成立。因此$C_c(\mathbb{R})$在$L^\infty(m)$中不稠密。
:::

::: exercise exr:rmk-dual-signed {level=2}
设$\Lambda f = f(0) - f(1)$在$C_0(\mathbb{R})$上。求@thm:rmk-dual对应的有号测度$\nu$、其全变差$|\nu|$，以及$\lVert \Lambda \rVert$。
:::

::: exercise exr:rmk-support {level=3}
设$\mu$是$X$上的拉东测度，设$S$是由满足如下条件的点$x$组成的集合：每个包含$x$的开集都有正测度。证明$S$是闭集，且$\mu(X \setminus S) = 0$。求$S$在$m$、$\delta_x$及@prop:rmk-riemann-sums的测度$\mu_n$情况下的值。
:::

::: exercise exr:rmk-lusin {level=3}
证明@prop:rmk-lusin。先设$0 \le f < 1$在某个紧集外为零，并把$f = \sum_{k \ge 1} 2^{-k} \mathbf{1}_{T_k}$写成博雷尔集$T_k$的形式。
:::

::: exercise exr:rmk-weak-cdf {level=3}
设$\mu_n$和$\mu$是$\mathbb{R}$上的博雷尔概率测度，但初译中$F_n(x) = \mu_n((-\infty, x])$、$F(x) = \mu((-\infty, x])$未翻译，此处仅描述结构，不作进一步推断。若$\mu_n$弱收敛于$\mu$，则对每个使$F$连续的点$x$，都有$F_n(x) \to F(x)$。
:::

::: exercise exr:rmk-riesz1909 {level=4 source=riesz1909}
里斯把$C[a, b]$上的泛函写成斯蒂尔杰斯积分。设$\Lambda$是$C[a, b]$上的正泛函，$\alpha$是它的递增函数（来自@prop:bv-riesz-positive），$\mu$是它的拉东测度（来自@thm:rmk-riesz）。证明：对$a < t < b$和$\alpha(b) = \mu([a, b])$有$\alpha(t) = \mu([a, t])$。$\alpha$如何说明在$a$处有一个点质量？
:::

::: exercise exr:rmk-haar1933 {level=4 source=haar1933}
哈尔数了平移。设$K \subseteq \mathbb{R}$是紧集，令$V_N = (0, 1/N)$。设$(K : V_N)$是覆盖$K$所需的平移$x + V_N$的最少个数。证明：对$a > 0$有$([0, a] : V_N) = \lfloor aN \rfloor + 1$。证明：当$K$是有限个互不相交的闭区间的并时，$(K : V_N)/([0, 1] : V_N) \to m(K)$成立。
:::

::: exercise exr:rmk-compute {level=2 compute=true}
对$\Lambda f = \int_0^3 x f(x) \, dx + f(1)$在$[a, b] = [1, 2]$上运行@alg:rmk-measure，取$h = 2^{-k}$，$k = 2, \dots, 12$。求出各界的极限并解释。该算法对$\Lambda f = f(1)$给出什么？
:::

::: exercise exr:rmk-lean {level=2 lean=true}
在 Mathlib 中，`RealRMK.rieszMeasure`是@thm:rmk-riesz的测度。用 Lean 验证狄拉克测度在紧集上是有限的，即@def:rmk-radon的第一个条件。
:::
