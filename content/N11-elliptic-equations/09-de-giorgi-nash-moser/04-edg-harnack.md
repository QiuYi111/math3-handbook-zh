---
title: 哈纳克不等式
---

对于调和函数 $u \ge 0$，N9 证明了紧集上的最大值与最小值之比有界（@thm:plp-harnack）。其证明用到了平均值性质。莫泽找到了只用检验函数的证明，因此对所有系数都适用。本节中右端项为 $0$，$\chi = \frac{n}{n - 2}$ 对 $n \ge 3$ 成立。对于 $n = 2$，设 $\chi > 1$ 为任意数，常数可能依赖于它。

## 一次处理所有幂

设 $u \ge \varepsilon > 0$。当我们将 @eq:edg-mean 中的负数 $p$ 也纳入考虑时，$m_p(u, B)$ 的平均值在所有 $p \ne 0$ 上都有意义。它们从 $\inf_B u$ 处的 $p = -\infty$ 增加到 $p = \infty$ 处的 $\sup_B u$。Harnack 不等式说明两个端点是可比较的。我们从一端走到另一端（@fig:edg-powers）。

::: figure fig:edg-powers {fig=n11-edg-powers width=0.85}
均值 $m_p(u, B)$ 关于 $p$ 的图，对应正函数取 $1$ 到 $16$ 的值时的情况。$p$ 的尺度经过压缩，使两端都看得见。箭头表示证明的路线：莫泽迭代从 $-p_0$ 到 $-\infty$、从 $p_0$ 向右，以及 @lem:ecz-exponential 架起的 $-p_0$ 与 $p_0$ 之间的桥。
:::

::: proposition prop:edg-moser (正函数的幂)
设 $u \in H^1(B_R)$，且 $u \ge \varepsilon$，其中 $\varepsilon > 0$。常数 $C$ 只依赖于 $n$、$a_0$ 和 $a_1$，以及在注明的地方依赖于 $p$ 和 $\bar p$。
1. 若$-\operatorname{div}(A \nabla u) \le 0$和$p > 1$，则$\sup_{B_{R/2}} u \le C \, m_p(u, B_R)$，其中$C$也依赖于$p$。
2. 如果$-\operatorname{div}(A \nabla u) \ge 0$和$p > 0$，那么$\sup_{B_{R/2}} u^{-p} \le \frac{C}{|B_R|} \int_{B_R} u^{-p} \, dx$。
3. 若$-\operatorname{div}(A \nabla u) \ge 0$和$0 < p < \bar p < \chi$，则$m_{\bar p}(u, B_{R/2}) \le C \, m_p(u, B_R)$，其中$C$也依赖于$p$和$\bar p$。
:::

::: proof
设 $R = 1$。

