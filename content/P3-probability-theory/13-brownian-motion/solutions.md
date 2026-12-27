---
title: 答案与解法
---

## 自我检测

::: answer chk:brown-scaling-walks
1. 当$n = 100$时，它是$\min(25, 75)/100 = 0.25$。当$n = 10$时，它是$\min(\lfloor 2.5 \rfloor, \lfloor 7.5 \rfloor)/10 = 0.2$。
2. 按@prop:brown-walk-fdd的证明，取时间$\frac12$和$1$，两增量构成的向量趋于向量$D$，其坐标相互独立，服从$N(0, \frac12)$。
3. 是的：该向量是独立正态步长的线性像，因此对每个$n$都是高斯的。它的协方差是$\min(\lfloor nt_i \rfloor, \lfloor nt_j \rfloor)/n$，当$nt_i$是整数时，这等于$\min(t_i, t_j)$。
:::

::: answer chk:brown-definition
1. $B_3 - B_1 \sim N(0, 2)$，和 $\operatorname{Cov}(B_1, B_3 - B_1) = 1 - 1 = 0$。
2. 否：$c(1, 1) - 2c(1, 2) + c(2, 2) = 1 - 4 + 2 = -1 < 0$。
3. 是的，每个向量$(t_i Z)_i$都是$Z$的线性像。协方差是$st$。它不是布朗运动：$\operatorname{Var} X_2 = 4 \ne 2$，且增量$X_1 = Z$和$X_2 - X_1 = Z$不独立。
:::

::: answer chk:brown-levy
1. $P_1(\frac12) = \frac12 Z_0 + \frac12 Z_{1,1}$和$P_1(\frac14) = \frac14 Z_0 + \frac14 Z_{1,1}$，因为$s_{1,1}(\frac14) = \frac14$。
2. $\operatorname{Var} P_1(\frac14) = \frac1{16} + \frac1{16} = \frac18$。缺少的$\frac18 = s_{2,1}(\frac14)^2$来自第$2$层。更高层在$\frac14$处消失。
3. $\lvert F_n \rvert$的上确界是第$n$层$2^{n-1}$个项中的最大值。所有这些项必须同时都小。并集界会多出因子$2^{n-1}$，而高斯尾部比它更快趋近于 0。
:::

::: answer chk:brown-invariance
1. $2 B_{t/4}$是与$c = \frac14$的缩放，因此服从分布$N(0, t)$。另外，$B_9 - B_5 \sim N(0, 4)$。
2. $\mathbb{P}(M_4 \ge 2) = \mathbb{P}(M_1 \ge 2/\sqrt{4}) = \mathbb{P}(M_1 \ge 1)$。两者相等。
3. 方差是$2t - 2t + t = t$。对于$s < t$，协方差是$2s - \min(2s, t) - s + s = 2s - \min(2s, t)$，当$t \ge 2s$时它等于$0$，但并不等于$\min(s, t) = s$。因此它不是布朗运动。
:::

::: answer chk:brown-paths
1. $Q = n \cdot n^{-2} = 1/n$，极限为$0$。
2. $\mathbb{E} Q = 1$ 和 $\operatorname{Var} Q = 2\big(\frac1{16} + \frac9{16}\big) = \frac54$。
3. $B_t / t \sim N(0, 1/t)$，以及$\mathbb{P}(\lvert B_t / t \rvert > 1) = \mathbb{P}(\lvert Z \rvert > \sqrt{t}) \to 1$。假设$B$在$0$处有导数，这一事件具有概率$p > 0$。那么对某个$K$和某个$\delta > 0$，事件$\{\lvert B_t / t \rvert \le K$对所有$t \in (0, \delta]\}$成立的概率至少为$p/2$。因此对每个$t \le \delta$都有$\mathbb{P}(\lvert B_t / t \rvert \le K) \ge p/2$。但$\mathbb{P}(\lvert B_t / t \rvert \le K) = \mathbb{P}(\lvert Z \rvert \le K\sqrt{t}) \to 0$，矛盾。所以$B$在$0$处有导数的概率为$0$。
:::

