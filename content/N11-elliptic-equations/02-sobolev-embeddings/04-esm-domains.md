---
title: 区域上的嵌入
---

在区域 $U$ 上，不等式 $\lVert u \rVert_{L^q} \le C \lVert \nabla u \rVert_{L^p}$ 不成立，因为 $u = 1$ 的梯度是 $0$。如果把右边的范数换成 $W^{1,p}(U)$ 的完整范数，那么只要每个 $u \in W^{1,p}(U)$ 都能延拓到 $\mathbb{R}^n$，不等式就成立。对于利普希茨区域，这是 @thm:esb-extension。对于 $W_0^{1,p}(U)$，边界不需要任何条件：用 $0$ 延拓即可。

## 嵌入定理

在 $\frac1q$ 的尺度上，每阶导数相当于 $\frac1n$。所以在 $L^p$ 中，$k$ 阶导数应当给出 $\frac1q = \frac1p - \frac kn$，只要这个数是正的。当它是负的时，我们预期得到连续性，以及尚未用完的导数。

::: theorem thm:esm-embedding (嵌入定理)
设 $k \ge 1$ 为整数，$1 \le p < \infty$，并设 $U \subset \mathbb{R}^n$ 是利普希茨区域。

1. 如果 $kp < n$，则 $W^{k,p}(U) \subset L^q(U)$ 对于 $1 \le q \le \frac{np}{n - kp}$。
2. 如果 $kp = n$，则 $W^{k,p}(U) \subset L^q(U)$ 对于 $1 \le q < \infty$。
3. 如果$kp > n$，设$m \ge 0$是满足$m < k - \frac np$的最大整数。那么$W^{k,p}(U) \subset C^{m,\gamma}(\bar U)$，其中当$\frac np$不是整数时$\gamma = k - \frac np - m$，而当$\frac np$是整数时，对每个$\gamma \in (0, 1)$都成立。

每种情形下，$u$ 在较大空间中的范数至多为 $C \lVert u \rVert_{W^{k,p}(U)}$，其中 $C$ 只依赖于 $U$、$k$、$p$，以及 $q$ 或 $\gamma$。对于 $W_0^{k,p}(U)$，在每个有界开集 $U$ 上，同样成立。
:::

::: proof
计划：对于 $k = 1$，先延拓，再使用 $\mathbb{R}^n$ 上的定理。对于 $k > 1$，对 $u$ 的导数使用 $k = 1$ 的情形，并逐次降低一阶。“有界”在下文中指：被 $C \lVert u \rVert_{W^{k,p}(U)}$ 所界。由于 $|U| < \infty$，$L^q(U)$ 中的函数对所有 $s < q$ 都属于 $L^s(U)$，并且范数有界。

*情形 $k = 1$。* 对于 $p < n$，@thm:esm-sobolev 给出 $Eu$ 在 $L^{p^*}(\mathbb{R}^n)$ 中的界，从而 $u$ 在 $L^{p^*}(U)$ 中有界。对于 $p > n$，@thm:esm-morrey 给出 $Eu$ 在 $C^{0,\gamma}$ 中的界，并给出 $\gamma = 1 - \frac np$。此处 $m = 0$。对于 $p = n \ge 2$ 和 $q < \infty$，选取 $s < n$ 使其充分接近 $n$，使得 $s^* = \frac{ns}{n-s} \ge q$。于是 $u \in W^{1,n}(U) \subset W^{1,s}(U) \subset L^{s^*}(U) \subset L^q(U)$。对于 $p = n = 1$，不等式 @eq:esm-lines 可以在 $W^{1,1}(\mathbb{R})$ 中取极限，由此得出 $\sup |Eu| \le \frac12 \lVert (Eu)' \rVert_{L^1}$。

