---
title: 本章小结
---

- 在极限中，质量可以通过三种方式逃逸：凸起滑走，尖峰变得更高更窄，平台向外铺开（@sec:mct-escape）。这类序列的最小包络$\sup_n |f_n|$的积分为$\infty$。
- 若$0 \le f_1 \le f_2 \le \cdots$趋于$f$，则$\int f_n \to \int f$（@thm:mct-monotone）。所以函数级数$g_k \ge 0$可以逐项积分（@prop:mct-series），并且$\nu(A) = \int_A g \, d\mu$是测度，满足$\int f \, d\nu = \int f g \, d\mu$（@prop:mct-density-measure）。
- 当$f_n \ge 0$时，$\int \liminf_n f_n \le \liminf_n \int f_n$：质量可能在极限中损失，但不会凭空产生（@thm:mct-fatou）。
- 若$f_n \to f$几乎处处成立，且$|f_n| \le g$，其中$g$可积，则$\int |f_n - f| \to 0$且$\int f_n \to \int f$（@thm:mct-dominated）。在有限测度空间上，常数界就够了（@cor:mct-bounded）。
- 有可积包络时，含参数的积分连续（@thm:mct-parameter-continuity）；有导数的包络时，可以在积分号下求导（@thm:mct-parameter-derivative）。所以$\int_0^\infty e^{-tx} \frac{\sin x}{x} \, dx = \frac{\pi}{2} - \arctan t$对$t > 0$成立（@prop:mct-sinc-laplace），伽马函数是可导的。
- 称一个函数族一致可积，如果$\sup_f \int_{\{|f| > M\}} |f| \to 0$（@def:mct-uniformly-integrable）。在有限测度空间上，一致可积性和几乎处处收敛推出$\int |f_n - f| \to 0$，不需要包络（@thm:mct-vitali）。
- 若级数满足$\sum_k \int |g_k| < \infty$，则可逐项积分（@cor:mct-series-signed）。由此得到$\int_0^1 x^{-x} \, dx = \sum_n n^{-n}$（@prop:mct-sophomore，@alg:mct-sophomore），以及博雷尔-坎泰利第一引理（@prop:mct-borel-cantelli）。
- 对于期望，这三个定理证明了尾部公式、对各项任意分布的 Wald 恒等式，以及对离散条件的塔式法则（@sec:mct-link-p1）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $g \cdot \mu$ | 关于$\mu$密度为$g$的测度 | @sec:mct-monotone |
| $\tau(M)$ | 函数族的尾部函数$\sup_{f \in \mathcal{F}} \int_{\{\lvert f \rvert > M\}} \lvert f \rvert \, d\mu$ | @sec:mct-uniform-integrability |
| $\varphi_M$ | 在$\pm M$处截断一个数 | @sec:mct-uniform-integrability |