::: answer chk:brown-martingales
1. 由$a = 1$与$b = 3$得：$\mathbb{P}(B_\tau = 3) = \frac{a}{a + b} = \frac14$和$\mathbb{E}[\tau] = 3$。
2. $\mathbb{P}(M_4 = 1) = \mathbb{P}(S_4 = 1) + \mathbb{P}(S_4 = 2) = 0 + \frac{4}{16} = \frac14$。四条路径是$+-+-$、$+--+$、$+---$和$-++-$。
3. $2\,\mathbb{P}(B_4 \ge 2) = 2\big(1 - \Phi(1)\big) \approx 0.3173$.
:::

::: answer chk:brown-simulation
1. 由@eq:brown-bridge，$B_{1/4} \sim N\big(\frac14, \frac{(1/4)(3/4)}{1}\big) = N(\frac14, \frac3{16})$。
2. 我们需要$0.25/\sqrt{n} < 0.001$，所以有$n > 62\,500$：水平$16$，共$65\,536$步。
3. 若某个网格值达到$1$，则$[0, 1]$上的最大值达到$1$。$B_1$本身就是一个网格值，其精确分布为$N(0, 1)$，因此它的指示变量的均值是精确的。
:::

::: answer chk:brown-next
1. 是的，$\lvert w(1) - v(1) \rvert \le \sup_t \lvert w(t) - v(t) \rvert$。Donsker 定理给出$\widetilde{W}_n(1) = S_n / \sqrt{n} \Rightarrow N(0, 1)$，即中心极限定理。
2. $X_t \ge 1$当且仅当$B_t \ge t/2$，所以$\mathbb{P}(X_t \ge 1) = 1 - \Phi(\sqrt{t}/2) \to 0$。
3. 是的，$\lvert \int_0^1 w - \int_0^1 v \rvert \le \sup_t \lvert w(t) - v(t) \rvert$。极限分布是$\int_0^1 B_t \, dt$的分布，由@exr:brown-wiener1923可知它是$N(0, \frac13)$。
:::

## 练习题

::: solution exr:brown-covariance
$\operatorname{Cov}(B_2, B_5) = 2$。其次，$\operatorname{Cov}(B_2 + B_5, B_5 - B_2) = \operatorname{Var} B_5 - \operatorname{Var} B_2 = 3$。最后，$\operatorname{Var}(B_1 + B_2 + B_3) = 1 + 2 + 3 + 2(1 + 1 + 2) = 14$。
:::

::: solution exr:brown-increment-law
$B_2 - B_1 \sim N(0, 1)$，以及$\mathbb{P}(B_2 - B_1 > 1) = 1 - \Phi(1) \approx 0.1587$。事件$\{B_2 > B_1 > 0\}$是$\{B_1 > 0\} \cap \{B_2 - B_1 > 0\}$，两个概率为$\frac12$的独立事件，因此其概率为$\frac14$。
:::

::: solution exr:brown-bridge-variance
1. $\operatorname{Var} X_t = t - 2t \cdot t + t^2 = t(1 - t)$。对于$s \le t$，$\operatorname{Cov}(X_s, X_t) = s - st - ts + st = s(1 - t)$。
2. $\operatorname{Cov}(X_t, B_1) = t - t \cdot 1 = 0$.
:::

::: solution exr:brown-sum-law
$B_1 + B_2 = 2 B_1 + (B_2 - B_1)$是方差为$4$和$1$的独立正态变量之和，因此其分布为$N(0, 5)$。然后$\mathbb{P}(B_1 + B_2 > \sqrt{5}) = 1 - \Phi(1) \approx 0.1587$。
:::

