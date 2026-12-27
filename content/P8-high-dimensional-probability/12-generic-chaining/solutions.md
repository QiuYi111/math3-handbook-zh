---
title: 答案与解法
---

## 自测

::: answer chk:gnc-opening
1. $T_1 = \{t_{100}, t_1, t_2, t_3\}$和$T_2 = \{t_{100}, t_1, \ldots, t_{15}\}$。
2. 对于$t_1$，只有$m = 0$贡献一项，$\lvert t_1 - t_{100} \rvert = \sqrt{1 + 1/(1 + \log 100)} = 1.09$。点$t_4$在层级$2$被达到，所以其和为$(1 + \sqrt2) \sqrt{a_4^2 + a_{100}^2} = 2.414 \cdot 0.773 = 1.87$。
:::

::: answer chk:gnc-gamma
1. 从$n = 1$起，三个点都被允许。因此只剩下项$n = 0$，而$\gamma_2$是从一个点到其余点的最大距离中的最小值。点$1$给出$\gamma_2 = 2$。
2. 它给出链中链接数的上界，见@eq:gnc-failure。对于$2^{4^n}$个点，各项为$\exp(1.25 \cdot 4^n \log 2 - 2^n u^2)$，对每个$u$其和都是无穷大。权重必须用$2^n$代替$2^{n/2}$。
:::

::: answer chk:gnc-growth
1. 取$F(\{t_l\}) = 0$时，这就是关于点$t_1, \ldots, t_N$的 Sudakov 不等式。
2. 左边是$F(H)$，右边是$F(H)$加一个正数。当$r \ge 2$时，不同$t_l$周围的球互不相交，所以这种情况不可能发生。
:::

::: answer chk:gnc-partition
1. 证明需要 $F(H_l) \ge F(H_N) - \eta$，因此在 $F$ 中所取的小球必须至少与留在 $\eta$ 中的小球一样大。对于另一种选择，@eq:gnc-growth-condition 的最小值可能属于一个具有小 $F$ 的球，而其余点则无法得出结论。
2. 一条分支上的指标趋于$\infty$，所以直径趋于$0$。距离只有有限多个，因此从某一层起，所有直径都是$0$。于是和只有有限项。
:::

::: answer chk:gnc-majorizing
1. 设$S > \gamma_2(T, d)$。对合适的序列$d(t, T_n) \le 2^{-n/2} S$，对所有$t$成立。于是当$\varepsilon > 2^{-n/2} S$时$N(T, d, \varepsilon) \le 2^{2^n}$成立。故有$\varepsilon \sqrt{\log N(T, d, \varepsilon)} \le CS$，这又是 Sudakov 不等式。
2. @thm:gcp-sudakov-fernique给出$\mathbb{E} \sup X_t \le 2 \, \mathbb{E} \sup Y_t$。由$\gamma_2(T, d_X) \le 2 \gamma_2(T, d_Y)$和@thm:gnc-majorizing只能推出常数$10/c$。
:::

::: answer chk:gnc-comparison
1. $\mathbb{E} \max(X_s, X_t) = \frac12 \mathbb{E} \lvert X_s - X_t \rvert$。所以它是$\mathbb{E} \lvert X_s - X_t \rvert \le CK \lVert Y_s - Y_t \rVert_{L^2}$，而这已由$\lVert \cdot \rVert_{L^1} \le \lVert \cdot \rVert_{L^2} \le \lVert \cdot \rVert_{\psi_2}$推出。
2. 不对。这些变量的方差小于$1$，所以差的二阶矩至多为$Y_i = g_i$的二阶矩。但相减前的最大值是$\sqrt n$，概率为$1 - (1 - \frac1n)^n \ge 0.63$。因此它的期望至少为$0.63 \sqrt n - 1$，而$\mathbb{E} \max_i g_i \le \sqrt{2 \log n}$。
:::

::: answer chk:gnc-deviation
1. 在$\mathbb{E} \xi_i = (\lvert x \rvert^2 - \lvert y \rvert^2)/\delta = 0$中，Bernstein 不等式需要均值为$0$。
2. 若$\frac nN$不超过一个小常数除以$K^8$，则$r = n$的界限至多为$\frac{1}{10}$。因此，$N \ge C K^8 n$个样本就足够了。
:::

