---
title: 答案与解法
---

## 自我检测

::: answer chk:itoi-opening
1. $\mathbb{E}[B(t_{k+1}) \Delta_k] = \mathbb{E}[B(t_k) \Delta_k] + \mathbb{E} \Delta_k^2 = 0 + (t_{k+1} - t_k)$，因此 $\mathbb{E} R_n = \sum_k (t_{k+1} - t_k) = t$ 对每个划分成立。
2. 唯一的区间是$[0, 1]$，其增量为$2$。因此$L_1 = 0 \cdot 2 = 0$，$M_1 = 1 \cdot 2 = 2$，$R_1 = 2 \cdot 2 = 4$。
:::

::: answer chk:itoi-elementary
1. $(H \cdot B)_3 = 2 B_1 - (B_3 - B_1)$，且这两项相互独立。所以 $\mathbb{E} (H \cdot B)_3^2 = 4 \cdot 1 + 1 \cdot 2 = 6$，如 @eq:itoi-elementary-brownian所示。
2. 由@eq:itoi-elementary-isometry与$M = B$得$\langle H \cdot B \rangle_t = \int_0^t H_s^2 \, ds = \xi^2 ((t \wedge 2) - (t \wedge 1))$。这是$0$对$t \le 1$，$\xi^2 (t - 1)$对$1 \le t \le 2$，以及$\xi^2$对$t \ge 2$。
:::

::: answer chk:itoi-l2
1. $H$是确定的且为 Borel 可测，因此是循序可测的，且$\lVert H \rVert^2 = \int_0^1 s^{-2p} \, ds$。它恰好当$2p < 1$时有限，即$p < 1/2$。
2. 由@cor:itoi-isometry，$\mathbb{E} (\int_0^2 B_s \, dB_s)^2 = \int_0^2 \mathbb{E} B_s^2 \, ds = \int_0^2 s \, ds = 2$。
:::

::: answer chk:itoi-properties
1. 由@prop:itoi-stopping的第2部分及$H = K = B$与$\langle B^1 \rangle_t = t \wedge 1$，得$\langle B \cdot B^1 \rangle_t = \int_0^t B_s^2 \, ds$。
2. 同样的规则得到$\int_0^1 1 \cdot s \, ds = 1/2$。
:::

::: answer chk:itoi-local
1. 是。过程$e^{B^2}$连续且适应，因此局部有界，并且在每条路径上$\int_0^t e^{2 B_s^2} \, ds < \infty$。所以@eq:itoi-local-condition成立，@def:itoi-semimartingale-integral对所有$t$都适用，尽管当$T > 1/4$时该积分不属于$[0, T]$上的$\mathbb{H}^2$。
2. $X = B + A$与$A_t = 3t$结合，所以$\int_0^t s \, dX_s = \int_0^t s \, dB_s + \int_0^t 3s \, ds = \int_0^t s \, dB_s + 3t^2/2$。
:::

::: answer chk:itoi-wiener
1. 根据@prop:itoi-wiener-gaussian可知，其服从正态分布，均值为$0$，方差为$\int_0^2 (1 + s)^2 \, ds = (27 - 1)/3 = 26/3$。
2. 是的。$B_1 = \int_0^1 1 \, dB$，所以根据@prop:itoi-wiener-gaussian，这个数对是高斯型的，其协方差为$\int_0^1 (1 - 2s) \, ds = 0$。协方差为$0$的联合高斯变量相互独立。
:::

::: answer chk:itoi-stratonovich
1. 差值是 $\frac12 \langle X, B \rangle_t$与$X_s = s$。$X$的鞅部分是$0$，因此差值是$0$。
2. $\int_0^1 B \circ dB = B_1^2/2 = 2$ 和 $\int_0^1 B \, dB = (B_1^2 - 1)/2 = 3/2$。
:::