*再降一阶。* 设 $k \ge 2$，$p < n$ 和 $u \in W^{k,p}(U)$。对于 $|\alpha| \le k - 1$，函数 $\partial^\alpha u$ 属于 $W^{1,p}(U)$，因此也属于 $L^{p^*}(U)$。于是
$$ W^{k,p}(U) \subset W^{k-1,p^*}(U) , \qquad \frac{1}{p^*} = \frac1p - \frac1n , $$ {#eq:esm-step}
并且范数有界。经过 $l$ 步后，指数为 $q_l$，其中 $\frac{1}{q_l} = \frac1p - \frac ln$；如果 $l \le k - 1$ 且 $lp < n$，则最多可以走 $l$ 步。

*第一部分。* 这里 $k - 1$ 步得到 $W^{1,q}(U)$，其中 $\frac1q = \frac1p - \frac{k-1}{n} > \frac1n$。情形 $k = 1$ 给出倒数为 $\frac1p - \frac kn$ 的指数。

*第二部分。* 如果 $kp = n$ 且 $k \ge 2$，则 $k - 1$ 步得到 $W^{1,n}(U)$，这正是上面的情形 $p = n$。

*第三部分，$\frac np$ 不是整数。* 设 $l$ 为小于 $\frac np$ 的最大整数。则 $l \le k - 1$ 且 $lp < n$。经过 $l$ 步后，$u \in W^{k-l,q}(U)$，其中 $\frac1q = \frac1p - \frac ln < \frac1n$，因此 $q > n$。此处 $m = k - 1 - l$。对于 $|\alpha| \le m$，导数 $\partial^\alpha u$ 属于 $W^{1,q}(U)$。由情形 $k = 1$ 可知，它属于 $C^{0,\gamma}(\bar U)$，且 $\gamma = 1 - \frac nq = 1 - \frac np + l = k - \frac np - m$。

*第三部分，$\frac np$ 是整数。* 现在 $l = \frac np - 1$ 步得到 $W^{k-l,n}(U)$，且 $k - l \ge 2$。由情形 $p = n$ 可知，所有满足 $|\alpha| \le k - l - 1$ 的 $\partial^\alpha u$ 都属于 $L^s(U)$，对任意 $s < \infty$ 成立。因此 $u \in W^{k-l-1,s}(U)$。这里 $m = k - 1 - \frac np = k - l - 2$。对于 $|\alpha| \le m$ 和 $s > n$，得到 $\partial^\alpha u \in C^{0,\gamma}(\bar U)$，其中 $\gamma = 1 - \frac ns$，并且 $s$ 可以任意大。

*弱导数是连续的。* 在第3部分中，弱导数$\partial^\alpha u$、$|\alpha| \le m$是连续的。在每个$V \Subset U$上，光滑化函数$u * \rho_\varepsilon$具有导数$(\partial^\alpha u) * \rho_\varepsilon$（@lem:esb-mollify），且这些导数在$V$上一致收敛。所以$u \in C^m(U)$，其经典导数是$\partial^\alpha u$。

*零边界值。* 设 $U$ 为任意有界开集，设 $B$ 为包含 $\bar U$ 的球，并设 $u \in W_0^{k,p}(U)$。在 $U$ 上的检验函数也就是在 $B$ 上的检验函数，且范数相同。因此，$u$ 用 $0$ 延拓后属于 $W^{k,p}(B)$，且范数相同。球是利普希茨区域，因此对 $B$ 的结论可推出对 $U$ 的结论。
:::

| 情形 | $k = 1$ 的空间 | 在 $\mathbb{R}^3$ 中 | 是否最优？ |
| --- | --- | --- | --- |
| $kp < n$ | $L^{p^*}$ | $H^1 \subset L^6$, $W^{2,1} \subset L^3$ | 是的，由 @ex:esm-power-sharp得出 |
| $kp = n$ | $L^q$ 对所有 $q < \infty$ | $W^{1,3} \subset L^q$, $W^{3,1} \subset L^q$ | 不，见 @sec:esm-limit |
| $kp > n$ | $C^{0, 1 - n/p}$ | $H^2 \subset C^{0,1/2}$, $H^3 \subset C^{1,1/2}$ | 是的，由 @ex:esm-morrey-sharp得出 |

中间一行中，$p = 1$、$k = n$ 的情形是特殊的。在 $\mathbb{R}^n$ 上取检验函数 $u$。在 $x$ 处，它等于 $\partial_1 \cdots \partial_n u$ 在满足 $y_i < x_i$ 对所有 $i$ 成立的点 $y$ 上的积分。所以 $W^{n,1}(\mathbb{R}^n)$ 中的函数是有界的。

这一幅图就包含整个定理。每个空间 $W^{k,p}$ 对应于一个以 $\frac1p$ 和 $k$ 为坐标的点，如 @fig:esm-map 所示。一步 @eq:esm-step 将点向下移动 $1$，向左移动 $\frac1n$，方向平行于直线 $k = \frac np$。数 $k - \frac np$ 保持不变。它是 $r$ 在 $u(rx)$ 的 $k$ 阶导数范数中的指数。

::: figure fig:esm-map {fig=n11-esm-map width=0.75}
$W^{k,p}$ 在 $\mathbb{R}^3$ 上对应于点 $(\frac1p, k)$。直线 $k = \frac3p$ 上的是极限情形。直线下方是到 $L^q$ 的嵌入，上方是到连续函数空间的嵌入。箭头表示减少一阶导数的步骤：$H^1 \to L^6$ 和 $H^3 \to W^{2,6}$。
:::

::: example ex:esm-h2-space (空间中的两个导数)
设 $n = 3$，$k = 2$ 和 $p = 2$。则 $\frac np = \frac32$ 不是整数，$m = 0$，且 $\gamma = 2 - \frac32 = \frac12$。所以 $H^2(U)$ 中的函数是指数为 $\frac12$ 的霍尔德连续函数。证明借助 $W^{1,6}$，因为 $2^* = 6 > 3$。函数 $|x|^b$ 在 $b > \frac12$ 时属于 $H^2(B_1)$，所以 $\frac12$ 不能改进。傅里叶变换在 $\mathbb{R}^n$ 上给出了其中一部分结论：由 @thm:tdis-sobolev-embedding 可知，$H^k(\mathbb{R}^n)$ 中的函数在 $k > \frac n2 + m$ 时属于 $C^m$ 类。但它不能用于区域，也不能用于 $p \ne 2$。
:::

::: pitfall pit:esm-domain (边界很重要)
对于尖点，定理不成立。在 $\{0 < x < 1, \ 0 < y < x^5\}$ 上，函数 $x^{-3/2}$ 属于 $H^1$（依据 @ex:esb-cusp），但不属于 $L^4$，尽管 $p = n = 2$。对于 $W_0^{k,p}(U)$，形状无关紧要，但“有界”这个词要紧。在无界区域 $U$ 上，指数 $q < p$ 可能会丢失。
:::

::: check chk:esm-domains
设$U \subset \mathbb{R}^4$为利普希茨域。$H^1(U)$包含于$L^q(U)$中，$H^2(U)$位于其中，该定理关于$H^3(U)$说了什么？
:::