::: answer chk:gnc-measures
1. 球 $B(t, \varepsilon)$ 是 $\{t\}$ 对 $\varepsilon \le a$ 的，也是整个集合对 $\varepsilon > a$ 的。因此积分是 $a \sqrt{\log N}$。
2. 对于$\ell^1$的球，取$T_1 = T$和$T_2 = \{0\}$。对于$\ell^2$的球，取$T_1 = \{0\}$和$T_2 = T$，因为$b(T) = \sqrt n \ge w(T)$。
:::

::: answer chk:gnc-computing
1. 从$0$、$1$、$3$出发的最大距离分别是$3$、$2$、$3$。因此$c_1$是点$1$，这些和是$1, 0, 2$。在层$1$，先是点$3$，然后点$0$成为中心。现在所有距离都是$0$，且$Q = 2$。
2. 第7步只取到其中心距离为正的点。每一步都增加一个新中心，而一个中心的副本的距离为$0$。因此最多有$V$步。
:::

## 练习题

::: solution exr:gnc-two-points
其中一个点是$T_0$，而$T_1 = T$。因此$\gamma_2(T, d) = a$。平均值是$\mathbb{E} \max(X_s - X_t, 0) = a/\sqrt{2\pi}$。比值是$\sqrt{2\pi} = 2.51$。
:::

::: solution exr:gnc-sizes
1. $2^{2^n}$ 等于 $2, 4, 16, 256, 65{,}536$。根 $\sqrt{\log 2^{2^n}}$ 等于 $0.83, 1.18, 1.67, 2.35, 3.33$，且 $2^{n/2}$ 等于 $1, 1.41, 2, 2.83, 4$。比值始终为 $\sqrt{\log 2} = 0.833$。
2. 对于$n < k$，集合$V_n$并不包含所有点，在$V_{k-1}$中缺失的点在所有之前的集合中也都缺失。因此最小上确界是$1 + \sum_{n=1}^{k-1} \sqrt n$，其阶为$k^{3/2}$。但$\gamma_2(T, d)$的阶为$\sqrt k$。在规模为$2^n$时，大约在$k$个层级上付出相同的距离。在规模为$2^{2^n}$时，权重构成等比数列，最后一层占总和的一个固定部分。
:::

::: solution exr:gnc-lipschitz
设$(T_n)$对$T$可容许。则$(f(T_n))$对$f(T)$可容许，因为像不会包含更多的点。此外$d'(f(t), f(T_n)) \le L \, d(t, T_n)$。对所有序列取下确界。投影满足$L = 1$，因此它不增大$\gamma_2$。
:::

::: solution exr:gnc-cardinality
设$T_n = \{t_0\}$对$n = 0$成立，并且对所有满足$2^{2^n} < N$的$n \ge 1$成立；而$T_n = T$对其他$n$成立。若$N \ge 3$，则每个含非零项的$n$满足$2^n \le \log_2 N$。取这样最大的$n$。
$$ \sum_{j \le n} 2^{j/2} \le (2 + \sqrt2) \, 2^{n/2} \le (2 + \sqrt2) \sqrt{\log_2 N} \le 4.2 \sqrt{\log N} . $$
对于$N = 2$，和为$1 \le 4.2 \sqrt{\log 2}$。每段距离至多为$\Delta(T)$。
:::

::: solution exr:gnc-dudley
记$N(\varepsilon) = N(T, d, \varepsilon)$。当$I < \infty$时，对每个$\varepsilon > 0$都有$N(\varepsilon) < \infty$。我们时常用到：若数$2^{n/2}$（具有不同的$n \ge 0$）之和，则它至多为最大项的$2 + \sqrt2$倍。

