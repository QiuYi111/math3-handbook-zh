---
title: 西格尔均值定理
---

我们回到开头提出的问题。关于$\lambda_1$的$X_n$定律由@thm:mahl-finite-volume保证存在，我们可以通过展开来计算它。

::: theorem thm:mahl-siegel-formula (西格尔均值定理) {lean="none: not in Mathlib"}
设 $n \ge 2$，设 $f \ge 0$ 是定义在 $\mathbb{R}^n$ 上的贝尔函数。则
$$ \int_{X_n} \sum_{v \in \Lambda, \, v \ne 0} f(v) \, d\lambda_1(\Lambda) = \int_{\mathbb{R}^n} f(x) \, dx . $$ {#eq:mahl-siegel-formula}
如果求和仅针对$\Lambda$中的原始向量，则右边为$\frac{1}{\zeta(n)}\int f(x) \, dx$，其中$\zeta(n) = \sum_{m \ge 1} m^{-n}$。
:::

::: proof
我们对$n = 2$证明该定理。西格尔对所有$n$的证明见[@siegel1945b]；另参见[@macbeathrogers1958]。

设$G = SL(2, \mathbb{R})$，设$\Gamma = SL(2, \mathbb{Z})$，设$U \subset \Gamma$为矩阵$u_m = \begin{pmatrix} 1 & m \\ 0 & 1 \end{pmatrix}$（其中$m \in \mathbb{Z}$）构成的群。$\mathbb{Z}^2$的每个原始向量都是某个$\gamma \in \Gamma$的第一列$\gamma e_1$，并且$\gamma e_1 = \gamma'e_1$当且仅当$\gamma' \in \gamma U$。

在坐标$g = kan$下，当$x = n_{12}$且$0 \le x < 1$时，令$\varphi(g) = f(ge_1)$；否则令$\varphi(g) = 0$。矩阵$gu_m$与$g$有相同的$k$和$a$，只是用$x + m$代替了$x$。因此对每个$g$，恰有一个$gu_m$使$0 \le x + m < 1$成立。我们把$\Gamma$中的元素分成等价类$\gamma U$，得到
$$ \sum_{\gamma \in \Gamma} \varphi(g\gamma) = \sum_{\gamma U \in \Gamma/U} \sum_{m \in \mathbb{Z}} \varphi(g\gamma u_m) = \sum_{\gamma U \in \Gamma/U} f(g\gamma e_1) = \sum_{v \in g\mathbb{Z}^2 \text{ primitive}} f(v) . $$ {#eq:mahl-primitive-sum}
现在将@eq:mahl-unfold应用于$\varphi$，使用测度@eq:mahl-hyperbolic。我们有$ge_1 = a_1k_1$，其中$a_1 = r$、$y = r^{-2}$、$dy/y^2 = 2r \, dr$（至多相差定向）。因此
$$ \int_{G/\Gamma} \sum_{v \text{ primitive}} f(v) \, d\lambda = \int_K \int_0^\infty \int_0^1 f(rk_1) \, dx \, 2r \, dr \, dk = \frac1\pi \int_{\mathbb{R}^2} f(x) \, dx . $$ {#eq:mahl-polar}
最后一步是在极坐标下积分，其中$dk = d\theta/2\pi$。$\lambda$的总质量为$\frac\pi6$，这一点由@thm:mahl-modular得出。我们除以该值，得到因子$6/\pi^2$，由@prop:hilb-basel可知它等于$1/\zeta(2)$。

每个非零的$v \in \Lambda$都可唯一地写成$mw$，其中$m \ge 1$且$w$是原始向量。我们将该结果应用于$x \mapsto f(mx)$，其积分为$m^{-2}\int f$。对$m$求和得到$\frac{1}{\zeta(2)}\sum_m m^{-2}\int f = \int f$。所有项都$\ge 0$，因此由@thm:fub-tonelli可知，求和的次序与积分的次序无关。
:::

取$f = \mathbf{1}_B$时，定理所说的正是开头所承诺的内容。对任意形状的$B$，博雷尔集$B$中非零格点的平均个数等于它的体积。

::: example ex:mahl-count-five (面积五)
设$B$的面积为$5$。$B$中非零点的平均个数为$5$，原始点的平均个数为$30/\pi^2 \approx 3.0396$。一个采用第12.9节方法的程序抽取了$20000$个随机格，并在面积为$5$的三个区域中计数（@fig:mahl-count）。平均值一致。三个直方图各不相同，因此点数的规律依赖于$B$的形状。对于满足$B = -B$的区域，点数为偶数。
:::

::: figure fig:mahl-count {fig=g12-mahl-count width=1.0}
随机格在三个面积为$5$的区域中的原始点个数，各来自$20000$个格；各组的分布规律不同，但均值都是$30/\pi^2 \approx 3.04$（虚线）。
:::

该定理也给出了尖点的测度，而且这里的规律是精确的。

::: example ex:mahl-short-probability (短向量多久出现一次？)
设$n = 2$且$0 < r \le 1$，设$B$为半径为$r$的开圆盘。余体积为$1$的格中，两个线性无关的向量$v, w$满足$|v||w| \ge |\det(v, w)| \ge 1$。因此，$\Lambda$在$B$中的原始向量要么是一对$\pm v$，要么一个也没有。它们的平均个数为$2\lambda_1(\ell < r)$，且
$$ \lambda_1(\ell < r) = \frac12 \cdot \frac{6}{\pi^2} \cdot \pi r^2 = \frac{3r^2}{\pi} \qquad (0 < r \le 1) . $$ {#eq:mahl-short}
对于$r = \frac12$它是$0.2387$，对于$r = 1$它是$0.9549$。因此，所有平面格中只有$4.5\%$满足$\ell \ge 1$。对于$r > 1$，该公式不成立，因为一个格可能在$B$中有好几对向量。
:::

::: pitfall pit:mahl-variance
均值有限并不意味着方差有限。平面上满足$\ell(\Lambda) = s$的格，当$s$较小时，单位圆盘内约有$2/s$个非零点，它们全是一个向量的倍数。由@eq:mahl-short可知，$s$的密度为$6s/\pi$，而$\int_0 s^{-2} \cdot s \, ds$发散。因此当$n = 2$时，所有非零点个数的样本均值收敛很慢。圆盘中原始点的个数没有这个问题。
:::

该定理可用于存在性证明。如果$B$的体积小于$1$，那么$B$中非零点的平均个数小于$1$，因此某个格在$B$中没有非零点。@exr:mahl-density由此得到$\mathbb{R}^n$中最佳格填充密度的下界。

::: check chk:mahl-mean-value
1. 为什么@eq:mahl-siegel-formula排除了$v = 0$？
2. 证明该定理对$n = 1$不成立。证明过程中的哪一步没有对应？
3. 一个区域的面积为$1$且$B = -B$。证明存在一个余体积为$1$的格，它在$B$中没有非零点。
:::
