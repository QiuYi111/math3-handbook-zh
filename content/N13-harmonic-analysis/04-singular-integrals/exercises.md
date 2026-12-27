---
title: 练习
---

::: exercise exr:hcz-block {level=1}
求直线上$f = 1_{[0, 1]}$在高度$\alpha = \frac18$处的分解。
:::

::: exercise exr:hcz-mean-zero {level=1}
下列平面上的核中，哪些在单位圆上的平均值为$0$：$\frac{x_1}{|x|^3}$、$\frac{x_1^2}{|x|^4}$、$\frac{x_1^2 x_2}{|x|^5}$、$\frac{x_1^4 - x_2^4}{|x|^6}$？哪个$\frac{1}{|x|^2}$的倍数能修正其余几个？
:::

::: exercise exr:hcz-r1r2 {level=1}
求$R_1 R_2$在$\mathbb{R}^n$上的符号，以及它在平面上的核。
:::

::: exercise exr:hcz-scaling {level=1}
设$1 < p, q < \infty$。设$T$是核满足$K(rx) = r^{-n} K(x)$的奇异积分，并假设对所有具有紧支集的$f \in C^1(\mathbb{R}^n)$，有$\lVert Tf \rVert_q \le C \lVert f \rVert_p$。证明$p = q$或$T = 0$。
:::

::: exercise exr:hcz-gradient {level=2}
设$k \in C^1(\mathbb{R}^n \setminus \{0\})$，且$|k(x)| \le A |x|^{-n}$和$|\nabla k(x)| \le A |x|^{-n-1}$成立。证明$k(x - y)$是 Calderón-Zygmund 核，常数为$2^{n+1} A$和$\delta = 1$。因此它满足 Hörmander 条件。
:::

::: exercise exr:hcz-riesz-lower {level=2}
设$1 < p < \infty$。证明对所有$f \in L^p(\mathbb{R}^n)$，有$\lVert f \rVert_p \le C_p \sum_{j=1}^n \lVert R_j f \rVert_p$，其中常数与$n$无关。
:::

::: exercise exr:hcz-ball {level=2}
设$B$为平面上的单位球。证明$R_1 1_B$无界。
:::

::: exercise exr:hcz-not-l1 {level=2}
设$f \in L^1(\mathbb{R}^n)$，且$f \ge 0$和$\int f \, dx > 0$成立。证明$R_1 f$不属于$L^1(\mathbb{R}^n)$。在锥里远离$0$处比较$R_1 f$与$|x|^{-n}$。
:::

::: exercise exr:hcz-cauchy-riemann {level=2}
设$1 < p < \infty$。证明对$u \in \mathcal{S}(\mathbb{R}^2)$和$j = 1, 2$，有$\lVert \partial_j u \rVert_p \le C_p \lVert \partial_1 u + i \partial_2 u \rVert_p$。
:::

::: exercise exr:hcz-l2 {level=3}
沿第4.4节的思路证明@lem:hcz-l2。
:::

::: exercise exr:hcz-riesz-rotation {level=3}
证明 @prop:hcz-riesz-rotation。
:::

::: exercise exr:hcz-sequence {level=3}
1. 设$K$满足@eq:hcz-size、@eq:hcz-smooth和@eq:hcz-cancel。证明存在序列$\varepsilon_k \to 0$，使得对所有$f \in L^p$和$1 < p < \infty$，$T_{\varepsilon_k} f$在$L^p$中收敛。
2. 设$K(x) = |x|^{-n+is}$，其中$s > 0$。证明$\varepsilon_k = e^{-2\pi k/s}$是这样的序列。将其极限与$\varepsilon_k' = e^{-(2\pi k + \psi)/s}$的极限比较。
:::

::: exercise exr:hcz-holder {level=3}
设$T$如@cor:hcz-pointwise所述，常数为$A$和$\delta$，并设$0 < a < \delta$。设$f$具有紧支集，且对所有$x$和$y$都有$|f(x) - f(y)| \le |x - y|^a$。证明经过在一个零测集上改变后，有$|Tf(x) - Tf(w)| \le C |x - w|^a$，其中$C$只依赖于$n$、$A$、$\delta$和$a$。
:::

::: exercise exr:hcz-doubling {level=3}
设$\mu \ne 0$是定义在$\mathbb{R}^n$上的Radon测度，且对所有立方体$Q$有$\mu(2Q) \le A \mu(Q)$，其中$2Q$以相同中心、边长为两倍。设$f \in L^1(\mu)$和$\alpha > 0$。求出测度$\mu$的分解$f = g + \sum_k b_k$，其形式如@thm:hcz-decomposition中第1至第3部分所述。哪个常数替代了$2^n$？
:::

::: exercise exr:hcz-dini {level=4 source=calderonzygmund1952}
设$\Omega$在$S^{n-1}$上连续，平均值为$0$；设$w(t)$是$|\Omega(\theta) - \Omega(\theta')|$在$|\theta - \theta'| \le t$上的最大值，并假设$\int_0^1 w(t) \frac{dt}{t} < \infty$。Calderón 和 Zygmund 证明了这些核在$L^p$上的界、弱型界以及几乎处处收敛。证明这两个界。
:::

::: exercise exr:hcz-llogl {level=4 source=calderonzygmund1956}
设$n \ge 2$，$\Omega$为偶函数，平均值为$0$，且$\int |\Omega| \log(2 + |\Omega|) \, d\sigma < \infty$。未给出光滑性条件。

1. 证明公式@eq:hcz-symbol给出有界的$m$，且截断$T_{\varepsilon,R} f$在$L^2$中收敛于乘子为$m$的算子$T$。
2. 该文表明，$R_j T$具有核$\Omega_j(x / |x|) |x|^{-n}$，其中$\Omega_j$是奇函数且可积。利用这一点，对$1 < p < \infty$，估计$T$在$L^p$上的界。
:::

::: exercise exr:hcz-compute {level=2 compute=true}
在环面上，设$s = \sin^2 \pi x_1 + \sin^2 \pi x_2$。设$f_\varepsilon$为$(\varepsilon^2 + s)^{-2}$减去其平均值，并设$h_\varepsilon = \frac{\sin 2\pi x_1 \, \sin 2\pi x_2}{\varepsilon^2 + s}$。设$\Delta u = f_\varepsilon$或$\Delta u = h_\varepsilon$。对$p = 1.1$、$2$、$8$，以及$\varepsilon = 0.4$、$0.2$、$0.1$，计算$\lVert \partial_1 \partial_2 u \rVert_p / \lVert \Delta u \rVert_p$。对$p = 2$，哪个界成立？与@ex:hcz-endpoints比较。
:::

::: exercise exr:hcz-lean {level=3 lean=true}
给定有理数表$a_j \ge 0$。用 Lean 编写一个递归函数，找出长度为$2^m$的区间中，平均值高于$\alpha$的最大二进制块。证明每个块的平均值都高于$\alpha$；若整个区间的平均值不超过$\alpha$，则每个块的平均值至多为$2\alpha$；并证明$a_j \le \alpha$在块外成立。在@ex:hcz-one-cube上测试该函数。
:::

::: lean exr:hcz-lean
:::

## 说一说

- 向朋友解释：为什么积分$0$的坏部分比它的绝对值更容易处理（$T$）。
- 讨论：$K$中的三个条件各自在何处用到？缺少其中一个会怎样？
- 画平面中的直线来说明旋转法。为什么旋转法要求核是奇函数？
- 项目：修改第4.9节的程序，使其在环面上求解$\Delta u = f$，并对有跳跃的函数$f$画出$u$及其二阶导数。