1. 若$N(\varepsilon) = 1$，则$T$位于半径为$\varepsilon$的球内，且$\Delta(T) \le 2 \varepsilon$。因此对$\varepsilon < \Delta(T)/2$有$N(\varepsilon) \ge 2$，且$I \ge \frac12 \Delta(T) \sqrt{\log 2}$。若$\varepsilon < \varepsilon_n$，则$N(\varepsilon) > 2^{2^n}$，所以$2^{n/2} < \sqrt{\log N(\varepsilon)/\log 2}$。因此
$$ \sum_n 2^{n/2} \varepsilon_n = \int_0^\infty \sum_{n : \, \varepsilon < \varepsilon_n} 2^{n/2} \, d\varepsilon \le \frac{2 + \sqrt2}{\sqrt{\log 2}} \int_0^\infty \sqrt{\log N(\varepsilon)} \, d\varepsilon . $$
2. 设 $\eta > 0$。存在一个网 $S_n$，其点数至多为 $2^{2^n}$，半径为 $\varepsilon_n + \eta 2^{-n}$。设 $T_0 = \{t_0\}$ 和 $T_n = T_0 \cup S_0 \cup \cdots \cup S_{n-1}$ 对于 $n \ge 1$ 成立。则 $\lvert T_1 \rvert \le 3$，且 $\lvert T_{n+1} \rvert \le 2^{2^n} + 2^{2^n} \le 2^{2^{n+1}}$。$t$ 的和至多为
$$ \Delta(T) + \sqrt2 \sum_{n \ge 0} 2^{n/2} ( \varepsilon_n + \eta 2^{-n} ) \le \frac{2 + \sqrt2 (2 + \sqrt2)}{\sqrt{\log 2}} \, I + C \eta \le 8.3 \, I + C \eta . $$
设 $\eta \to 0$。
:::

::: solution exr:gnc-partitions
设 $\Delta = \Delta(T) \le 2S$。若 $\Delta = 0$，则所有和均为 $0$。

1. 设$j(t)$为满足$d(t, T_n) \le 2^{-j} \Delta$的最大$j \le n$。若两点具有相同的$j$，且在$T_n$中最近的点相同（按固定顺序取第一个），则它们位于$\mathcal{B}_n$的同一单元中。$t$所在单元的所有点的最近点都是$s \in T_n$，因此直径至多为到$s$的最大距离的两倍。若$j(t) = j < n$，则该距离至多为$2^{-j} \Delta$，且$d(t, T_n) > 2^{-j-1} \Delta$。因此直径至多为$4 d(t, T_n)$。若$j(t) = n$，则它至多为$2 \cdot 2^{-n} \Delta$。
2. 设$\mathcal{A}_0 = \mathcal{A}_1 = \{T\}$。对于$n \ge 2$，若两点在每个满足$k \le n - 2$的$\mathcal{B}_k$中都位于同一单元，则它们位于$\mathcal{A}_n$的同一部分。这些划分随着$n$增大而变细。$\mathcal{B}_k$至多有$(k + 1) 2^{2^k}$个单元。因此$\mathcal{A}_n$至多有$(n-1)! \, 2^{2^0 + \cdots + 2^{n-2}} \le (n-1)! \, 2^{2^{n-1}}$个部分，且由归纳法得$(n-1)! \le 2^{2^{n-1}}$。由此得$\lvert \mathcal{A}_n \rvert \le 2^{2^n}$。对于$n \ge 2$，部分$A_n(t)$位于$\mathcal{B}_{n-2}$中$t$的单元内。因此
$$ \sum_n 2^{n/2} \Delta(A_n(t)) \le (1 + \sqrt2) \Delta + 2 \sum_{k \ge 0} 2^{k/2} \big( 4 d(t, T_k) + 2 \cdot 2^{-k} \Delta \big) \le 8 S + 17 \Delta \le 42 S . $$
对序列取下确界。所以 $C = 42$。
:::

::: solution exr:gnc-equal
设$L$为求和中所用层级的集合，$M$为其最大元素。对于可容许序列，有$\lvert T_M \rvert < N$，因此存在一点$t \notin T_M$。集合递增，所以对所有$n \in L$有$d(t, T_n) = a$。这是下界。对于上界，设$T_n$为$n \in L$的一个点，并设$T_n = T$对其他$n$成立。

用$\sqrt{\log N}$得到的上界是@exr:gnc-cardinality。对于下界，$2^{2^{M+1}} \ge N$给出$2^{M/2} \ge \sqrt{\log_2 N / 2} \ge 0.84 \sqrt{\log N}$。
:::