::: solution exr:itoi-parts
设$0 = t_0 < \dots < t_n = t$是一个划分。$t_{k+1} B(t_{k+1}) - t_k B(t_k)$的和式裂项相消为$t B_t$，所以该恒等式给出
$$ t B_t = \sum_k t_k \Delta_k + \sum_k B(t_{k+1})(t_{k+1} - t_k) . $$
当网格趋于$0$时，第一个和是连续函数$s$的左黎曼和，由@prop:itoi-riemann可知，它依概率趋于$\int_0^t s \, dB_s$。第二个和是连续路径$B$的黎曼和，且在每条路径上趋于$\int_0^t B_s \, ds$。左边不变，因此$t B_t = \int_0^t s \, dB_s + \int_0^t B_s \, ds$几乎必然成立。
:::

::: solution exr:itoi-mean-square
由等距公式，$\mathbb{E} (\int_0^1 B \, dB)^2 = \int_0^1 \mathbb{E} B_s^2 \, ds = \int_0^1 s \, ds = 1/2$。由@eq:itoi-bdb，该积分等于$(B_1^2 - 1)/2$，且$\mathbb{E} B_1^4 = 3$，所以$\mathbb{E} (B_1^2 - 1)^2 / 4 = (3 - 2 + 1)/4 = 1/2$。
:::

::: solution exr:itoi-elementary-martingale
设$X = B_{t \wedge b} - B_{t \wedge a}$。则 $Y_t = \xi X$，且 $\mathbb{E} |Y_t| \le (\mathbb{E} \xi^2)^{1/2} (\mathbb{E} X^2)^{1/2} < \infty$。设 $s \le t$。若 $t \le a$，则 $Y_s = Y_t = 0$。若 $s \ge a$，则 $\xi$是$\mathcal{F}_s$-可测的，$Y_t - Y_s = \xi (B_{t \wedge b} - B_{s \wedge b})$，且 $\xi$和乘积都可积，因此 $\mathbb{E}[Y_t - Y_s \mid \mathcal{F}_s] = \xi \, \mathbb{E}[B_{t \wedge b} - B_{s \wedge b} \mid \mathcal{F}_s] = 0$。若 $s < a < t$，则此情形中将$a$改为$s$，得$\mathbb{E}[Y_t \mid \mathcal{F}_a] = Y_a = 0$，且塔式法则给出$\mathbb{E}[Y_t \mid \mathcal{F}_s] = 0 = Y_s$。所以$Y$是鞅。

对于二阶矩，$X$与$\mathcal{F}_a$在$\mathbb{E} X^2 = t \wedge b - t \wedge a$下独立，且$\xi^2$是$\mathcal{F}_a$-可测的。因此$\mathbb{E} Y_t^2 = \mathbb{E} \xi^2 \, \mathbb{E} X^2 = \mathbb{E} \xi^2 \, (t \wedge b - t \wedge a)$。@def:itoi-elementary中对$\xi$的界只是为了方便；平方可积已经足够。
:::

::: solution exr:itoi-stopped-indicator
过程$\mathbf{1}_{[0, \tau]}(s) = \mathbf{1}_{\{ s \le \tau \}}$是适应的，因为$\{ s \le \tau \}$是$\{ \tau < s \} \in \mathcal{F}_s$的补集，且它是连续适应过程$1 - \min(1, n(s - \tau)^+)$的逐点极限。所以由@prop:qvs-continuous-progressive的第1部分，它是循序过程，并且有界，因此属于$L^2(B^T)$。$1$关于$B^T$的积分等于$B^T$，因为@eq:itoi-elementary-integral结合$H = \mathbf{1}_{(0, T]}$可得此结果，而$H$在$s = 0$处的值不计入。由@prop:itoi-stopping的第3部分，
$$ \int_0^T \mathbf{1}_{[0, \tau]}(s) \, dB_s = (1 \cdot B^T)^\tau_T = B_{\tau \wedge T} = B_\tau . $$
该积分是$\mathbb{H}^2$中一个鞅在$T$处的值，所以$\mathbb{E} B_\tau = 0$，并由@cor:itoi-isometry得到$\mathbb{E} B_\tau^2 = \mathbb{E} \int_0^T \mathbf{1}_{[0, \tau]}(s) \, ds = \mathbb{E} \tau$。
:::

