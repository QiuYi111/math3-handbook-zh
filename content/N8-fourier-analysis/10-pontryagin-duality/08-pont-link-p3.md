---
title: 概率中的博赫纳定理
---

我们把第10.5节与P3的特征函数进行比较。

## 正定函数与概率分布 {#sec:pont-p3-link link=P3}

P3用特征函数$g(t) = \int e^{itx} \, d\mu(x)$（@def:chf-characteristic）研究随机变量$X$的概率分布$\mu$。用我们的术语，$\mu$是$\mathbb{R}$的对偶上的概率测度，其中特征写作$e^{itx}$。若$\nu$是$\frac{X}{2\pi}$的概率分布，则$g(t) = \int e^{2\pi i t \xi} \, d\nu(\xi)$。由@prop:pont-positive-measure可知$g$连续、正定，且$g(0) = 1$；P3用同样的方法证明了这一点。

P3也给出了逆命题（@prop:chf-bochner）。它@thm:pont-bochner对$n = 1$和$\varphi(0) = 1$成立，所以第10.5节的证明已将其证完。

@prop:chf-polya的三角形$\max(0, 1 - |t|)$是@ex:pont-positive的帐篷函数。它的测度在$\xi$中具有密度$\big( \frac{\sin \pi\xi}{\pi\xi} \big)^2$，令$x = 2\pi \xi$后成为P3中的密度$\frac{1 - \cos x}{\pi x^2}$。以概率测度$\rho$在$s > 0$上混合$\int \max\big( 0, 1 - \frac{|t|}{s} \big) \, d\rho(s)$，结果仍正定且连续，因此是特征函数。例如，$\int_0^\infty \max\big( 0, 1 - \frac{|t|}{s} \big) \, s e^{-s} \, ds = e^{-|t|}$再次说明$e^{-|t|}$是正定的。其分布是柯西分布。

::: check chk:pont-link-p3
1. 哪个作用在 $\mathbb{R}$ 上的有限测度能以 $\int e^{itx} \, d\mu(x)$ 的形式表示 $\cos t$，该随机变量是什么？
2. 为什么$\max(0, 1 - t^2)$不是某个分布的特征函数？请使用点$0, \frac12, 1$说明。
3. 验证上面的公式$e^{-|t|}$。
:::