::: solution exr:brown-exit-numbers
由@prop:brown-exit取$a = 2$和$b = 3$：路径以概率$\frac35$在$-2$处离开，以概率$\frac25$在$3$处离开，且$\mathbb{E}[\tau] = 6$。
:::

::: solution exr:brown-scaling-covariance
1. 该过程是高斯过程，均值为$0$，且对每个$a$都有连续路径。其协方差为$c^{-2a} \min(cs, ct) = c^{1 - 2a} \min(s, t)$。该协方差对所有$c$都等于$\min(s, t)$，仅当$a = \frac12$。
2. 由@thm:brown-invariance的第 2 部分可知，$\widetilde{B}_u = \frac12 B_{4u}$是布朗运动，且$\max_{s \le 4} B_s = \max_{u \le 1} B_{4u} = 2 \max_{u \le 1} \widetilde{B}_u$。所以由@prop:brown-maximum，$\mathbb{P}(\max_{s \le 4} B_s \ge 2) = \mathbb{P}(\max_{u \le 1} \widetilde{B}_u \ge 1) = 2(1 - \Phi(1)) \approx 0.3173$。
:::

::: solution exr:brown-time-inversion
对于$0 < s < t$，$1/t < 1/s$，所以
$$ \operatorname{Var}(X_t - X_s) = t^2 \cdot \frac1t + s^2 \cdot \frac1s - 2ts \cdot \frac1t = t - s . $$
对于$0 < u \le s < t$，$\operatorname{Cov}(X_u, X_t - X_s) = ut \cdot \frac1t - us \cdot \frac1s = 0$；对于$u = 0$，协方差为$0$，因为$X_0 = 0$。对于$0 = t_0 < t_1 < \cdots < t_m$，$X$在时刻$1/t_i$处的增量是$B$的线性组合，因此构成高斯向量。在$[t_{j-1}, t_j]$上的增量与$i < j$时的$X_{t_i}$和$X_{t_{i-1}}$不相关，因此与之前的增量也不相关。由@prop:lind-uncorrelated-independent，这些增量相互独立，服从分布$N(0, t_i - t_{i-1})$。@prop:brown-increments给出@def:brown-brownian的第 1 部分。
:::

::: solution exr:brown-qv-moments
1. 与@thm:brown-quadratic-variation的证明一样：$\mathbb{E}\, \Delta_k^2 = h_k$且$\operatorname{Var} \Delta_k^2 = 2h_k^2$，这些项相互独立。
2. 由柯西-施瓦茨不等式，$t^2 = (\sum_k h_k)^2 \le n \sum_k h_k^2$，等号成立当且仅当$h_k = t/n$。所以$\operatorname{Var} Q \ge 2t^2/n$。
3. $2/64 = 0.03125$。由$20\,000$个近似正态值算出的样本方差，相对标准误约为$\sqrt{2/20\,000} = 1\%$。差值$0.03171 - 0.03125$为$1.5\%$，在两个标准误之内。
:::

::: solution exr:brown-reflection-ten
1. $S_{10}$是偶数，所以$\mathbb{P}(S_{10} \ge 3) = \mathbb{P}(S_{10} > 3) = \mathbb{P}(S_{10} \ge 4) = (120 + 45 + 10 + 1)/1024 = 176/1024$。因此$\mathbb{P}(M_{10} \ge 3) = 352/1024 = 0.34375$。统计结果得到$120 + 120 + 45 + 45 + 10 + 10 + 1 + 1 = 352$条路径，其最大值至少为$3$。
2. 由$a = 3$和$b = 0$得：$\mathbb{P}(S_{10} = 6) = \binom{10}{8}/1024 = 45/1024$。
:::