::: solution exr:itoi-uniqueness
1. 对于$X, N \in \mathbb{H}^2$，@eq:qvs-h2-bracket、$X + N$和$X - N$由极化公式给出$\mathbb{E}[X_\infty N_\infty] = \mathbb{E} \langle X, N \rangle_\infty$。对于$X = H \cdot M$，@eq:itoi-characterization结合$t \to \infty$给出$\langle X, N \rangle_\infty = \int_0^\infty H \, d\langle M, N \rangle$，所以$X$满足@eq:itoi-riesz。设$X'$也满足它。则对每个$N \in \mathbb{H}^2$，有$\mathbb{E}[(X_\infty - X'_\infty) N_\infty] = 0$。取$N = X - X'$，这给出$\lVert X - X' \rVert = 0$，所以$X = X'$，因为@eq:qvs-h2-norm是$\mathbb{H}^2$上的范数。
2. 设$D$在$\mathbb{H}^2$中稠密，且$X$对$N \in D$满足@eq:itoi-characterization。设$N \in \mathbb{H}^2$，并取$N^j \in D$满足$N^j \to N$。由@prop:qvs-h2-bracket，得$\mathbb{E} \langle N - N^j \rangle_\infty \le \lVert N - N^j \rVert^2 \to 0$。由@thm:qvs-kunita-watanabe和柯西-施瓦茨不等式，对每个$t$，
$$ \mathbb{E} \Bigl| \int_0^t H \, d\langle M, N - N^j \rangle \Bigr| \le \lVert H \rVert_{L^2(M)} (\mathbb{E} \langle N - N^j \rangle_\infty)^{1/2} \to 0 , $$
同理$\mathbb{E} |\langle X, N - N^j \rangle_t| \le (\mathbb{E} \langle X \rangle_\infty)^{1/2} (\mathbb{E} \langle N - N^j \rangle_\infty)^{1/2} \to 0$。所以@eq:itoi-characterization中关于$N^j$的两边在$L^1$中趋于关于$N$的两边，且在每个$t$处几乎必然相等。两边关于$t$连续，因此不可区分。当$t \to \infty$且取期望时，$X$对每个$N \in \mathbb{H}^2$满足@eq:itoi-riesz，所以由第1部分得$X = H \cdot M$。
:::

::: solution exr:itoi-associativity
设$X = H \cdot M$。由@eq:itoi-characterization先后取$N = X$和$N = M$，得$\langle X \rangle = \int H \, d\langle M, X \rangle = \int H^2 \, d\langle M \rangle$。所以$\mathbb{E} \int K^2 \, d\langle X \rangle = \mathbb{E} \int K^2 H^2 \, d\langle M \rangle < \infty$，且$K \in L^2(X)$。对于$N \in \mathbb{H}^2$，先对$K \cdot X$、再对$X$应用刻画，给出
$$ \langle K \cdot X, N \rangle_t = \int_0^t K_s \, d\langle X, N \rangle_s = \int_0^t K_s H_s \, d\langle M, N \rangle_s , $$
因为关于$\int H \, dA$的斯蒂尔杰斯积分是乘积关于$A$的积分。所以$K \cdot X$满足$(KH) \cdot M$的刻画。@thm:itoi-integral中的唯一性给出$K \cdot X = (KH) \cdot M$。
:::

::: solution exr:itoi-cube
在$[0, t]$的划分上，结合$a = B(t_k)$和$b = B(t_{k+1})$的恒等式给出
$$ B_t^3 = 3 \sum_k B(t_k)^2 \Delta_k + 3 \sum_k B(t_k) \Delta_k^2 + \sum_k \Delta_k^3 . $$
当网格趋于$0$时，由@prop:itoi-riemann，第一个和依概率趋于$3 \int_0^t B^2 \, dB$。最后一个和的绝对值至多为$\max_k |\Delta_k| \sum_k \Delta_k^2$，且它依概率趋于$0 \cdot t = 0$。在中间的和中，令$h_k = t_{k+1} - t_k$。给定$\mathcal{F}_{t_k}$时，各项$B(t_k)(\Delta_k^2 - h_k)$的均值为$0$，所以它们正交，且
$$ \mathbb{E} \Bigl( \sum_k B(t_k)(\Delta_k^2 - h_k) \Bigr)^2 = \sum_k t_k \cdot 2 h_k^2 \le 2 t^2 \max_k h_k \to 0 . $$
在每条路径上还有$\sum_k B(t_k) h_k \to \int_0^t B_s \, ds$。所以
$$ \int_0^t B_s^2 \, dB_s = \frac{B_t^3}{3} - \int_0^t B_s \, ds . $$
差值$\int_0^t B_s \, ds$服从均值为$0$、方差为$t^3/3$的正态分布，如同@ex:itoi-wiener-pair中$t = 1$的情况，所以它不是$0$。
:::

