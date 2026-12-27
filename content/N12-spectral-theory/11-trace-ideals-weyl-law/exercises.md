---
title: 练习
---

::: exercise exr:trid-diagonal {level=1}
设 $A e_k = a_k e_k$ 在 $\ell^2$ 上以 $a_k \to 0$ 为权重。证明 $A$ 的奇异值是按递减顺序排列的数 $|a_k|$，因此有 $\lVert A \rVert_{\mathcal{S}_p} = (\sum_k |a_k|^p)^{1/p}$。若 $A \in \mathcal{S}_{p_0}$，则 $\lVert A \rVert_{\mathcal{S}_p}$ 随 $p \ge p_0$ 增大而递减，并当 $p \to \infty$ 趋于无穷时趋于 $\lVert A \rVert$。
:::

::: exercise exr:trid-no-schatten {level=1}
证明$A e_k = e_k / \log(k + 1)$在$\ell^2$上定义了一个紧算子，且当$p < \infty$时，它不属于任何$\mathcal{S}_p$。
:::

::: exercise exr:trid-projection {level=1}
设$P$为投射到一个维数为$n$的子空间上的正交投影。证明在任意标准正交基下，$\operatorname{tr} P = n$成立，且$\lVert P \rVert_{\mathcal{S}_p} = n^{1/p}$成立。
:::

::: exercise exr:trid-interval-trace {level=1}
$(0, L)$的狄利克雷特征值为$(k\pi/L)^2$。利用@thm:psum-theta证明
$$ \operatorname{tr} e^{t\Delta} = \frac{L}{\sqrt{4\pi t}} - \frac12 + \frac{L}{\sqrt{\pi t}} \sum_{j \ge 1} e^{-j^2 L^2/t} , $$
并由此推出@eq:trid-square-trace中的三项。
:::

::: exercise exr:trid-triangle {level=2}
设$1 < p < \infty$和$\frac1p + \frac1q = 1$。对于紧算子$C = \sum_n s_n \langle x_n, \cdot \rangle y_n$，求秩为$N$的$B_N$，使得$\lVert B_N \rVert_{\mathcal{S}_q} = 1$和$\operatorname{tr}(C B_N) = (\sum_{n \le N} s_n^p)^{1/p}$。由此推出$B$上有限秩的$\lVert C \rVert_{\mathcal{S}_p} = \sup |\operatorname{tr}(CB)|$，且满足$\lVert B \rVert_{\mathcal{S}_q} \le 1$，并由此得到@thm:trid-ideal中三角不等式的第二种证明。
:::

::: exercise exr:trid-trace-holder {level=2}
不用霍恩不等式证明@prop:trid-trace-holder。设$A = \sum_n s_n(A) \langle x_n, \cdot \rangle y_n$和$B \in \mathcal{S}_q$。证明$\operatorname{tr}(AB) = \sum_n s_n(A) \langle x_n, B y_n \rangle$。利用@eq:trid-ky-fan-sup和分部求和得到$|\operatorname{tr}(AB)| \le \sum_n s_n(A) s_n(B)$，最后用序列的赫尔德不等式完成证明。
:::

::: exercise exr:trid-kss-torus {level=2}
在$L^2(\mathbb{T})$上，设$\mathbb{T} = \mathbb{R}/\mathbb{Z}$和$e_k(x) = e^{2\pi i k x}$，对$g \in \ell^2(\mathbb{Z})$令$g(D) e_k = g(k) e_k$，并设$f \in L^2(\mathbb{T})$。用两种方式证明$\lVert f g(D) \rVert_{\mathcal{S}_2} = \lVert f \rVert_2 \lVert g \rVert_{\ell^2}$：一种从向量$f g(D) e_k$出发，另一种从$f g(D)$的核出发。
:::

::: exercise exr:trid-bathtub-equality {level=2}
证明：在@lem:trid-bathtub中取等号当且仅当$F = m \mathbf{1}_{|\xi| \le R}$几乎处处成立。由$\hat\varphi_k$的连续性可推得@eq:trid-li-yau是严格成立的。
:::

::: exercise exr:trid-volterra {level=2}
设 $J f(x) = \int_0^x f$ 在 $L^2[0, 1]$ 上。证明 $J J^*$ 的核为 $\min(x, y)$，其特征函数为 $\sin((k - \frac12)\pi x)$，且 $s_k(J) = \frac{2}{(2k - 1)\pi}$。
:::

::: exercise exr:trid-rectangle {level=3}
证明矩形$(0, a) \times (0, b)$的热迹为$\frac{ab}{4\pi t} - \frac{a + b}{4\sqrt{\pi t}} + \frac14$，加上一个误差项；对某个$c > 0$，该误差项为$O(t^{-1/2} e^{-c/t})$。由此推出，热迹可以确定矩形，且至多相差全等。
:::