::: solution exr:brown-bridge-psd
因为$t_i \le 1$，$\sum_{i,j} a_i a_j \min(t_i, t_j) = \int_0^1 f^2$且$\sum_i a_i t_i = \int_0^1 f$。所以
$$ \sum_{i,j} a_i a_j \big(\min(t_i, t_j) - t_i t_j\big) = \int_0^1 f^2 - \Big(\int_0^1 f\Big)^2 \ge 0 , $$
由柯西-施瓦茨不等式 $\big(\int_0^1 f \cdot 1\big)^2 \le \int_0^1 f^2 \cdot \int_0^1 1$。
:::

::: solution exr:brown-levy-route
1. 由马尔可夫不等式，$\mathbb{P}(\lvert Z \rvert > x) \le 3/x^4$。对第$n$层的$2^{n-1}$个变量取并集得$\mathbb{P}(M_n > 2^{n/3}) \le 2^{n-1} \cdot 3 \cdot 2^{-4n/3} = \frac32 2^{-n/3}$。这些界之和有限，所以由 Borel 和 Cantelli 定理，当$n$很大时，几乎必然有$M_n \le 2^{n/3}$。然后$\sup \lvert F_n \rvert \le 2^{-(n+1)/2} 2^{n/3} = 2^{-1/2} 2^{-n/6}$，这个界可求和，因此 M 判别法适用。
2. 在支撑区间的左半部分，$\int_0^t h_{n,k}$以斜率$2^{(n-1)/2}$线性增长，从$0$增至中心处的$2^{(n-1)/2} 2^{-n} = 2^{-(n+1)/2}$。在右半部分，它回落至$0$，并在支撑区间之后保持为$0$。这就是$s_{n,k}$。另外，$\int h_{n,k}^2 = 2^{n-1} \cdot 2 \cdot 2^{-n} = 1$，且$s_0(t) = \int_0^t h_0$。
3. 每个 Schauder 函数相对于其 Haar 函数$h$都等于$e(t) = \langle \mathbf{1}_{[0, t]}, h \rangle$。Parseval 恒等式给出$\min(s, t) = \langle \mathbf{1}_{[0, s]}, \mathbf{1}_{[0, t]} \rangle = \sum_h \langle \mathbf{1}_{[0, s]}, h \rangle \langle \mathbf{1}_{[0, t]}, h \rangle = \sum_e e(s) \, e(t)$。
:::

::: solution exr:brown-qv-route
1. 利用$\mathbb{E} Z^2 = 1$、$\mathbb{E} Z^4 = 3$、$\mathbb{E} Z^6 = 15$和$\mathbb{E} Z^8 = 105$：$\mathbb{E}(Z^2 - 1)^4 = 105 - 60 + 18 - 4 + 1 = 60$。
2. 设$h = t/n$。则$Q(B, \pi_n) - t = \sum_k Y_k$，其中$Y_k = h(Z_k^2 - 1)$相互独立，均值为$0$。在$(\sum_k Y_k)^4$的展开式中，每个只出现一次的指数的项，均值为$0$。所以
$$ \mathbb{E}\Big(\sum_k Y_k\Big)^4 = n \, \mathbb{E} Y_1^4 + 3n(n - 1) (\mathbb{E} Y_1^2)^2 = 60 n h^4 + 12 n(n - 1) h^4 \le 72 n^2 h^4 = \frac{72 t^4}{n^2} . $$
3. 由马尔可夫不等式得$\mathbb{P}(\lvert Q(B, \pi_n) - t \rvert > \varepsilon) \le 72 t^4 / (n^2 \varepsilon^4)$，这是一个可求和的界。Borel 和 Cantelli 定理给出几乎必然极限。
:::