::: solution exr:itoi-exp-variance
函数$e^s$属于$L^2([0, 1])$，所以由@prop:itoi-wiener-gaussian，该积分服从正态分布，均值为$0$，方差为$\int_0^1 e^{2s} \, ds = (e^2 - 1)/2 = 3.1945$。
:::

::: solution exr:itoi-sign
映射$(s, \omega) \mapsto B_s(\omega)$在$[0, t] \times \Omega$上关于$\mathcal{B}([0, t]) \otimes \mathcal{F}_t$可测，因为$B$连续且适应（@prop:qvs-continuous-progressive）。函数$\operatorname{sgn}$是Borel可测的，所以$\operatorname{sgn}(B)$是循序的。其平方为$1$，所以它在$L^2(B^t)$中的范数为$(\mathbb{E} \int_0^t 1 \, ds)^{1/2} = t^{1/2}$。空间$L^2(M)$只要求循序过程且范数有限，不要求连续。由等距公式，$\mathbb{E} (\int_0^t \operatorname{sgn}(B_s) \, dB_s)^2 = t$。
:::

::: solution exr:itoi-strat-bb
由@def:itoi-stratonovich和@eq:itoi-bdb，$\int_0^t B \circ dB = (B_t^2 - t)/2 + \frac12 \langle B \rangle_t = B_t^2/2$。对于第二个积分，由@eq:itoi-bdb得$B^2 = 2 \int B \, dB + t$，且$t$具有有限变差，所以由@prop:itoi-stopping的第2部分给出$\langle B^2, B \rangle_t = 2 \int_0^t B_s \, ds$。结合@exr:itoi-cube，
$$ \int_0^t B^2 \circ dB = \frac{B_t^3}{3} - \int_0^t B_s \, ds + \int_0^t B_s \, ds = \frac{B_t^3}{3} . $$
这是普通微积分的法则。
:::

::: solution exr:itoi-ou-covariance
对于$s \le t$，$X_s - e^{-s} x = \int_0^\infty f \, dB$和$X_t - e^{-t} x = \int_0^\infty g \, dB$分别与$f(r) = e^{-(s - r)} \mathbf{1}_{[0, s]}(r)$和$g(r) = e^{-(t - r)} \mathbf{1}_{[0, t]}(r)$满足如下关系。由@eq:itoi-wiener-covariance，
$$ \operatorname{Cov}(X_s, X_t) = \int_0^s e^{-s - t + 2r} \, dr = e^{-s - t} \frac{e^{2s} - 1}{2} = \frac{e^{-(t - s)} (1 - e^{-2s})}{2} . $$
固定$t - s = h$，当$e^{-2s} \to 0$趋于$s \to \infty$时，协方差趋于$e^{-h}/2$。这是@def:gpr-ou的平稳过程在$\lambda = 1$和$\sigma^2 = 1/2$下的协方差。
:::

::: solution exr:itoi-stopping-elementary
设$H$如@eq:itoi-elementary所述。在时间$t \wedge \tau$时，由@eq:itoi-elementary-integral可知，
$$ (H \cdot M)^\tau_t = \sum_k \xi_k (M_{t \wedge \tau \wedge t_{k+1}} - M_{t \wedge \tau \wedge t_k}) = \sum_k \xi_k (M^\tau_{t \wedge t_{k+1}} - M^\tau_{t \wedge t_k}) = (H \cdot M^\tau)_t , $$
因为$M^\tau_u = M_{u \wedge \tau}$对每个$u$成立。
:::