::: exercise exr:trid-images {level=3}
设$I = (-r, r)$。证明@sec:trid-heat-trace中关于$\varphi_k$的公式在$\mathbb{R}$上关于$\pm r$是奇函数，周期为$4r$。利用$\int K_t(x - y) \sin(a x + b) \, dx = e^{-ta^2} \sin(a y + b)$证明$p_I(t, x, y) = \sum_{j \in \mathbb{Z}} \big( K_t(x - y + 4rj) - K_t(x + y - 2r + 4rj) \big)$，并在$x = y = 0$处重新得到@lem:trid-interval-kernel中的公式。
:::

::: exercise exr:trid-bs-ball {level=3}
设$V = -g \mathbf{1}_{|x| < 1}$定义在$\mathbb{R}^3$上。由@ex:trid-square-well可知，$g < 2$没有束缚态。对径向特征函数$\psi$，令$u(r) = r \psi(r)$，证明存在径向束缚态当且仅当$g > \pi^2/4$。为什么第一个束缚态是径向的？
:::

::: exercise exr:trid-karamata-monotone {level=3}
设$N(\lambda) = \lambda (1 + \sin \lambda)$。证明当$t \to 0$时$t \int_0^\infty e^{-t\lambda} \, dN(\lambda) \to 1$，并证明$N(\lambda)/\lambda$没有极限。@thm:trid-karamata中的哪个假设不成立？
:::

::: exercise exr:trid-thin-domain {level=3}
设 $U = \{(x, y) \in \mathbb{R}^2 : |y| < e^{-x^2}\}$。证明 $|U| = 2\sqrt\pi$，并证明 $N(\lambda) \sim \lambda/(2\sqrt\pi)$。证明 $U$不满足 @thm:trid-heat-trace的假设条件。
:::

::: exercise exr:trid-polygon {level=4 source=kac1966}
Kac [@kac1966] 指出，对于角为$\alpha_1, \ldots, \alpha_m$的多边形$U$，
$$ \operatorname{tr} e^{t\Delta_U} = \frac{|U|}{4\pi t} - \frac{|\partial U|}{8\sqrt{\pi t}} + \sum_i \frac{\pi^2 - \alpha_i^2}{24\pi\alpha_i} + o(1) . $$
1. 检查边长为$\pi$与@eq:trid-square-trace的平方的常数项。
2. 三角形$0 < y < x < \pi$的狄利克雷本征值为$j^2 + k^2$，具有$j > k \ge 1$。从@eq:trid-square-trace出发，计算其热迹至$o(1)$，并验证公式中的三项，其中常数为$\frac38$。
3. 证明在所有三角形中，常数项在等边三角形时最小，此时其值为$\frac13$。
:::

::: exercise exr:trid-liyau1983 {level=4 source=liyau1983}
兰兰和杨[@liyau1983]以形式$\frac1N \sum_{k \le N} \lambda_k \ge \frac{n}{n + 2} C_n (N/|U|)^{2/n}$证明了@eq:trid-li-yau。
1. 求 $C_n$，并证明它是 $\lambda_N$ 的韦伊定律的常数。
2. 证明@eq:trid-li-yau蕴含伯日林不等式$\sum_k (\lambda - \lambda_k)_+ \le \frac{2}{n + 2} \omega_n |U| \lambda^{1 + n/2} / (2\pi)^n$，可通过将左边写成$\max_N (N\lambda - \sum_{k \le N} \lambda_k)$来实现。
3. 证明逆命题，通过选取$\lambda$作为给定的$N$。
:::

::: exercise exr:trid-compute-disk {level=2 compute=true}
利用`DiskEigenvalues`和`Fit`中的`examples/N12/heattrace`，在窗口$[0.0002, 0.002]$上拟合单位圆盘的前$2000$个特征值对应的$A$、$L$和$c$，并解释从@sec:trid-computing的变化。
:::

::: exercise exr:trid-lean-trace {level=2 lean=true}
使用 Mathlib 中的 `LinearMap.IsSymmetric.trace_eq_sum_eigenvalues`，即迹等于特征值之和，证明在 Lean 中：一个实向量空间上的对称算子，若其特征值非负，则其迹非负。这说明了 @exr:trid-projection。
:::

## 谈谈它

- 热迹感知面积、周长和角落，却无法感知形状。特征值还能告诉你什么？
- 韦伊定律的证明不需要$U$的正则性，但无法给出具体速率。何时一个速率值得作为假设？
- 项目：用`heattrace`计算$\lambda_k / (4k)$，对圆盘求到$k = 10^4$，并寻找最小值。由@eq:trid-polya可知，对圆盘而言，它始终大于$1$。