::: solution exr:brown-nowhere-route
1. 固定$M$和$m$，令$A$为这样的路径集合：存在某个$\delta \ge (K + 1)/m$，使路径在某个点$t$处满足该条件。设$n \ge m$和$(k - 1)/n \le t < k/n$。对于$j = k + 1, \ldots, k + K$，$[(j - 1)/n, j/n]$的两个端点都落在$[t, t + (K + 1)/n]$内。所以这$K$个增量每个的绝对值都不超过$c_n = 2M (K + 1)^\alpha n^{-\alpha}$。这些增量是相互独立的$N(0, 1/n)$，所以
$$ \mathbb{P}(A) \le n \Big( \frac{2 c_n \sqrt{n}}{\sqrt{2\pi}} \Big)^K = C n^{1 - K(\alpha - 1/2)} \to 0 . $$
对所有$M$和$m$取可数并，得出该结论。
2. 在$t$处有导数，可得对$s \in [t, t + \delta]$成立$\lvert B_s - B_t \rvert \le M(s - t)$。这就是第 1 部分，取$\alpha = 1$和$K = 3$。平移把结果从$[0, 1)$推广到$[0, \infty)$。
:::

::: solution exr:brown-reflection-route
1. 对$\xi_1$取条件。随机游走$S_{k+1} - S_1$，$k \le n - 1$，共有$n - 1$步，且与$\xi_1$相互独立。对于$a \ge 1$，$M_n \ge a$需要存在时间$k \ge 1$满足$S_k \ge a$。若$\xi_1 = 1$，新游走必须到达$a - 1$；若$\xi_1 = -1$，则必须到达$a + 1$。由于$M_{n-1} \ge 0$总是成立，所以$p_{n-1}(0) = 1$。
2. 对每个整数$a$，在给定$\xi_1$的条件下得到$\mathbb{P}(S_n \ge a) = \frac12 \mathbb{P}(S_{n-1} \ge a - 1) + \frac12 \mathbb{P}(S_{n-1} \ge a + 1)$，把$>$换成另一方向也相同。两式相加。由对称性$\mathbb{P}(S_n > 0) = \mathbb{P}(S_n < 0)$，所以$r_n(0) = \mathbb{P}(S_n \ge 0) + \mathbb{P}(S_n < 0) = 1$。对$n = 0$，当$a \ge 1$时$p_0(a) = r_0(a) = 0$，且两者在$a = 0$时都等于$1$。
3. 对$n$归纳，$p_n$和$r_n$通过相同的递推由相同的初值得到，因此二者相等。极限分布同@eq:brown-walk-max-limit中一样可得。
:::

::: solution exr:brown-wiener1923
1. 对于每一个$n$，$(t, \omega) \mapsto B_{\lceil nt \rceil / n}(\omega)$是可测的，因为它在$t$的每一部分上都是常数。由路径的连续性，它趋近于$B_t(\omega)$，因此极限是可测的。由Tonelli定理（N6，@thm:fub-tonelli），$\mathbb{E} \int_0^1 B_t^2 \, dt = \int_0^1 t \, dt = \frac12$。
2. 由于$\mathbb{E} \int\!\!\int \lvert B_s B_t \rvert \le \int\!\!\int \sqrt{st} < \infty$，菲比定理给出$\mathbb{E}(\int_0^1 B_t \, dt)^2 = \int_0^1\!\int_0^1 \min(s, t) \, ds \, dt = \int_0^1 (t - t^2/2) \, dt = \frac13$。黎曼和$R_n = \frac1n \sum_{k=1}^{n} B_{k/n}$服从分布$N(0, v_n)$，其中$v_n = n^{-2} \sum_{j,k} \min(j, k)/n \to \frac13$。由路径的连续性可知，每条路径都满足$R_n \to \int_0^1 B_t \, dt$。由特征函数的控制收敛定理得$e^{-v_n u^2/2} \to \mathbb{E} e^{iu \int B}$，因此分布为$N(0, \frac13)$。
:::