::: solution exr:gnc-union
设$t_* \in T \cap S$，并设$(T_n)$和$(S_n)$可容许，其和的上确界分别为$A$和$B$。设$U_0 = \{t_*\}$，并对$n \ge 1$设$U_n = \{t_*\} \cup T_{n-1} \cup S_{n-1}$。则对$n \ge 2$有$\lvert U_1 \rvert \le 3$和$\lvert U_n \rvert \le 1 + 2 \cdot 2^{2^{n-1}} \le 2^{2^n}$。对于$t \in T$，
$$ \sum_n 2^{n/2} d(t, U_n) \le \Delta(T) + \sqrt2 \sum_{n \ge 0} 2^{n/2} d(t, T_n) \le (2 + \sqrt2) A . $$
同样地，对$t \in S$有$B$。若没有公共点，则$T$和$S$可以各有一个点，距离任意。此时右边是$0$，而左边不是。
:::

::: solution exr:gnc-tail
若$\gamma_2(T, d) = 0$，则$\Delta(T) = 0$和$Y = 0$几乎必然成立。否则取一个满足$S \le 1.05 \, \gamma_2(T, d)$的序列。所有尾部都来自@thm:sgv-equivalence。

1. 对变量$X_v - X_{t_0}$（其中$v \in T_m$）取阈值$K \sqrt{2^m + u^2} \, d(v, t_0)$，对层级$n > m$的连接取阈值$K \sqrt{3 \cdot 2^n} \, d(v, w)$。对于$m \ge 1$，满足$v \in T_m$的变量失效的概率至多为
$$ 2 \cdot 2^{2^m} e^{-2^m - u^2} = 2 e^{-u^2} e^{-(1 - \log 2) 2^m} \le 0.55 \cdot 2 e^{-u^2} . $$
对于$m = 0$，仅有$v = t_0$，且不会失败。各层级的链接$n > m$失败的概率最多为$2 \sum_{n > m} \exp( - 2^n (3 - \frac32 \log 2) )$。这里$3 - \frac32 \log 2 > 1.96$、$2^n \ge 2 \cdot 2^m$和$u^2 \le 2^m$。因此总和最多为$2 e^{-u^2} \sum_{n > m} \exp(-1.96 \cdot 2^n + 2^m) \le 0.06 \cdot 2 e^{-u^2}$。总体最多为$2 e^{-u^2}$。

   若$m \ge 1$，则$2^m < 2 u^2$，因此第一个阈值至多为$\sqrt3 \, K u \, \Delta(T)$。如同@eq:gnc-chain所示，水平$m$之后的链最多贡献$\sqrt3 \, K (1 + \sqrt2) S$。每个$X_t$几乎必然为其链的极限，且由可分性可知，可数个$t$已足够。所以$\lvert X_t - X_{t_0} \rvert \le \sqrt3 \, K (u \Delta(T) + (1 + \sqrt2) S)$对所有这些$t$成立。对两点加倍得：$2 \sqrt3 \, (1 + \sqrt2) \cdot 1.05 < 9$。
2. 令$\gamma = \gamma_2(T, d)$，并设$U \ge 0$为满足$Y \le 9K(\gamma + U \Delta(T))$的最小数。则$\mathbb{P}(U > u) \le 2 e^{-u^2}$，且
$$ \mathbb{E} U^2 = \int_0^\infty \mathbb{P}(U^2 > v) \, dv \le \int_0^\infty \min(1, 2e^{-v}) \, dv = 1 + \log 2 . $$
代入$\Delta(T) \le 2 \gamma$，在$L^2$中用三角不等式得$(\mathbb{E} Y^2)^{1/2} \le 9 K \gamma (1 + 2 \sqrt{1.7}) \le 40 K \gamma$。
:::

::: solution exr:gnc-chevet
1. 差值是 $\sum_{i,j} a_{ij} (y_i x_j - y'_i x'_j)$。通过 @prop:sgv-sum可知，其范数最多为 $CK$倍的权重平方和的平方根。这个平方根是矩阵的欧几里得范数。
$$ y x^{\mathsf T} - y' x'^{\mathsf T} = y (x - x')^{\mathsf T} + (y - y') x'^{\mathsf T} , $$
所以它最多是$\lvert y \rvert \lvert x - x' \rvert + \lvert y - y' \rvert \lvert x' \rvert$。
2. 对于$Y_{x,y} = r(S) \langle g, x \rangle + r(T) \langle h, y \rangle$，我们有$\mathbb{E} (Y_{x,y} - Y_{x',y'})^2 = r(S)^2 \lvert x - x' \rvert^2 + r(T)^2 \lvert y - y' \rvert^2$。取$\alpha + \beta \le \sqrt2 (\alpha^2 + \beta^2)^{1/2}$，第1部分给出@eq:gnc-comparison-increments，其中$CK$。过程$X$是中心化的。因此@thm:gnc-comparison把其最大值界定为$CK \, \mathbb{E} \sup Y_{x,y} = CK \big( r(S) w(T) + r(T) w(S) \big)$。
:::

