---
title: 练习
---

::: exercise exr:anls-fractions {level=1}
设$Q \ge 3$。在圆上找出所有分母不超过$Q$的分数，使其中一对分数之间的距离最小，为$\frac1{Q(Q - 1)}$。从0到它相邻分数的距离是多少？
:::

::: exercise exr:anls-lower {level=1}
1. 证明@eq:anls-ls中的最佳常数$\Delta$满足$\Delta \ge N$和$\Delta \ge R$。
2. 设 $0 < \delta \le \frac12$。对每一个 $N$，找出距离至少为 $\delta$ 和 $\Delta > \frac1\delta - 1$ 的点。
:::

::: exercise exr:anls-two-rows {level=1}
求最小的$\Delta$，使不等式$|a_1 + a_2|^2 + |a_2 + a_3|^2 \le \Delta (|a_1|^2 + |a_2|^2 + |a_3|^2)$对所有复数$a_1, a_2, a_3$都成立。使用@lem:anls-duality。何时取等号？
:::

::: exercise exr:anls-hilbert-classical {level=1}
设$u_1, \dots, u_R$为复数且$U(x) = \sum_r u_r e(rx)$。计算$\int_0^1 (x - \frac12) \, |U(x)|^2 \, dx$，并证明$\big| \sum_{r \ne s} \frac{u_r \overline{u_s}}{r - s} \big| \le \pi \sum_r |u_r|^2$。
:::

::: exercise exr:anls-gallagher-best {level=2}
1. 证明@lem:anls-gallagher中的$\frac1\delta$和$\frac12$都不能换成更小的常数。
2. 如果$u$是长度为$\delta$的区间$I$的端点，证明会给出什么常数？
:::

::: exercise exr:anls-minus-one {level=2}
设$K$为正整数。对$RK$个点$\frac{\alpha_r + k}K$（其中$1 \le k \le K$）和频率为$Kn$的和应用@thm:anls-additive。推出@eq:anls-additive，其常数为$N + \frac1\delta - 1$。
:::

::: exercise exr:anls-square-plus-one {level=2}
证明：当$N \ge 2$时，在$n \le N$中有$O\big(\frac N{\log N}\big)$个正整数，使$n^2 + 1$为素数。将$L$与$\frac{r_2(n)}n$的和作比较。
:::

::: exercise exr:anls-two-p-plus-one {level=2}
证明：当$x \ge 2$时，在$p \le x$中有$O\big(\frac x{\log^2 x}\big)$个素数，使$2p + 1$为素数。换成$p + 6$后有什么变化？
:::

::: exercise exr:anls-k-classes {level=2}
设 $k \ge 1$，且在一个长度为 $N \ge 2$的区间内，该集合对每个素数 $p$模 $k$类缺失 $k < p \le \sqrt N$个。证明该集合有 $O_k\big(\frac N{\log^k N}\big)$个元素。
:::

::: exercise exr:anls-zeta-derivative {level=2}
证明：当$T \to \infty$时，$\int_0^T |\zeta'(\frac12 + it)|^2 \, dt \sim \frac T3 \log^3 T$成立。对误差求导时使用@thm:cif-estimates。
:::

::: exercise exr:anls-l-half {level=2}
设$p$为奇素数。证明$\sum_{\chi \ne \chi_0} |L(\frac12, \chi)|^2 = p \log p + O(p)$，其中$\chi$遍历模$p$的所有特征。
:::

::: exercise exr:anls-one-modulus {level=2}
证明对每一个$q \ge 1$，对所有模$q$的特征求和，
$$ \sum_{\chi \bmod q} \Big| \sum_{n = M + 1}^{M + N} a_n \chi(n) \Big|^2 \le \varphi(q) \Big( \frac Nq + 1 \Big) \sum_{n = M + 1}^{M + N} |a_n|^2 . $$
找出括号内与1相等的情形。
:::

::: exercise exr:anls-mean-nonresidue {level=3}
假设每个与$q$互素的类拥有$\frac1{\varphi(q)}$份额的素数，如第五章所证明。证明$n_p$在奇素数$p \le x$上的平均值趋近于$\sum_{k \ge 1} \frac{p_k}{2^k} = 3.6746\dots$。使用@thm:anls-brun-titchmarsh代替$n_p \le c \log x$和@lem:anls-exceptions以供后续使用。
:::

::: exercise exr:anls-large-values {level=3}
设 $|a_n| \le 1$ 对于 $n \le N$ 和 $V > 0$。设 $\mathcal R$ 为满足 $(q, \chi)$ 且 $q \le Q$ 的原始 $\chi$ 模 $q$ 的数对个数，并且 $\big| \sum_{n \le N} a_n \chi(n) \big| \ge V$。

1. 证明对每个整数 $k \ge 1$都成立 $\mathcal R \le \frac{(N^k + Q^2) N^k}{V^{2k}} (1 + k \log N)^{k^2 - 1}$。
2. 设$N^k = Q^2$且$V = N^\sigma$。用$Q$的几次幂来估计$\mathcal R$？
:::

::: exercise exr:anls-twin-constant {level=3}
设$C_2 = \prod_{p > 2} \big(1 - \frac1{(p - 1)^2}\big) = 0.6601\dots$。

1. 证明 $L \sim \frac{\log^2 Q}{4C_2}$ 在孪生素数筛法中对于 $Q \to \infty$ 成立。
2. 推导出，不超过$x$的孪生素数个数至多为$8 + o(1)$倍的$\frac{2C_2 x}{\log^2 x}$，即哈代与利特伍德所推测的数值。
:::

::: exercise exr:anls-linnik-note {level=4 source=linnik1941}
设$\mathcal Z$是$Z$个不超过$X$的正整数的集合。对$Y$个素数$p \le \sqrt X$，它至少遗漏模$p$的$f(p)$个剩余类，其中$0 < \tau \le \frac{f(p)}p < 1$。zbMATH（Zbl 0024.29302）对该札记的评论给出林尼克的界为$YZ \le 20\pi X \tau^{-2}$。

1. 由@thm:anls-sieve推导出$YZ \le 2X\tau^{-1}$。
2. 阅读笔记，并将其中的证明与第10.2至10.4节进行比较。第二个因子$\tau^{-1}$来自何处？
:::

::: exercise exr:anls-random-points {level=2 compute=true}
1. 证明$R$个等间距的点具有最佳常数$\Delta = R \lceil \frac NR \rceil$。
2. 计算$\Delta$在$R = 10, 20, 40$个随机点和$N = 20$处的平均值，并进行比较。
:::

::: exercise exr:anls-lean {level=2 lean=true}
陈述并用 Lean 证明@lem:anls-duality中的命题1蕴含命题2。
:::

## 谈一谈。

- 为什么这32个数$S(\frac aq)$不能都很大？用圆的图示来解释。
- 「大筛法对素数一无所知。」为什么它仍会涉及素数呢？
- 项目：用不超过50的质数按剩余类筛一个区间。对于哪些剩余类，留下来的数接近@alg:anls-sieve-bound给出的界？