*功率的能量。* 设 $s \ne 0, 1$。在第1部分中设 $s > 1$，在第2、3部分中设 $s < 1$。检验函数为 $\eta^2 u^{s-1}$，其中 $\eta \in C_c^\infty(B_1)$，$0 \le \eta \le 1$。这是允许的，因为 $u$有下界，且在第1部分中，它在 $\eta$的支撑集上被 @thm:edg-bounded所控制。我们得到
$$ (s - 1) \int \eta^2 u^{s-2} A \nabla u \cdot \nabla u + 2 \int \eta \, u^{s-1} A \nabla u \cdot \nabla \eta \ \le 0 \ \text{ or } \ge 0 . $$
在两种情况下，$s - 1$的符号都是正确的，并且
$$ |s - 1| \, a_0 \int \eta^2 u^{s-2} |\nabla u|^2 \, dx \le 2 a_1 \int \eta \, u^{s-1} |\nabla u| |\nabla \eta| \, dx . $$
由柯西-施瓦茨不等式
$$ \int \eta^2 u^{s-2} |\nabla u|^2 \, dx \le \frac{4 a_1^2}{a_0^2 (s - 1)^2} \int u^s |\nabla \eta|^2 \, dx . $$ {#eq:edg-power}
由于$\nabla u^{s/2} = \frac s2 u^{s/2 - 1} \nabla u$，函数$\eta u^{s/2}$的能量至多为$C \big( 1 + \frac{s^2}{(s-1)^2} \big) \int u^s |\nabla \eta|^2$。

*一步。* 设 $\frac12 \le \rho < r \le 1$，在 $B_\rho$ 上设 $\eta = 1$，其支撑在 $B_r$ 中，且 $|\nabla \eta| \le \frac{C}{r - \rho}$。则使用指数为 $2\chi$ 的@lem:edg-volume可得
$$ \Big( \int_{B_\rho} u^{s\chi} \, dx \Big)^{1/\chi} \le \frac{C}{(r - \rho)^2} \Big( 1 + \frac{s^2}{(s - 1)^2} \Big) \int_{B_r} u^s \, dx . $$ {#eq:edg-moser-step}
幂 $s$ 已在更小的球内变成更大的幂 $s \chi$。

*第1部分和第2部分。* 在第1部分中设 $s_0 = p$，在第2部分中设 $s_0 = -p$，并设 $s_j = \chi^j s_0$。则 $\frac{s_j}{s_j - 1}$ 在第1部分中至多为 $\frac{p}{p-1}$，在第2部分中至多为 $1$。由 $r_j = \frac12 + 2^{-j-1}$ 和
$$ Y_j = \Big( \int_{B_{r_j}} u^{s_j} \, dx \Big)^{\chi^{-j}} \qquad \text{we have} \qquad Y_{j+1} \le \big( C 4^j \big)^{\chi^{-j}} Y_j . $$
$\chi^{-j}$ 与 $j \chi^{-j}$ 的和收敛，因此对所有 $j$ 有 $Y_j \le C Y_0 = C \int_{B_1} u^{s_0} \, dx$ 成立。设 $g = u^{s_0}$ 和 $T < \sup_{B_{1/2}} g$。集合 $\{ g > T \} \cap B_{1/2}$ 具有正测度 $\mu$，且 $Y_j \ge \mu^{\chi^{-j}} T \to T$。所以 $\sup_{B_{1/2}} g \le C Y_0$。

*第3部分。* 选择整数 $l \ge 1$，使得 $s_0 = \chi^{-l} \bar p \le p$。对于 $j < l$，幂 $s_j = \chi^j s_0$ 至多为 $\frac{\bar p}{\chi} < 1$。因此，进行 $l$ 步，每步半径在 $1$ 到 $\frac12$ 之间，就可从 $s_0$ 到达 $\bar p$，并且 $m_{s_0} \le m_p$。
:::

这就是**莫泽迭代**。第1部分取 $p = 2$ 可再次得到 @thm:edg-bounded 的界，但我们的证明用到了该定理，才能知道 $u$ 有界。

迭代无法从负幂过渡到正幂：在 $s = 0$ 处，幂是常数，不提供任何信息。但 @eq:edg-power 对 $s = 0$ 仍成立。它变成对数的估计：若 $u \ge \varepsilon$ 且 $-\operatorname{div}(A \nabla u) \ge 0$，则
$$ \int \eta^2 \, |\nabla \log u|^2 \, dx \le \frac{4 a_1^2}{a_0^2} \int |\nabla \eta|^2 \, dx . $$ {#eq:edg-log}
右边不包含$u$。

::: example ex:edg-log (对数)
设 $n \ge 3$，并设 $u = |x|^{2-n}$，它在 $0$ 外是调和的。这里 $w = \log u = -(n - 2) \log |x|$，且
$$ \int_{B_r} |\nabla w|^2 \, dx = (n - 2)^2 \int_{B_r} \frac{dx}{|x|^2} = (n - 2) \, n \omega_n \, r^{n-2} . $$
这是 @eq:edg-log 对 $B_r$ 上的 $\eta = 1$ 所允许的大小。函数 $w$ 无界，但它到常数的均方距离在所有球 $B_r$ 中都相同，因为 $w(rx)$ 与 $w(x)$ 只相差一个常数。有界函数 $u_\varepsilon = (|x|^2 + \varepsilon^2)^{(2-n)/2}$ 满足 $-\Delta u_\varepsilon = n (n - 2) \, \varepsilon^2 (|x|^2 + \varepsilon^2)^{-(n+2)/2} \ge 0$。对于 $\varepsilon \to 0$，它们在 $B_{1/2}$ 上的下确界保持有界，而 $m_p(u_\varepsilon, B_{1/2})$ 只在 $p < \frac{n}{n-2}$ 时保持有界。因此下一个定理中的范围是最好的。
:::

## 从平均值到最小值

::: theorem thm:edg-weak-harnack (弱哈纳克不等式)
设 $u \in H^1(B_R)$，且在 $B_R$ 中 $u \ge 0$、$-\operatorname{div}(A \nabla u) \ge 0$，并设 $0 < p < \chi$（当 $n = 2$ 时：$0 < p < \infty$）。则
$$ m_p(u, B_{R/2}) \le C \inf_{B_{R/2}} u , $$ {#eq:edg-weak-harnack}
其中$C$仅依赖于$n$、$a_0$、$a_1$和$p$。
:::

::: proof
我们可以用 $u + \varepsilon$ 替代 $u$，最后再令 $\varepsilon \to 0$。因此设 $u \ge \varepsilon > 0$，并设 $w = \log u$。

*桥梁。* 设 $\rho = \frac{R}{3\sqrt n}$，设 $Q_0$ 为以 $0$ 为中心、边长为 $2\rho$ 的立方体。设 $Q \subset Q_0$ 为以 $z$ 为中心、边长为 $l \le 2\rho$ 的立方体。则 $Q \subset B_{\sqrt n \, l/2}(z)$ 且 $B_{\sqrt n \, l}(z) \subset B_{3 \sqrt n \rho} = B_R$。我们在 $Q$ 上使用 @eq:edg-log，取 $\eta = 1$，支撑在 $B_{\sqrt n \, l}(z)$ 中，且 $|\nabla \eta| \le \frac Cl$。连同缩放到边长为 $l$ 的立方体上的 @thm:esm-poincare-wirtinger，
$$ \frac{1}{|Q|} \int_Q |w - w_Q| \, dx \le m_2(w - w_Q, Q) \le C l \, m_2(|\nabla w|, Q) \le M , $$
其中 $M$ 只依赖于 $n$、$a_0$ 和 $a_1$。所以 $w$ 满足 @lem:ecz-exponential 的条件。取 $p_0 = c_n / (2M)$，该引理给出
$$ \frac{1}{|Q_0|} \int_{Q_0} u^{p_0} \, dx \cdot \frac{1}{|Q_0|} \int_{Q_0} u^{-p_0} \, dx \le 9 . $$ {#eq:edg-bridge}

*遍历。* 我们有 $B_\rho \subset Q_0$，所以 @eq:edg-bridge 对 $B_\rho$ 成立，且常数更大。由 $B_\rho$ 中 @prop:edg-moser 的第2部分，
$$ m_{p_0}(u, B_\rho)^{p_0} \le C \Big( \frac{1}{|B_\rho|} \int_{B_\rho} u^{-p_0} \, dx \Big)^{-1} \le C \inf_{B_{\rho/2}} u^{p_0} . $$
第3部分在 $p > p_0$ 时给出 $m_p(u, B_{\rho/2}) \le C \, m_{p_0}(u, B_\rho)$。（当 $n = 2$ 时，取 $\chi > p$。）当 $p \le p_0$ 时，这由霍尔德不等式得到。因此在两边用 $B_{\kappa R}$ 代替 $B_{R/2}$ 后，@eq:edg-weak-harnack 成立，其中 $\kappa = \frac{1}{6 \sqrt n}$。

*较大的球。* 对 $x \in B_{R/2}$ 设 $D(x) = B_{\kappa R/2}(x)$。我们对 $B_{R/2}(x) \subset B_R$ 应用该结果：$u^p$ 在 $D(x)$ 上的平均值至多为 $C \inf_{D(x)} u^p$。若 $|x - y| \le \frac{\kappa R}{2}$，则 $D(x) \cap D(y)$ 包含一个半径为 $\frac{\kappa R}{4}$ 的球。所以 $D(x) \cap D(y)$ 上的平均值至多为 $D(y)$ 上平均值的 $C$ 倍，并且
$$ \inf_{D(x)} u^p \le C \inf_{D(y)} u^p . $$
我们连接 $B_{R/2}$ 中任意两点，所用的链至多有 $\frac2\kappa + 1$ 步。因此取 $C$ 足够大时，该不等式对所有 $x, y \in B_{R/2}$ 成立。用集合 $D(x_i)$ 覆盖 $B_{R/2}$，其个数只依赖于 $n$。对每个 $y \in B_{R/2}$，$u^p$ 在 $B_{R/2}$ 上的积分至多为 $C R^n \inf_{D(y)} u^p$，这就是所断言的。
:::

**弱哈纳克不等式**说明：若一个超解在某个固定大小的集合上很大，则它在各处都很大。这是带具体数值的强最大值原理。把它与 @lem:edg-oscillation 比较：那里 $1 - w$ 是一个超解，在球的一部分上至少为 $1$。

::: theorem thm:edg-harnack (弱解的哈纳克不等式)
设$U$为开且连通，$K \subset U$为紧致且非空。存在一个仅依赖于$n$、$a_0$、$a_1$、$U$和$K$的常数$C$，使得
$$ \max_K u \le C \min_K u $$ {#eq:edg-harnack}
对 $U$ 中满足 $u \ge 0$ 的 $\operatorname{div}(A \nabla u) = 0$ 的每个弱解 $u \in H^1(U)$。当 $U = B_R$ 和 $K = \bar B_{R/2}$ 时，常数只依赖于 $n$、$a_0$ 和 $a_1$。
:::

::: proof
由 @thm:edg-holder，$u$ 连续。设 $p = \frac{1 + \chi}{2}$，使 $1 < p < \chi$，并设 $B_{4r}(x) \subset U$。对 $u + \varepsilon$ 应用 @prop:edg-moser 的第1部分，再在 $B_{4r}(x)$ 中应用 @thm:edg-weak-harnack，得到
$$ \sup_{B_r(x)} u \le C \, m_p(u, B_{2r}(x)) \le C \inf_{B_{2r}(x)} u . $$ {#eq:edg-harnack-local}
设 $|x - y| \le r$ 和 $B_{4r}(y) \subset U$。则 $B_r(y) \subset B_{2r}(x)$，从而 $\inf_{B_{2r}(x)} u \le \sup_{B_r(y)} u \le C \inf_{B_{2r}(y)} u$。$U$ 中包含 $K$ 的连通紧集可被有限多个半径为 $r$ 的球 $B_r$ 覆盖，且 $B_{4r} \subset U$。因此 $K$ 中任意两点都可用至多 $\le r$ 步的链连接。当 $U = B_R$ 和 $K = \bar B_{R/2}$ 时，取 $r = \frac R8$，并在各线段上用步数至多为 $8$ 的链。
:::

这就是**弱解的哈纳克不等式**。它再次给出 @thm:edg-holder 的衰减，而且不含右端项。设 $\omega(R)$ 为 $u$ 在 $B_R$ 中的振幅。$\sup_{B_R} u - u$ 和 $u - \inf_{B_R} u$ 都是 $B_R$ 中满足 $\ge 0$ 的解。对两者都应用 @eq:edg-harnack，取 $K = \bar B_{R/2}$，并把两个不等式相加。结果是
$$ \omega(R) + \omega(\tfrac R2) \le C \big( \omega(R) - \omega(\tfrac R2) \big) , \qquad \text{so} \quad \omega(\tfrac R2) \le \frac{C - 1}{C + 1} \, \omega(R) . $$ {#eq:edg-harnack-decay}

::: corollary cor:edg-liouville (利奥维尔定理)
设$A$在$\mathbb{R}^n$上满足@eq:ewk-elliptic，且对每个球$B$，$u$属于$H^1(B)$，其中$\operatorname{div}(A \nabla u) = 0$属于$\mathbb{R}^n$。若$u$有下界，则$u$为常数。
:::

::: proof
设 $v = u - \inf u \ge 0$。由 @thm:edg-harnack，$\sup_{B_{R/2}} v \le C \inf_{B_{R/2}} v$，且 $C$ 与 $R$ 无关。当 $R \to \infty$ 时，右边趋于 $0$。
:::

::: pitfall pit:edg-harnack (球之间的间隙)
@eq:edg-harnack 比较 $K$ 中的值，且 $K$ 到 $\partial U$ 有正距离。当 $K$ 接近 $\partial U$ 时，常数必须增大：$(0, 1)^2$ 中的函数 $u = x_1$ 是一个正解，且 $\inf u = 0$。符号也很重要。对于 $B_1$ 中的 $u = x_1$，任何常数都不行。
:::

::: check chk:edg-harnack
1. 证明允许 $p = 1$ 成立时，@prop:edg-moser 的哪些部分仍成立？
2. 设 $u \ge 0$ 在 $B_R$ 中是超解，且在 $B_{R/2}$ 的一半上 $u \ge 1$。证明在 $B_{R/2}$ 中 $u \ge c$，其中 $c > 0$ 只依赖于 $n$、$a_0$ 和 $a_1$。
3. 设 $u \ge 0$ 是 $B_R$ 中的解，且 $u(0) = 0$。$u$ 是什么？
4. 对 $(-1, 1)$ 上的 $u'' = 0$，取 $u \ge 0$ 且 $K = [-\frac12, \frac12]$，求 $\max_K u \le C \min_K u$ 中的最佳常数。
:::
