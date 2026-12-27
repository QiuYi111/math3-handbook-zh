---
title: 练习
---

::: exercise exr:kpm-three-points {level=1}
设$T(x) = x + 1$在$\mathbb{Z}/3$上，权重相等，且$f = 1_{\{0\}}$。求$\sigma_f$。
:::

::: exercise exr:kpm-mass {level=1}
证明$\sigma_f$的总质量是$\lVert f \rVert^2$，且$\sigma_f = 0$仅在$f = 0$时成立。
:::

::: exercise exr:kpm-half {level=1}
求$\delta_{1/2}$及$\frac12(\delta_0 + \delta_{1/2})$的傅里叶系数。
:::

::: exercise exr:kpm-geometric {level=1}
哪个在$\mathbb{T}$上的测度具有系数$2^{-\lvert n \rvert}$？求它密度的最小值和最大值。
:::

::: exercise exr:kpm-two-functions {level=2}
设$U$是幺正的。证明对所有$f, g$有$\sigma_{f+g} + \sigma_{f-g} = 2\sigma_f + 2\sigma_g$。证明若$Z(f) \perp Z(g)$则$\sigma_{f+g} = \sigma_f + \sigma_g$，并找出使这不成立的$f \perp g$。
:::

::: exercise exr:kpm-shifted {level=2}
证明每个等距算子$U$都有$\sigma_{Uf} = \sigma_f$。求$\sigma_{f + Uf}$关于$\sigma_f$的密度。
:::

::: exercise exr:kpm-two-atoms {level=2}
设$\sigma = p\delta_a + q\delta_b$，其中$a \ne b$。用几何和证明@thm:kpm-wiener的第 2 部分对$\sigma$成立，并给出$N$处误差的界。
:::

::: exercise exr:kpm-two-rotations {level=2}
设$\alpha, \beta$为无理数。证明：在模零测集意义下，$\mathbb{T}$的旋转$\alpha$和$\beta$同构，当且仅当$\beta = \alpha$或$\beta = -\alpha$模$1$。
:::

::: exercise exr:kpm-morse-limit {level=2}
证明图埃-莫尔斯序列的相关$\gamma(n)$不趋于$0$。找出无穷多个$n$满足$\gamma(n) = 0$。
:::

::: exercise exr:kpm-riemann-lebesgue {level=3}
1. 设$\sigma$在$L^1(\mathbb{T})$上具有密度。证明$\hat\sigma(n) \to 0$。
2. 设$T$在标准空间上可逆，且设$f$对$U$上的$L^2_0(\mu)$具有最大谱型。证明若$\sigma_f$有密度，则$T$是混合的。
:::

::: exercise exr:kpm-multiplicative {level=3}
设$W : L^2(\nu) \to L^2(\mu)$是两个标准空间上两个系统的谱同构。假设$W$和$W^{-1}$把有界函数映为有界函数，且对$g, h$的有界函数有$W(gh) = Wg \cdot Wh$。证明这两个系统模零测集同构。
:::

::: exercise exr:kpm-odometer {level=3}
证明以$2$为底的里程计（@def:uqe-odometer）具有离散谱，且其特征值是阶为$2^k$的单位根，其中$k \ge 0$。
:::

::: exercise exr:kpm-factor {level=3}
证明具有离散谱的遍历系统的每个因子都有离散谱。使用投影$P_a$。
:::

::: exercise exr:kpm-splitting {level=3}
证明 @prop:kpm-splitting。
:::

::: exercise exr:kpm-wiener-wintner {level=4 source=wienerwintner1938}
设$n_j = 3^j$，并设$a_1, a_2, \dots$是$[-1, 1]$中的数。设$\sigma_J$是密度为$\prod_{j \le J} (1 + a_j \cos 2\pi n_j x)$的测度。

1. 证明$\sigma_J$弱收敛于概率测度$\sigma$，并求出它的系数。
2. 设 $a_j \to 0$。证明 $\hat\sigma(n) \to 0$，所以 $\sigma$没有原子。
3. 设 $\sum a_j^2 = \infty$。证明 $\sigma \perp m$。
4. 找出一个酉算子 $U$，使得对所有向量 $\langle U^n\varphi, \psi \rangle \to 0$ 和 $\varphi$，有 $\psi$，且对每个 $\sigma_\varphi \perp m$ 满足 $\varphi$。
:::

::: exercise exr:kpm-every-group {level=4 source=halmosvonneumann1942}
设$\Lambda$是$\mathbb{S}^1$的可数子群。证明$\Lambda$是某个具有离散谱的遍历系统的特征值群。
:::

::: exercise exr:kpm-rudin-shapiro {level=2 compute=true source=rudin1959}
若$k$以$2$为底表示时，单词$11$出现偶数次，则令$r_k = 1$；否则令$r_k = -1$。计算$N = 2^{14}$在$2N$个点上的周期图，并与图埃-莫尔斯序列的周期图比较。证明对每个 2 的幂$N$都有$I_N \le 2$。
:::

::: exercise exr:kpm-lean {level=2 lean=true}
设$U$是复内积空间$H$上的线性等距映射，且满足$f \in H$和$a(n) = \langle U^n f, f \rangle$对$n \in \mathbb{Z}$成立。在Lean中证明：对每个有限整数集合及所有$c_i \in \mathbb{C}$，$\sum_{i,j} c_i \overline{c_j} \, a(i - j)$是范数的平方。
:::

## 讨论

一位朋友说：“一个系统的谱就是它的特征值列表。”本章中哪些系统符合这一说法？对于其他系统，失去了什么？