::: solution exr:gnc-subset
1. 设$(T_n)$对$T$可容许。每个$p \in T$在有限集$S$中都有一个最近点$\sigma(p)$。集合$\sigma(T_n)$对$S$可容许。对于$s \in S$，设点$p \in T_n$是$s$的最近点，
$$ d(s, \sigma(p)) \le d(s, p) + d(p, \sigma(p)) \le 2 d(s, p) = 2 d(s, T_n) . $$
2. 设$T = \{-1, 0, 1\}$且$S = \{-1, 1\}$。由$T_0 = \{0\}$和$T_1 = T$得$\gamma_2(T) = 1$。但由@exr:gnc-two-points得$\gamma_2(S) = 2$。
:::

::: solution exr:gnc-hull
若$\gamma_2(T, d) = 0$，则所有$X_t$几乎必然为$0$，且$Y_k = 0$已足够。由@thm:gnc-majorizing得$\gamma_2(T, d) \le CM$。此外$\Delta(T) \le \sqrt{2\pi} \, M$，如同该定理的证明。

1. 取可容许序列，满足$\sup_t \sum_n 2^{n/2} d(t, T_n) \le 2 \gamma_2(T, d)$。对$n \ge 1$设$T_0' = \{t_0\}$和$T_n' = T_{n-1} \cup \{t_0\}$，并设$\pi_n(t)$是$T_n'$中的最近点。序列$(T_n')$可容许。如@eq:gnc-chain中那样，由三角不等式，和至多为
$$ (1 + \sqrt2) \sum_{n \ge 0} 2^{n/2} d(t, T_n') \le (1 + \sqrt2) \big( \Delta(T) + 2 \sqrt2 \, \gamma_2(T, d) \big) =: \theta \le CM . $$
2. 对满足$d(u, v) > 0$的$u \in T_n'$和$v \in T_{n-1}'$，取变量$\theta \, 2^{-n/2} (X_u - X_v)/d(u, v)$。第$n \ge 1$层的变量具有$L^2$范数$\theta 2^{-n/2}$，且与该过程联合正态。这样的变量至多有$2^{2^n} \cdot 2^{2^{n-1}} \le 2^{2^{n+1}}$个。按层列出这些变量。第$n$层的变量有索引$k \le \sum_{j \le n} 2^{2^{j+1}} \le 2^{2^{n+2}}$，因此$1 + \log k \le 2^{n+2}$。故其范数至多为$2 \theta / \sqrt{1 + \log k}$。若列表有限，则用零补足。
3. 如同$X_{t_0} = 0$和$d(t, T_n') \to 0$，在$L^2$
$$ X_t = \sum_{n \ge 1} ( X_{\pi_n(t)} - X_{\pi_{n-1}(t)} ) = \sum_{n \ge 1} \lambda_n Y^{(n)} , \qquad \lambda_n = \frac{2^{n/2} d(\pi_n(t), \pi_{n-1}(t))}{\theta} , $$
其中$Y^{(n)}$是列表中的一个变量，或在链长为$0$时的$0$。由第1部分得$\sum_n \lambda_n \le 1$。每个部分和都是$0$与列表中变量的凸组合。
:::

::: solution exr:gnc-measure
1. 设$(T_n)$是可容许的，上确界为$S$，设$\mu = \sum_n 2^{-n-1} \mu_n$在$T_n$上的均匀测度为$\mu_n$，且设$\delta_n = d(t, T_n)$。对于$\varepsilon > \delta_n$，球$B(t, \varepsilon)$包含点$T_n$。因此其测度至少为$2^{-n-1} 2^{-2^n} \ge 2^{-2 \cdot 2^n}$。对于$\varepsilon > \Delta(T)$，测度为$1$。数值$\delta_n$递减至$0$，且
$$ \int_0^\infty \sqrt{\log \frac{1}{\mu(B(t, \varepsilon))}} \, d\varepsilon \le \sqrt{2 \log 2} \, \Big( \Delta(T) + \sum_{n \ge 1} 2^{n/2} (\delta_{n-1} - \delta_n) \Big) \le \sqrt{2 \log 2} \, (2 + \sqrt2) S . $$
2. 设$J < \infty$为@eq:gnc-measure中$\mu$的上确界，且设$d(s, t) = \delta > 0$。以$s$和$t$为中心、半径为$\delta/2$的球互不相交，因此其中一个的测度至多为$\frac12$。故有$J \ge \frac\delta2 \sqrt{\log 2}$，且$\Delta(T) \le 2J/\sqrt{\log 2}$。若$\varepsilon < r_n(t)$，则$\mu(B(t, \varepsilon)) < 2^{-2^n}$，所以$2^{n/2}$小于$( \log \mu(B(t, \varepsilon))^{-1} / \log 2 )^{1/2}$。对$n$求和，并对$\varepsilon$积分，如同@exr:gnc-dudley的第一部分。这得到$\sum_n 2^{n/2} r_n(t) \le (2 + \sqrt2) J/\sqrt{\log 2}$。
3. 设 $\Delta = \Delta(T) > 0$。对于 $0 \le j \le n$，设 $U_{n,j}$ 为一个点集 $t$，满足 $r_n(t) \le 2^{-j} \Delta$ 且任意两点之间的距离至少为 $4 \cdot 2^{-j} \Delta$。具有半径 $t \in U_{n,j}$ 的球 $B(t, 2 \cdot 2^{-j} \Delta)$ 互不相交。每个球的测度至少为 $2^{-2^n}$，因为其半径大于 $r_n(t)$。因此 $\lvert U_{n,j} \rvert \le 2^{2^n}$，且存在一个最大点集。设 $U_n = U_{n,0} \cup \cdots \cup U_{n,n}$。

   对于$t \in T$，我们有$r_n(t) \le \Delta$。设$j \le n$是满足$r_n(t) \le 2^{-j} \Delta$的最大数。由于$U_{n,j}$是极大的，因此$d(t, U_n) \le 4 \cdot 2^{-j} \Delta$。如果$j < n$，这个量小于$8 r_n(t)$。在每种情形下都有$d(t, U_n) \le 8 r_n(t) + 4 \cdot 2^{-n} \Delta$。

   设$T_0 = T_1 = \{t_0\}$，并对$n \ge 2$设$T_n = \{t_0\} \cup U_0 \cup \cdots \cup U_{n-2}$。由于$\lvert U_k \rvert \le (k + 1) 2^{2^k} \le 2^{2^{k+1}}$，我们有$\lvert T_n \rvert \le 1 + \sum_{k \le n-1} 2^{2^k} \le 2^{2^n}$。关于$t$的和至多为
$$ (1 + \sqrt2) \Delta + 2 \sum_{k \ge 0} 2^{k/2} \big( 8 r_k(t) + 4 \cdot 2^{-k} \Delta \big) \le C \Delta + 16 \sum_k 2^{k/2} r_k(t) \le C J . $$
:::

::: solution exr:gnc-ellipsoid
设$\sigma^2 = \sum_i a_i^2$，设$I_k$为具有$2^k \le i < 2^{k+1}$的$i \le n$的集合，设$\alpha_k = 0$若$2^k > n$。

1. 对于$k \ge 1$，满足$2^{k-1} < i \le 2^k$的$2^{k-1}$个数$i$都有$a_i \ge \alpha_k$。所以$\sum_{k \ge 1} 2^k \alpha_k^2 \le 2 \sigma^2$，且$\alpha_0^2 = a_1^2 \le \sigma^2$。因此$\sum_k 2^k \alpha_k^2 \le 3 \sigma^2$。设$c_k^2 = \sum_{i \in I_k} x_i^2/a_i^2$。这些数的和至多为$1$。由于对$i \in I_k$有$a_i \le \alpha_k$，我们有$\lvert x^{(k)} \rvert \le \alpha_k c_k$。
2. 在块$k < l$中，将$c_k$向上取为满足$0 \le j \le l$的数$2^{-j}$，并取半径为$\alpha_k 2^{-j}$、网格半径为$2^{-(l-k)} \alpha_k 2^{-j}$的球的网。在块$k \ge l$中取$0$。令$V_l$为所有这些点的和构成的集合。由@prop:rmn-volume，块$k$中的网至多有$(1 + 2 \cdot 2^{l-k})^{2^k} \le 2^{(l-k+2) 2^k}$个点。对每个$k < l$，$j$有$l + 1$个取值。因此，点数的以$2$为底的对数至多为
$$ l \log_2(l + 1) + \sum_{k < l} (l - k + 2) 2^k \le 4 \cdot 2^l + 2^l \sum_{i \ge 1} (i + 2) 2^{-i} = 8 \cdot 2^l . $$
   所以$\lvert V_l \rvert \le 2^{2^{l+3}}$。
3. 取整后的数至多为$2 c_k + 2^{-l}$。各块之和的误差至多为各块误差之和，所以
$$ d(x, V_l) \le \sum_{k < l} 2^{-(l-k)} \alpha_k (2 c_k + 2^{-l}) + \sum_{k \ge l} \alpha_k c_k . $$
乘以$2^{l/2}$，先对$l$求和。含$c_k$的项之和至多为$C \sum_k 2^{k/2} \alpha_k c_k$，因为关于$l$的求和是几何级数。由柯西–施瓦茨不等式，它至多为$C \sqrt3 \, \sigma$。含$2^{-l}$的项之和至多为$\sum_k \alpha_k 2^k \sum_{l > k} 2^{-3l/2} \le C \sigma \sum_k 2^{-k/2}$。

   令 $W_n = \{0\}$对 $n \le 3$，且 $W_n = \{0\} \cup V_0 \cup \cdots \cup V_{n-4}$对 $n \ge 4$。则 $\lvert W_n \rvert \le 1 + \sum_{l \le n-4} 2^{2^{l+3}} \le 2^{2^n}$。对于 $x \in \mathcal{E}$，和 $\sum_n 2^{n/2} d(x, W_n)$至多为 $8 \lvert x \rvert + 4 \sum_l 2^{l/2} d(x, V_l) \le C \sigma$。$W_n$的点可以位于 $\mathcal{E}$之外。集合 $\mathcal{E}$是紧集，因此在 $\mathcal{E}$中存在最近点。将每个点替换为其之一。如同 @exr:gnc-subset的第一部分，这引入了因子 $2$。
:::

::: solution exr:gnc-escape
设 $W = \mathbb{E} \sup_{x \in T} \lvert \langle g, x \rangle \rvert$。根据@thm:gnc-deviation之后的注记，得 $W \le 2 w(T) + 1$。设 $C_1$为@eq:gnc-deviation-tail中的常数，且 $r(T) = 1$。

1. 若$x \in \ker A \cap T$，则$\lvert R_x \rvert = \sqrt m$。取$u = \sqrt m/(4 C_1 K^2)$，并假设$\sqrt m \ge 4 C_1 K^2 \cdot 2 (w(T) + 1)$。则$C_1 K^2 (W + u) \le \frac12 \sqrt m < \sqrt m$。因此该事件属于例外情况，其概率至多为$2 e^{-u^2} = 2 \exp(-m/(16 C_1^2 K^4))$。
2. 在@thm:gcp-escape中，已知$\sqrt m$略大于$w(T)$即可。行数几乎精确，指数具有常数$\frac12$。这里所有常数都是未知的，但矩阵的元素不必是高斯分布，也不必行间独立。
3. 设$T = \{ (e_1 - e_2)/\sqrt2, (e_1 + e_2)/\sqrt2 \}$。若$A$的前两列相等，则第一个点在核中；若这两列相反，则第二个点在核中。每个事件的概率都是$2^{-m}$，且两事件互不相交。
:::

::: solution exr:gnc-bernoulli
1. 设$T$为有限值。若符号与$g_i$相互独立，则变量$\varepsilon_i \lvert g_i \rvert$是独立的标准高斯变量。对于固定的符号，最大值是数值$\lvert g_i \rvert$的凸函数。对这些数值取平均的詹森不等式给出
$$ w(T) = \mathbb{E} \max_{t \in T} \sum_i \varepsilon_i \lvert g_i \rvert t_i \ge \mathbb{E} \max_{t \in T} \sum_i \varepsilon_i \, \mathbb{E} \lvert g_i \rvert \, t_i = \sqrt{2/\pi} \; b(T) . $$
对于$t = x + y$与$x \in T_1$及$y \in T_2$，我们有$\sum_i \varepsilon_i t_i \le \sum_i \lvert x_i \rvert + \sum_i \varepsilon_i y_i$。取最大值和平均值，并对$T_2$使用第一个结论。
2. 令$P_k$保留前$k$个坐标，并令$S_k = \{ P_k t^1, \ldots, P_k t^k \}$。由$k$之后对符号取平均的詹森不等式，得$b(S_k) \le b(\{t^1, \ldots, t^k\}) \le b(T) =: b$。因此，对$j \le k$有$P_k t^j = x^{j,k} + y^{j,k}$，其中$\sum_i \lvert x^{j,k}_i \rvert \le Cb$，且$w(\{ y^{1,k}, \ldots, y^{k,k} \}) \le Cb$。$x^{j,k}$的每个坐标的绝对值至多为$Cb$。由对角线论证，存在$k$的一个子列，使得对一切$i$和$j$，有$x^{j,k}_i \to x^j_i$。于是还有$y^{j,k}_i \to y^j_i = t^j_i - x^j_i$。

   由 Fatou 引理得$\sum_i \lvert x^j_i \rvert \le Cb$。因此$x^j \in \ell^2$且$y^j \in \ell^2$。再次由 Fatou 引理得$\lvert y^j - y^l \rvert \le \liminf_k \lvert y^{j,k} - y^{l,k} \rvert$。固定$m$和$\delta > 0$。对于子列中充分大的$k$，对一切$j, l \le m$有$\lvert y^j - y^l \rvert^2 \le \lvert y^{j,k} - y^{l,k} \rvert^2 + 2 \delta^2$。右端是$\langle g, y^{j,k} \rangle + \delta g'_j$的增量的二阶矩，其中的变量$g'_j$是新的独立变量。由@thm:gcp-sudakov-fernique得
$$ w(\{ y^1, \ldots, y^m \}) \le Cb + \delta \sqrt{2 \log m} . $$
   令$\delta \to 0$。由于$m$任意，$T_1 = \{x^1, x^2, \ldots\}$和$T_2 = \{y^1, y^2, \ldots\}$满足该定理。
3. $\ell^2$是可分的，因此$T$有可数稠密子集$\{t^1, t^2, \ldots\}$。取它的分解。对$t \in T$选取$t^{j_l} \to t$，使$x^{j_l}$在每个坐标上收敛，记为$x$。则$\sum_i \lvert x_i \rvert \le Cb$，且$y^{j_l} \to y = t - x$在每个坐标上成立。令$T_1$为所有$x$组成的集合，令$T_2$为所有$y$组成的集合。$T_2$的有限子集是$\{y^1, y^2, \ldots\}$的有限子集的极限，而这些有限子集的宽度至多为$Cb$。第2部分的论证给出$w(T_2) \le Cb$。
:::

::: solution exr:gnc-computing
包的测试`TestRandomSets`用固定随机种子完成这一步。最小比值是$1.27$，最大比值是$2.28$。由@eq:gnc-computing，若$w(T)$的估计精确，则比值不可能小于$\frac15$。文中没有给出比值的上界。
:::

::: solution exr:gnc-lean-sums
第一个证明用归纳法。归纳步骤需要$4 + \sqrt2 \le 4\sqrt2$，它由$\sqrt2 \ge \frac43$推出。

```lean
open Finset

example (m : ℕ) :
    ∑ n ∈ range (m + 1), (√2 : ℝ) ^ n ≤ 4 * √2 ^ m := by
  have h : (4 : ℝ) / 3 ≤ √2 := Real.le_sqrt_of_sq_le (by norm_num)
  induction m with
  | zero => norm_num
  | succ m ih =>
    rw [sum_range_succ, pow_succ]
    have hp : (0 : ℝ) < √2 ^ m := by positivity
    nlinarith [mul_le_mul_of_nonneg_left h hp.le]

example {α : Type*} (T : Finset α) (n : ℕ) (h : #T ≤ 2 ^ 2 ^ n) :
    #(T ×ˢ T) ≤ 2 ^ 2 ^ (n + 1) := by
  rw [card_product, pow_succ 2 n, mul_two, pow_add]
  exact Nat.mul_le_mul h h
```
:::
