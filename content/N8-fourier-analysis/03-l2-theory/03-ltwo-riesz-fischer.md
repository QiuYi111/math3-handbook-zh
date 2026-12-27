---
title: 里斯-菲舍尔定理
---

设$\ell^2(\mathbb{Z})$是由复数列$c = (c_n)_{n \in \mathbb{Z}}$构成的空间，满足$\sum_n |c_n|^2 < \infty$。它是希尔伯特空间，内积为$\langle a, c \rangle = \sum_n \overline{a_n} c_n$，即$\mathbb{Z}$上计数测度的空间$L^2$，由@thm:lsp-riesz-fischer知其完备。由贝塞尔不等式，$f \in L^2(\mathbb{T})$的系数构成序列$\hat f \in \ell^2(\mathbb{Z})$。是否每个$\ell^2(\mathbb{Z})$中的序列都能这样得到？

::: theorem thm:ltwo-riesz-fischer (圆上的里斯-菲舍尔定理)
设$c \in \ell^2(\mathbb{Z})$。对每个$n$，存在$f \in L^2(\mathbb{T})$满足$\hat f(n) = c_n$，且它几乎处处唯一。部分和$\sum_{|n| \le N} c_n e_n$在$L^2(\mathbb{T})$中收敛于$f$。映射$f \mapsto \hat f$是$L^2(\mathbb{T})$到$\ell^2(\mathbb{Z})$的酉同构。
:::

::: proof
设$P_N = \sum_{|n| \le N} c_n e_n$。对$M > N$，由正交规范性得$\lVert P_M - P_N \rVert_2^2 = \sum_{N < |n| \le M} |c_n|^2$，当$N \to \infty$时它趋于$0$，因为$\sum |c_n|^2$收敛。所以$(P_N)$是柯西列。空间$L^2(\mathbb{T})$完备（@thm:lsp-riesz-fischer），所以$P_N \to f$对某个$f \in L^2(\mathbb{T})$成立。固定$m$并取$N \ge |m|$，有$\langle e_m, P_N \rangle = c_m$，且$|\langle e_m, f - P_N \rangle| \le \lVert f - P_N \rVert_2 \to 0$。所以$\hat f(m) = c_m$。唯一性见@thm:ltwo-parseval-fejer的第3部分。

映射$f \mapsto \hat f$是线性的。它由@thm:ltwo-parseval-fejer保持范数，由@prop:ltwo-polarized保持内积，并由第一部分知它是满射。所以它是酉算子。
:::

::: lean thm:ltwo-riesz-fischer
:::

这是**圆上的瑞斯-菲舍尔定理**[@riesz1907a; @fischer1907]。@thm:lsp-riesz-fischer的名称由此而来：$L^2$的完备性是产生$f$的关键步骤。借助@thm:hilb-parseval，它说明$L^2(\mathbb{T})$和$\ell^2(\mathbb{Z})$是同一个希尔伯特空间的两种形式。在一个空间中的计算可以在另一个空间中完成，正如@fig:ltwo-isometry所示。

::: figure fig:ltwo-isometry {fig=n8-ltwo-isometry width=0.95}
(a) $L^2(\mathbb{T})$中的方波$f$，能量为$\lVert f \rVert_2^2 = 1$。(b) 它在$\ell^2(\mathbb{Z})$中的序列$|\hat f(n)|$，对应$|n| \le 15$，奇数$n$时为$|\hat f(n)| = \frac{2}{\pi |n|}$。这些数的平方之和为$1$。这些数本身的和发散。
:::

方波展示了本章定理补充了什么。它的系数$\frac{2}{\pi i n}$在$n$为奇数时满足$\sum |\hat f(n)| = \infty$，所以@thm:fser-absolute-convergence不适用。它们平方可和，由@eq:ltwo-slope得$\sum |\hat f(n)|^2 = 1$。所以级数在$L^2(\mathbb{T})$中收敛于方波，误差为$\lVert f - S_N f \rVert_2$，见@fig:ltwo-fejer。逐点收敛需要第二章。

等距变换也能用来求和级数。函数$f(\theta) = \theta^2$在$(-\pi, \pi)$上，在$\mathbb{T}$上连续且分段$C^1$。它在$(-\pi, \pi)$上的斜率$f'(\theta) = 2\theta$的系数在$n \ne 0$时为$2 (-1)^n i / n$（@ex:fser-jumps）。由@prop:fser-derivative，对$n \ne 0$有$\hat f(n) = 2 (-1)^n / n^2$，无需分部积分，并且$\hat f(0) = \frac{\pi^2}{3}$。

::: corollary cor:ltwo-zeta-four (四次方的和)
$$ \zeta(4) = \sum_{n \ge 1} \frac{1}{n^4} = \frac{\pi^4}{90} \approx 1.0823232 . $$
:::

::: proof
用这些系数，对$\theta^2$的@eq:ltwo-parseval就是@exr:hilb-basel-four的计算：$\frac{\pi^4}{5} = \frac{\pi^4}{9} + 8 \zeta(4)$。
:::

::: lean cor:ltwo-zeta-four
:::

第3.7节一次求出所有值$\zeta(2k)$。

::: check chk:ltwo-riesz-fischer
1. 是否存在$f \in L^2(\mathbb{T})$，使它对每个$n$都有$\hat f(n) = 1$？
2. 证明存在$f \in L^2(\mathbb{T})$，使$\hat f(n) = \frac{1}{|n|}$在$n \ne 0$和$\hat f(0) = 0$时成立，并且它是实值偶函数。
3. 为什么@thm:ltwo-riesz-fischer的证明需要$L^2(\mathbb{T})$的完备性？
:::