::: solution exr:itoi-dyadic-as
设$Q_n = \sum_k \Delta_k^2$是基于二进划分的，共有$2^n$个区间。由@eq:itoi-left-identity得$L_n = B_1^2/2 - Q_n/2$，所以只需证明$Q_n \to 1$几乎必然成立。$\Delta_k^2$独立，均值为$2^{-n}$，方差为$2 \cdot 4^{-n}$，所以$\mathbb{E} Q_n = 1$且$\operatorname{Var} Q_n = 2^{1 - n}$。由切比雪夫不等式得$\mathbb{P}(|Q_n - 1| > \varepsilon) \le 2^{1 - n}/\varepsilon^2$，且对$n$求和有限。由Borel-Cantelli引理，几乎必然地，$|Q_n - 1| \le \varepsilon$对所有充分大的$n$成立。取$\varepsilon = 1/m$对应于$m = 1, 2, \dots$；这些事件的可数交集的概率为$1$，在其上$Q_n \to 1$。
:::

::: solution exr:itoi-lambda-point
设 $h_k = t_{k+1} - t_k$, $s_k = t_k + \lambda h_k$, $a_k = B(s_k) - B(t_k)$ 和 $b_k = B(t_{k+1}) - B(s_k)$。则 $\Delta_k = a_k + b_k$，且
$$ S_n = L_n + \sum_k a_k \Delta_k = L_n + \sum_k a_k^2 + \sum_k a_k b_k , $$
其中$L_n$是左和。由@eq:itoi-left-identity得$\mathbb{E}(L_n - (B_t^2 - t)/2)^2 = \frac14 \operatorname{Var} \sum_k \Delta_k^2 = \frac12 \sum_k h_k^2$，它趋于$0$。$a_k^2$独立，均值为$\lambda h_k$，方差为$2 \lambda^2 h_k^2$，所以$\mathbb{E}(\sum_k a_k^2 - \lambda t)^2 = 2 \lambda^2 \sum_k h_k^2 \to 0$。乘积$a_k b_k$的均值为$0$，它们正交，且$\mathbb{E}(\sum_k a_k b_k)^2 = \lambda (1 - \lambda) \sum_k h_k^2 \to 0$。由$\sum_k h_k^2 \le t \max_k h_k$，三部分都在$L^2$中收敛，且$S_n \to (B_t^2 - t)/2 + \lambda t$成立。取$\lambda = 0$得到Itô积分，取$\lambda = 1/2$得到$B_t^2/2$，即@exr:itoi-strat-bb的Stratonovich积分。
:::

::: solution exr:itoi-random-interval
$\mathbf{1}_{(\sigma, \tau]} = \mathbf{1}_{[0, \tau]} - \mathbf{1}_{[0, \sigma]}$，因为$\sigma \le \tau$。积分是线性的，所以@exr:itoi-stopped-indicator得出$B_\tau - B_\sigma$。由@cor:itoi-isometry，得$\mathbb{E}(B_\tau - B_\sigma)^2 = \mathbb{E} \int_0^T \mathbf{1}_{(\sigma, \tau]}(s) \, ds = \mathbb{E}(\tau - \sigma)$。
:::

::: solution exr:itoi-finite-variation-needed
每个$T_n$都是Banach空间$C[0, 1]$上以上确界范数为范数的连续线性泛函。设$V_n = \sum_k |g(t_{k+1}) - g(t_k)|$。则$|T_n f| \le V_n \lVert f \rVert_\infty$，且满足$f(t_k) = \operatorname{sgn}(g(t_{k+1}) - g(t_k))$和$f(1) = 1$的分段线性函数$f$有$\lVert f \rVert_\infty = 1$和$T_n f = V_n$，因为差值的$0$对两者都贡献$0$。所以$\lVert T_n \rVert = V_n$。

