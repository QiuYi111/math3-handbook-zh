---
title: 本章小结
---

- 可测矩形$A \times B$生成乘积 σ-代数$\mathcal{A} \otimes \mathcal{B}$（@def:fub-product-sigma）。平面的 Borel 集就是$\mathcal{B}(\mathbb{R}) \otimes \mathcal{B}(\mathbb{R})$（@prop:fub-borel-plane）。可测集的每个截面$E_x$或$E^y$，以及可测函数的每个截面，都是可测的（@def:fub-section、@prop:fub-sections）。
- 对 σ-有限的$\mu$和$\nu$，切片$\nu(E_x)$和$\mu(E^y)$是可测的，两种积分方式得到的结果相同（@thm:fub-product-measure）。这个数就是乘积测度$(\mu \otimes \nu)(E)$的值，它也是唯一满足$(\mu \otimes \nu)(A \times B) = \mu(A) \nu(B)$的测度（@def:fub-product-measure）。在 Borel 集上，$m \otimes m = m_2$。
- Tonelli 定理：对可测的$f \ge 0$，二重积分与两种迭代积分都相等，取值于$[0, \infty]$（@thm:fub-tonelli）。Fubini 定理：对可积的$f$有同样的结论，其中内层积分对几乎每个点都存在（@thm:fub-fubini）。通常的做法是先用 Tonelli 定理处理$|f|$，再用 Fubini 定理处理$f$。对完备测度及乘积测度的完备化，结论对几乎每个截面对成立（@thm:fub-complete）。
- 每个条件都不可少。存在一个双重级数和一个单位正方形上的函数，它们的迭代求和分别为$1$和$0$，迭代积分分别为$\frac{\pi}{4}$和$-\frac{\pi}{4}$（@prop:fub-double-series、@prop:fub-bad-function、@alg:fub-double-series）。$[0, 1]$上的计数测度不是 σ-有限的，此时对角线可以有两种不同的面积。
- 层蛋糕公式$\int f \, d\mu = \int_0^\infty \mu\{f > t\} \, dt$用集合$\{f > t\}$的测度来计算积分（@prop:fub-layer-cake）。可积函数的卷积$f * g$是可积的，且满足$\int f * g = \int f \int g$（@def:fub-convolution、@prop:fub-convolution-l1）。Tonelli 定理还能不用极坐标就得到$\int e^{-x^2} \, dx = \sqrt\pi$（@ex:fub-gaussian）。
- 独立随机变量的联合分布是各自分布的乘积。均匀随机数的小数位是相互独立的公平硬币（@thm:fub-binary-digits）；把这些数字分发出去，就得到一列具有任意给定分布的独立随机变量（@prop:fub-independent-sequences、@alg:fub-digits）。对每个$X \ge 0$，尾部公式$\mathbb{E}[X] = \int_0^\infty \mathbb{P}(X > t) \, dt$都成立（@prop:fub-tail-formula、@sec:fub-link-p1）。
- Etemadi 的证明给出了强（大数）定律：对两两独立、同分布且均值有限的随机变量成立（@thm:fub-strong-law）。证明中用到截断、沿$k_n = \lfloor \alpha^n \rfloor$使用切比雪夫不等式、Borel–Cantelli 引理以及单调级数。因此几乎每个数都是正规数（@sec:fub-strong-law）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathcal{A} \otimes \mathcal{B}$ | 由可测矩形生成的乘积σ-代数 | @sec:fub-rectangles |
| $E_x$、$E^y$ | 集合$E$⊂$X \times Y$在$x$处的竖直截面与在$y$处的水平截面 | @sec:fub-rectangles |
| $f_x$、$f^y$ | 函数$f$（定义在$X \times Y$上）的截面$y \mapsto f(x, y)$和$x \mapsto f(x, y)$ | @sec:fub-rectangles |
| $\mu \otimes \nu$ | 两个σ-有限测度的乘积测度 | @sec:fub-product-measure |
| $f * g$ | 两个在$\mathbb{R}^n$上的可积函数的卷积 | @sec:fub-uses |
| $d_k(x)$ | 数$x \in [0, 1)$的第$k$位二进制数字 | @sec:fub-link-p1 |