::: solution exr:brown-levy1948
由@thm:brown-levy-construction证明的第2步可知，存在一个随机$N$，对所有$n \ge N$满足$\lvert Z_{n,k} \rvert \le 2\sqrt{n}$。对于$n \ge 1$，$F_n$是分段线性的，其斜率至多为$2^{(n-1)/2} \max_k \lvert Z_{n,k} \rvert$，且$\lvert F_n \rvert \le 2^{-(n+1)/2} \max_k \lvert Z_{n,k} \rvert$。因此，对于$n \ge N$和$\lvert t - s \rvert \le h$，
$$ \lvert F_n(t) - F_n(s) \rvert \le \min\big(2\sqrt{n} \, 2^{(n-1)/2} h, \; 4\sqrt{n} \, 2^{-(n+1)/2}\big) . $$
设$2^{-m-1} < h \le 2^{-m}$，因此$m \le \log_2(1/h)$。$N \le n \le m$的斜率上界之和至多为$C_1 h \sqrt{m} \, 2^{m/2} \le C_1 \sqrt{m h}$，因为各项按几何级数增长。$n > m$的高度上界之和至多为$C_2 \sqrt{m} \, 2^{-m/2} \le C_2 \sqrt{2 m h}$。有限多个满足$n < N$的$F_n$具有随机 Lipschitz 常数$L$，且$L h \le L \sqrt{h \log(1/h)}$对$h \le \frac12$成立。由于$m \le \log(1/h) / \log 2$，结论成立。Lévy 的精确结果是：几乎必然有$\limsup_{h \downarrow 0} \sup_{\lvert t - s \rvert \le h} \lvert B_t - B_s \rvert / \sqrt{2h \log(1/h)} = 1$。
:::

::: solution exr:brown-grid-max
兰兰的函数`GridHit`，以种子$7$和$100\,000$条路径为参数，给出如下结果。

| $n$ | 估计值 | 误差 | 误差 × $\times \sqrt{n}$ | $2(1 - \Phi(1 + 0.5826/\sqrt{n}))$ |
| --- | --- | --- | --- | --- |
| $10$ | $0.2407$ | $0.0766$ | $0.242$ | $0.2363$ |
| $100$ | $0.2885$ | $0.0288$ | $0.288$ | $0.2899$ |
| $1000$ | $0.3098$ | $0.0075$ | $0.238$ | $0.3085$ |

1. 误差乘以$\sqrt{n}$后介于$0.24$和$0.29$之间，接近@sec:brown-simulation中 Lévy 路径的值$0.25$。随机误差的标准差为$0.0015$；乘以因子$\sqrt{100}$后为$0.015$，乘以因子$\sqrt{1000}$后为$0.047$。移位后的水平对大$n$预测为$2\varphi(1) \cdot 0.5826 \approx 0.28$。
2. 移位后的水平与估计值一致：在$n = 10$时在$0.005$以内；在$n = 100$和$1000$时在$0.0015$以内，约为一个标准差。该常数为$0.5826 = -\zeta(\frac12)/\sqrt{2\pi}$，其中$\zeta$是黎曼 ζ 函数。
:::

::: solution exr:brown-lean-increment
`hasLaw_sub`表明$B_t - B_s$服从分布$N(0, \operatorname{nndist}(t, s))$。利用`variance_id_gaussianReal`重写其方差，并利用$s \le t$把距离化为$t - s$。

```lean
open MeasureTheory ProbabilityTheory
open scoped NNReal

#check @ProbabilityTheory.IsPreBrownianReal.hasIndepIncrements

example {Ω : Type*} [MeasurableSpace Ω] {P : Measure Ω} {B : ℝ≥0 → Ω → ℝ}
    (hB : IsPreBrownianReal B P) (s t : ℝ≥0) (hst : s ≤ t) :
    Var[B t - B s; P] = (t : ℝ) - s := by
  rw [(hB.hasLaw_sub t s).variance_eq, variance_id_gaussianReal, coe_nndist, Real.dist_eq,
    abs_of_nonneg (sub_nonneg.mpr (by exact_mod_cast hst))]
  rfl
```

`#check`显示`IsPreBrownianReal`得出`HasIndepIncrements`，说明@prop:brown-increments中增量的独立性。
:::
