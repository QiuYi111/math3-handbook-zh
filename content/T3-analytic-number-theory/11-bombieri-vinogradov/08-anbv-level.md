---
title: 分布水平
---

误差之和在多大范围内仍保持较小？

## 指数的一个名称

::: definition def:anbv-level (分布水平)
设 $0 < \theta \le 1$。若对所有 $\varepsilon > 0$、所有 $A > 0$ 和所有 $x \ge 3$ 都有上述估计成立，则说素数具有**分布水平** $\theta$。
$$ \sum_{q \le x^{\theta - \varepsilon}} \ \max_{\gcd(a, q) = 1} \Big| \pi(x; q, a) - \frac{\operatorname{li}(x)}{\varphi(q)} \Big| = O_{A, \varepsilon}\Big( \frac{x}{(\log x)^A} \Big) . $$ {#eq:anbv-level}
:::

如果素数具有水平 $\theta$，那么它们也具有任一更小的水平。用这些术语说，Bombieri-Vinogradov定理表明*素数具有水平 $\frac12$*，这由 @cor:anbv-pi-form 可知：对每个 $B$，当 $x$ 足够大时有 $x^{1/2 - \varepsilon} \le \sqrt x \, (\log x)^{-B}$。由 @eq:anbv-under-grh 可知，广义黎曼假设并不能给出更好的水平。

::: pitfall pit:anbv-level-definitions
有些作者省略 $\varepsilon$，只要求对 $q \le x^\theta$ 求和。此时定理是说，每个 $\theta < \frac12$ 都是一个水平。
:::

## 猜想

如果误差是随机的，大小为 $\sqrt{x / q}$，那么它们在 $q \le Q$ 上的累加和约为 $\sqrt{xQ}$。对所有不超过 $x$ 除以对数幂次的 $Q$ 来说，这个值都小于 $x$。因此我们可以期望超过 $\frac12$。**Elliott-Halberstam 猜想**是说*素数具有水平 1* [@elliotthalberstam1970]。换句话说，对每个固定的 $\theta < 1$，在 $q \le x^\theta$ 上的和为 $O_{A, \theta}(x (\log x)^{-A})$。

能否把 $x^{1 - \varepsilon}$ 换成 $x (\log x)^{-B}$？随机模型允许这么做，但答案是否定的。Friedlander 和 Granville 取一个整数 $a$，把误差 $|\psi(x; q, a) - \frac{x}{\varphi(q)}|$ 对与 $a$ 互素的 $q \le x (\log x)^{-B}$ 求和。对每个固定的 $B > 0$，都存在任意大的 $x$ 和 $a$，使得这个和至少是一个正常数乘以 $x$ [@friedlandergranville1989]。在这样的范围内，一个同余类只有少数几个素数，数量是 $\log x$ 的某个幂。对每个固定的 $\theta < 1$，该猜想仍未解决。

## 超过平方根的模数

尚无人证明比 $\frac12$ 更大的水平。但如果只要求比所有同余类的最大绝对值小，则对超过 $\sqrt x$ 的模数也有结果。@fig:anbv-levels 给出了其中两个。我们只陈述这些结果，不加证明。

::: figure fig:anbv-levels {fig=t3-anbv-levels width=0.95}
关于 $Q = x^\theta$ 的指数 $\theta$。到 $\frac12$：Bombieri-Vinogradov定理。到 $\frac12 + \frac{1}{584}$：光滑模数及张所需的同余类。到 $\frac47$：一个固定同余类和特殊权重。到 1：Elliott-Halberstam 猜想。下面的线放大了 $\frac12$ 附近的部分。
:::

Bombieri、Friedlander 和 Iwaniec 固定一个整数 $a \ne 0$。他们研究在 $\gcd(a, q) = 1$ 条件下、对 $q \le Q$ 的 $\lambda(q) \big( \psi(x; q, a) - \frac{x}{\varphi(q)} \big)$ 之和，其中权重 $\lambda(q)$ 具有特殊形式。对能很好分解的权重，他们达到 $Q = x^{4/7 - \varepsilon}$。对常数权重 $\lambda(q) = 1$，误差可能相互抵消，他们达到 $Q = x (\log x)^{-B}$，其中 $B$ 依赖于 $A$。这给 Titchmarsh 问题带来了第二个主项，并使误差比 $x$ 小任意 $\log x$ 的幂次因子 [@bfi1986]。

## 素数之间的短间隔

为什么水平是否大于 $\frac12$ 很重要？Goldston、Pintz 和 Yıldırım 找到一种针对素数对的筛法，其中水平起决定性作用 [@goldston2009]：

- 如果素数具有水平 $\theta > \frac12$，那么存在常数 $H(\theta)$，使得有无穷多对素数之差不超过 $H(\theta)$；
- 在 Elliott-Halberstam 猜想下，有无穷多对素数之差不超过16；
- 不加假设时，$\liminf \frac{p_{n + 1} - p_n}{\log p_n} = 0$，其中 $p_n$ 是第 $n$ 个素数。

本章的定理正处于第一条的临界处。张越过了这条界线。他对不超过 $x^{1/2 + 1/584}$ 的模数证明了形如 @eq:anbv-level 的和。他的和只包含所有素因子都小于 $x$ 的某个固定幂的无平方因子数 $q$，以及筛法所需的同余类。他由此得出：有无穷多对素数之差小于 $7 \cdot 10^7$ [@zhang2014]。

Maynard 改变了筛法的权重，于是只要水平 $\theta > 0$ 即可。利用 Bombieri-Vinogradov 定理，他证明了有无穷多对素数之差不超过600。在 Elliott-Halberstam 猜想下，他的上界是 12 [@maynard2015]。

::: check chk:anbv-level
1. 假设素数具有水平 $\theta$。利用 @def:anbv-level 证明：对每个 $0 < \theta' < \theta$，它们也具有水平 $\theta'$。
2. 为什么 @thm:anbv-bdh 不能证明水平 1？
3. 对 $Q = x^{0.99}$ 有什么猜想，对 $Q = x (\log x)^{-10}$ 已知什么？
:::
