---
title: 练习
---

::: exercise exr:hwt-two-values {level=1}
设 $w = a$ 定义在 $[0, \frac12)$ 上，$w = b$ 定义在 $[\frac12, 1]$ 上，其中 $a, b > 0$。计算 @eq:hwt-ap 中区间 $[0, 1]$ 上两个平均值的乘积，先取 $p = 2$，再对所有 $p > 1$ 计算。
:::

::: exercise exr:hwt-dual {level=1}
从定义证明 $w \in A_p$ 蕴涵 $w^{1 - p'} \in A_{p'}$。$w^{1-p'}$ 的特征常数是多少？用 $w = |x|$、$p = 3$ 和区间 $[0, 1]$ 检验你的答案。
:::

::: exercise exr:hwt-constant {level=1}
证明对每个权重成立$[w]_{A_2} \ge 1$。说明$[w]_{A_2} = 1$当且仅当$w$几乎处处为常数。
:::

::: exercise exr:hwt-dilation {level=1}
设 $w \in A_p$，$r > 0$ 和 $W(x) = w(rx)$。求 $[W]_{A_p}$。
:::

::: exercise exr:hwt-power {level=2}
证明@prop:hwt-power。首先证明$|x|^{-b} \in A_1$对于$0 \le b < n$成立。
:::

::: exercise exr:hwt-nested {level=2}
设 $1 < p < q < \infty$。证明对每个权重 $w$，有 $[w]_{A_q} \le [w]_{A_p}$。因此 $A_p \subseteq A_q$。对于哪些 $q$，$|x|^{1/2}$位于 $A_q$ 中的直线上？
:::

::: exercise exr:hwt-doubling {level=2}
设 $w \in A_p$ 与 $1 \le p < \infty$。证明对每个立方体 $Q$ 和 $r \ge 1$，有 $w(rQ) \le r^{np} \, [w]_{A_p} \, w(Q)$。也证明 $w(\mathbb{R}^n) = \infty$。
:::

::: exercise exr:hwt-jump-general {level=2}
设 $w$ 是 @ex:hwt-jump 中的权重，其中 $t > 1$。求 $[w]_{A_1}$。证明对 $1 < p < \infty$，有 $2^{-p} \, t \le [w]_{A_p} \le t$。
:::

::: exercise exr:hwt-small-power {level=2}
设 $w \in A_p$，其中 $1 < p < \infty$，且设 $0 < s < 1$。证明 $w^s \in A_p$，其中 $[w^s]_{A_p} \le [w]_{A_p}^s$。
:::

::: exercise exr:hwt-log {level=3}
证明 @prop:hwt-log。
:::

::: exercise exr:hwt-necessary {level=3}
证明 @prop:hwt-necessary。使用长度相同的相邻区间 $I$ 和 $J$。
:::

::: exercise exr:hwt-riesz {level=3}
设 $w = |x|^a$ 是 $\mathbb{R}^n$ 上的权重，满足 $a = n(p - 1)$ 和 $1 < p < \infty$。证明：没有 Riesz 变换能满足：对所有具有紧支集的有界函数 $f$，$\lVert R_j f \rVert_{L^p(w)} \le C \lVert f \rVert_{L^p(w)}$ 都成立。
:::

::: exercise exr:hwt-fefferman-stein {level=3}
由 @cor:hwt-vector 推出 @thm:hlp-fefferman-stein。
:::

::: exercise exr:hwt-sharp-exponent {level=3}
假设对于所有$\lVert Mf \rVert_{L^p(w)} \le C \, [w]_{A_p}^s \, \lVert f \rVert_{L^p(w)}$和所有$w \in A_p$，有$f$成立。证明$s \ge \frac{1}{p-1}$。当$\delta > 0$较小时，取$w = |x|^{(1 - \delta)(p-1)}$和$f = |x|^{-1 + \delta} \, 1_{[0, 1]}$。
:::

::: exercise exr:hwt-rubio-de-francia {level=4 source=rubiodefrancia1984}
设$2 < p < \infty$和$s = (\frac p2)'$。设$\mathcal{T}$是作用于$L^p(\mathbb{R}^n)$上的算子集合，满足$|T(cf)| = |c| \, |Tf|$，且设$B > 0$。

1. 证明下列条件等价。
   对所有有限组$T_1, \dots, T_N \in \mathcal{T}$和$f_1, \dots, f_N \in L^p$：$\ \big\lVert (\sum_j |T_j f_j|^2)^{1/2} \big\rVert_p \le B \, \big\lVert (\sum_j |f_j|^2)^{1/2} \big\rVert_p$。
   对于$u \ge 0$中的每一个$L^s$，存在$U \ge 0$，使得$\lVert U \rVert_s \le \lVert u \rVert_s$且$\int |Tf|^2 \, u \, dx \le B^2 \int |f|^2 \, U \, dx$对所有$T \in \mathcal{T}$和$f \in L^p$成立。
2. 设这些命题成立。证明$L^s$中的每一个$u \ge 0$都有一个上界$W \ge u$，且对所有$T \in \mathcal{T}$和$f \in L^p$满足$\lVert W \rVert_s \le 2 \lVert u \rVert_s$和$\int |Tf|^2 \, W \, dx \le 2B^2 \int |f|^2 \, W \, dx$。这对$\mathcal{T} = \{H\}$在直线上意味着什么？
:::

::: exercise exr:hwt-a2-theorem {level=4 source=lerner2013}
1. 设$f \ge 0$有界且具有紧支集。找出一个稀疏的二进立方体族$\mathcal{S}$，其常数为$\frac12$，且满足$M_d f \le 2^{n+1} \mathcal{A}_{\mathcal{S}} f$。
2. 由@eq:hwt-domination推导出@eq:hwt-a2-theorem。
3. 证明对所有$w \in A_2$，界限$\lVert Hf \rVert_{L^2(w)} \le C \, [w]_{A_2}^s \, \lVert f \rVert_{L^2(w)}$需要$s \ge 1$。
:::

::: exercise exr:hwt-compute-hilbert {level=2 compute=true}
序列$x$的离散希尔伯特变换为$\frac1\pi \sum_{j \ne i} \frac{x_j}{i - j}$，$i \in \mathbb{Z}$。令$w_i = |i|^a$，其中$i \ne 0$和$w_0 = 1$。对于定义在$-N, \dots, N$上的序列，计算其在$\ell^2$上的范数下界，权重为$w$，针对$a = 0, \pm 0.5, 0.8, 0.9$和$N = 100, 200, 400$。将其与$\frac{1}{1 - a^2}$进行比较。为何$a = 0.9$的数值仍随$N$增长？
:::

::: exercise exr:hwt-lean {level=2 lean=true}
设 $w_1, \dots, w_n > 0$ 与 $n \ge 1$。在 Lean 中证明：$w_i$ 与 $\frac{1}{w_i}$ 的均值的乘积至少为 $1$，且当且仅当所有 $w_i$ 相等时取到 $1$。
:::

::: lean exr:hwt-lean
:::

## 谈谈它

- 兰兰向本解释为何条件$A_2$会将$w$的平均值与$\frac1w$的平均值进行比较。
- 讨论：本章哪些证明使用了反向霍尔德不等式，哪些仅使用了每个立方体中的条件$A_p$？
- 项目：将一年中每天的降雨量加上一个很小的常数，计算其特征值$p = 2$。在哪些天数区间内达到该特征值？
