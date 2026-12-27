---
title: 高斯的问题
---

高斯问了另一个问题：如果$x$按均匀分布随机选取，那么在某一固定时刻$n$，$G^n x$服从什么分布？当$n$很大时，它应接近$\mu$。对所有$t$，$m\{ x : G^n x < t \}$与$\log_2(1 + t)$之间的最大差为：

| $n$ | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ |
| --- | --- | --- | --- | --- | --- | --- |
| 最大误差 | 0.0861 | 0.0305 | 0.0087 | 0.0027 | 0.0008 | 0.0002 |

每个误差大约是前一个的$0.3$倍。

## 含常数函数的算子

由@prop:mps-transfer可知，若$x$的分布密度为$g$，则$G^n x$的分布密度为$\mathcal{L}^n g$。设$\mu$的密度为$\rho$。我们考虑$f = \frac{g}{\rho}$，即关于$\mu$的密度，其极限应为常数$1$。因此我们使用归一化算子$Pf = \frac{1}{\rho} \mathcal{L}(\rho f)$。$x$的原像为$\frac{1}{k + x}$，由此得
$$ Pf(x) = \sum_{k=1}^\infty \pi_k(x) \, f\Big( \frac{1}{k + x} \Big) , \qquad \pi_k(x) = \frac{1 + x}{(k + x)(k + 1 + x)} . $$ {#eq:gkm-operator}
权重为正数，且
$$ \pi_1 + \dots + \pi_k = \frac{k}{k + 1 + x} . $$ {#eq:gkm-weights}
这可由归纳法得到。因此所有权重之和为$1$，而$Pf(x)$是$f$值的平均。所以$P$应使$f$更平缓，我们用导数来衡量这一点。设$C^1$为$[0, 1]$上具有连续导数的函数空间，$\lVert f \rVert_\infty$为$\lvert f \rvert$的最大值。

::: lemma lem:gkm-contraction (这个算子使函数更平坦。)
若$f \in C^1$，则$Pf \in C^1$，且
$$ \lVert (Pf)' \rVert_\infty \le \theta \, \lVert f' \rVert_\infty , \qquad \theta = 2 \zeta(3) - \zeta(2) = 0.7592 , $$ {#eq:gkm-contraction}
其中 $\zeta(s) = \sum_{k \ge 1} k^{-s}$。
:::

::: proof
*导数。* 写出$f_k = f(\frac{1}{k + x})$。在@eq:gkm-operator中，项$k$的导数是$\pi_k' f_k - \pi_k \frac{f'(1/(k + x))}{(k + x)^2}$。我们有$0 < \pi_k \le \frac{2}{k^2}$和$\lvert \pi_k' \rvert \le \frac{5}{k^2}$。因此这些导数被常数倍的$k^{-2}$所界住。由@cor:fs-termwise可知，可以在求和号下逐项求导，且结果是连续的。

第一部分。设 $s_k = \pi_1 + \dots + \pi_k$。由 @eq:gkm-weights $s_k' = - \frac{k}{(k + 1 + x)^2}$，且其趋于 $0$。分部求和得 $\sum_k \pi_k' f_k = \sum_k s_k' (f_k - f_{k+1})$。点 $\frac{1}{k + x}$ 和 $\frac{1}{k + 1 + x}$ 之间的距离为 $\frac{1}{(k + x)(k + 1 + x)}$。所以
$$ \Big\lvert \sum_k \pi_k' f_k \Big\rvert \le \lVert f' \rVert_\infty \sum_k \frac{k}{(k + x)(k + 1 + x)^3} . $$
*第二部分*至多为$\lVert f' \rVert_\infty \sum_k \pi_k (k + x)^{-2}$。我们再用一次分部求和，取$(k + x)^{-2} - (k + 1 + x)^{-2} = \frac{2k + 1 + 2x}{(k + x)^2 (k + 1 + x)^2}$：
$$ \sum_k \frac{\pi_k}{(k + x)^2} = \sum_k \frac{k \, (2k + 1 + 2x)}{(k + x)^2 (k + 1 + x)^3} . $$
*最大值。* 第一个求和式的每一项关于$x$递减。第二个求和式的每一项也递减，因为$\frac{2k + 1 + 2x}{k + x} = 2 + \frac{1}{k + x}$递减。因此两个求和式都在$x = 0$处取得最大值，此时$\pi_k = \frac{1}{k(k + 1)}$。它们分别是
$$ \sum_k \frac{1}{(k + 1)^3} = \zeta(3) - 1 \qquad \text{and} \qquad \sum_k \frac{1}{k^3 (k + 1)} = \sum_k \Big( \frac{1}{k^3} - \frac{1}{k^2} + \frac{1}{k(k + 1)} \Big) = \zeta(3) - \zeta(2) + 1 . $$
合在一起得到$\theta$。
:::

::: theorem thm:gkm-kuzmin (Gauss-Kuzmin 定理)
设$\nu$是定义在$[0, 1)$上的概率测度，其关于$\mu$的密度为$f_0 \in C^1$。对任意$n \ge 0$及所有Borel集$E$，有
$$ \lvert \nu(G^{-n}E) - \mu(E) \rvert \le \theta^n \, \lVert f_0' \rVert_\infty \, \mu(E) . $$ {#eq:gkm-kuzmin}
对于勒贝格测度，这就是
$$ \lvert m(G^{-n}E) - \mu(E) \rvert \le \theta^n \log 2 \cdot \mu(E) . $$ {#eq:gkm-kuzmin-m}
:::

::: proof
$\nu$在$G^n$下的像关于$\mu$的密度为$f_n = P^n f_0$。因此$\int f_n \, d\mu = 1$。函数$f_n$是连续的，所以对某个$z$有$f_n(z) = 1$。由@lem:gkm-contraction及中值定理，对每个$x$有$\lvert f_n(x) - 1 \rvert \le \lVert f_n' \rVert_\infty \le \theta^n \lVert f_0' \rVert_\infty$。将此式在$E$上关于$\mu$积分。当$\nu = m$时，有$f_0(x) = (1 + x) \log 2$和$f_0' = \log 2$。
:::

**高斯-库兹明定理**给出了数字的极限分布。取$E = I(k)$时，$a_{n+1} = k$的概率与$c_k$相差至多$\theta^n c_k \log 2$。对于集中在$[0; 1, 1, 1, \dots]$的点质量，该结论不成立，而$G$使它保持不变。

真因子小于 $\theta$。威斯廷于1974年证明误差的行为类似于 $(-\lambda)^n$ 乘以一个固定函数，其中包含 $\lambda = 0.3036630028\dots$ [@wirsing1974]。我们不证明这一点（@fig:gkm-kuzmin）。

::: figure fig:gkm-kuzmin {fig=n16-gkm-kuzmin width=0.75}
$m\{ G^n x < t \}$相对于$\log_2(1 + t)$在$n \le 8$上的最大误差，采用对数刻度。实线的斜率为威斯廷常数，虚线为$\theta^n \log 2$的界@eq:gkm-kuzmin-m。
:::

## 这个映射是混合的

::: corollary cor:gkm-mixing (混合)
系统$([0, 1), \mu, G)$是混合的。
:::

::: proof
设$I = I(w)$为秩为$r$的区间，并设$\nu(E) = \frac{\mu(I \cap E)}{\mu(I)}$。$\nu$在$G^r$下的像$\nu'$关于$\mu$的密度为$\frac{\rho(\psi_w(t)) \, \lvert \psi_w'(t) \rvert}{\mu(I) \, \rho(t)}$。这个函数属于$C^1$。因此由@thm:gkm-kuzmin可得，对每个Borel集$B$有$\nu'(G^{-n}B) \to \mu(B)$，即当$n \to \infty$时$\mu(I \cap G^{-(r + n)}B) \to \mu(I) \, \mu(B)$。所有秩的区间（与$\emptyset$相比，且忽略零测集）构成一个π-系统，它生成Borel集（@eq:gkm-open）。由@lem:wmx-pi-dense可知，函数$1_I$在$L^2(\mu)$中的张成是稠密的，再由@prop:wmx-dense-family可知$G$是混合的。
:::

::: check chk:gkm-kuzmin
1. 计算$Pf$在$f(x) = \frac{1}{1 + x}$于$x = 0$处的值，并用$\zeta(2)$表示它。
2. 经过多少步后，@eq:gkm-kuzmin-m能保证误差低于$10^{-3}$？与表格对比。
:::