序列 $T_n f$收敛，因此对每一个 $f$都有界。由一致有界原理（@thm:omap-banach-steinhaus），得 $V = \sup_n V_n < \infty$。现在设 $0 = s_0 < s_1 < \dots < s_m = 1$为任意划分，令 $d_j^n = \lfloor 2^n s_j \rfloor 2^{-n}$。对于每个 $n$，$d_j^n$是第 $n$个二进制划分的递增点，因此三角不等式给出 $\sum_j |g(d_{j+1}^n) - g(d_j^n)| \le V_n \le V$。由于 $n \to \infty$，$d_j^n \to s_j$，且 $g$连续，故 $\sum_j |g(s_{j+1}) - g(s_j)| \le V$。所以 $g$具有有限变差，至多为 $V$。

几乎每一条布朗路径在$[0, 1]$上的变差都是无穷的（@prop:bpth-infinite-variation）。因此，对几乎每条路径，都存在一个依赖于该路径的连续函数$f$，它与该路径的二进制斯蒂尔杰斯和发散。
:::

::: solution exr:itoi-three-sums-mc
`examples/P6/itointegral` 的 `TestThreeSumsSpread` 测试是这样做的：它从种子 $19$ 出发，在 $[0, 1]$ 上画出 $1000$ 条路径，每条有 $2000$ 步，用 `Sums` 算出 $L_n$、$M_n$ 和 $R_n$，并记录每个和的样本均值和标准差。结果如下；精确的标准差是 $((n - 1)/(2n))^{1/2}$、$((2n + 1)/(4n))^{1/2}$ 和 $((n + 3)/(2n))^{1/2}$ 的平方根，精确的均值是 $0$、$1/2$ 和 $1$。

| $n$ | 和 | 平均值 | 标准差 | 精确值 |
| --- | --- | --- | --- | --- |
| $10$ | $L_n$ | $0.0118$ | $0.6308$ | $0.6708$ |
| $10$ | $M_n$ | $0.5154$ | $0.6927$ | $0.7246$ |
| $10$ | $R_n$ | $1.0101$ | $0.7759$ | $0.8062$ |
| $100$ | $L_n$ | $0.0101$ | $0.6630$ | $0.7036$ |
| $100$ | $M_n$ | $0.5133$ | $0.6705$ | $0.7089$ |
| $100$ | $R_n$ | $1.0118$ | $0.6822$ | $0.7176$ |
| $1000$ | $L_n$ | $0.0117$ | $0.6678$ | $0.7068$ |
| $1000$ | $M_n$ | $0.5122$ | $0.6694$ | $0.7073$ |
| $1000$ | $R_n$ | $1.0102$ | $0.6708$ | $0.7082$ |

所有的均值都位于精确值的一个标准误差之内 $s/\sqrt{1000} \approx 0.02$。样本标准差在所有九行中大约低 $4$ 到 $6$ 百分比。它们朝同一方向出错，因为相同的 $1000$ 路径服务于每一个 $n$。误差大小在抽样误差范围内。事实上，$(B_1^2 - 1)/2$ 具有较长的右尾，来自 $1000$ 这类样本的标准差相对误差约为 $6$ 百分比。三个离散程度都趋向于 $(1/2)^{1/2} = 0.7071$，即 $(B_1^2 - 1)/2$ 的标准差。各组的均值存在差异，分别为 $\frac12$ 和 $1$，但离散程度无差异。
:::

::: solution exr:itoi-discrete-ito
证明采用对$n$的归纳法。对于$n = 0$，两边均为$0$。在归纳步骤中，两个和式各增加一项，而恒等式$B_n (B_{n+1} - B_n) = (B_{n+1}^2 - B_n^2)/2 - (B_{n+1} - B_n)^2/2$只是一个代数恒等式。

```lean
import Mathlib

open Finset

example (B : ℕ → ℝ) (n : ℕ) :
    ∑ k ∈ range n, B k * (B (k + 1) - B k) =
      (B n ^ 2 - B 0 ^ 2) / 2 - ∑ k ∈ range n, (B (k + 1) - B k) ^ 2 / 2 := by
  induction n with
  | zero => simp
  | succ n ih =>
    rw [sum_range_succ, sum_range_succ, ih]
    ring
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::
