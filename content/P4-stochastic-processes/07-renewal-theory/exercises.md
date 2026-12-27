---
title: 练习
---

::: exercise exr:renw-exponential {level=1}
设间隔服从速率为$\lambda$的指数分布。

1. 使用@eq:renw-series以及$S_n$的伽玛分布密度来证明$U(t) = \lambda t$。
2. 验证$U$是否满足@eq:renw-function-equation。
3. 由@eq:renw-count-residual求$\mathbb{E}[R_t]$。
:::

::: exercise exr:renw-cost {level=1}
一只灯泡售价3个单位，管理员每次上门收费12个单位。灯泡的平均寿命为2000小时，坏了就更换。

1. 求每年（$8.76$千小时）的长期成本。
2. 一只更优质的灯泡价格为8个单位，平均寿命为3000小时。哪种灯泡在长期使用中更便宜？
:::

::: exercise exr:renw-uniform {level=1}
寿命在$[0, 2]$上服从均匀分布。求当$t \to \infty$时，以下各量的极限：$R_t$的密度、$L_t$的密度、$\mathbb{P}(L_t \le 1)$的密度、$R_t$与$L_t$的均值，以及$U(t) - t$。
:::

::: exercise exr:renw-stock {level=1}
使用@cor:renw-clt-counts搭配$t = 87.6$。将事件$\{N_t \le n\}$替换为$\{N_t < n + \frac12\}$，因为$N_t$是整数。

1. 库存52只新灯泡，够用十年的概率是多少？
2. 哪只股票以$0.99$的概率足够？
:::

::: exercise exr:renw-finite-zero {level=2}
设间隔满足$X \ge 0$和$r = \mathbb{P}(X = 0) < 1$，这样同一时刻可能发生多次更新。设$q = \mathbb{E}[e^{-X}]$。

1. 证明@prop:renw-finite对$\mathbb{P}(N_t \ge n)$和$U(t)$的界限仍然成立。
2. 求$N_0$的规律，并证明$U(0) = \frac{r}{1 - r}$。
:::

::: exercise exr:renw-replace-exponential {level=2}
如同@ex:renw-replacement所示，计划更换成本为$1$，故障成本为$5$，灯泡最晚在年龄$c$时进行更换。

1. 对于期望寿命为$2$的指数分布，求长期单位时间成本。证明该成本随$c$递减，因此计划更换从未带来收益。
2. 求寿命在$[0, 2]$上服从均匀分布时的最佳年龄$c$，以及与$c = 2$相比的节省。
:::

::: exercise exr:renw-pk-wait {level=2}
在M/G/1排队系统中，$W_q = W - \mathbb{E}[B]$是顾客开始服务前的平均等待时间。

1. 证明
$$ W_q = \frac{\lambda \, \mathbb{E}[B^2]}{2 (1 - \rho)} = \frac{\rho}{1 - \rho} \cdot \frac{\mathbb{E}[B^2]}{2 \, \mathbb{E}[B]} . $$
2. 证明：当服务时间恒定时，系统中的平均人数为$\rho + \frac{\rho^2}{2 (1 - \rho)}$，且顾客的等待时间仅为均值相同的指数服务时的一半。
3. 一台服务器的负载为$0.8$，服务时间服从指数分布。对于$W_q$，是把所有服务时间都改成一样长更好，还是把每个服务时间都缩短10%更好？
:::

::: exercise exr:renw-last-first {level=2}
在具有$\rho < 1$和$\mathbb{E}[B^2] < \infty$的M/G/1队列中，服务器现在总是服务最后到达的客户。已开始的服务不会被中断。

1. 证明$W$与到达顺序相同。
2. 在一个周期内，顾客分别在时间$0$、$1$和$2$到达，服务时间依次为$3$、$1$和$2$。求两种规则下的系统内时间。
:::

::: exercise exr:renw-on-off {level=2}
机器工作 $Y_n$ 时间后维修 $Z_n$ 时间，其中$n = 1, 2, \ldots$。各对 $(Y_n, Z_n)$ 独立同分布，且 $X_n = Y_n + Z_n > 0$ 的均值为 $\mu < \infty$。设 $p(t)$ 为机器在时间 $t$ 正在工作的概率。

1. 求$p$的更新方程。
2. 设$X$的分布为非算术的。求$p(t)$的极限。
3. $Y_n = Z_n = 1$会发生什么？
:::

::: exercise exr:renw-two-state-check {level=2}
考虑@ex:renw-two-state中的两状态链。

1. 再次计算$\sigma^2$，这一次利用从状态$1$出发的游程。
2. 设链是平稳的，令$C_n$为在时刻$0, \ldots, n - 1$访问$1$的次数。证明$f(X_0)$与$f(X_k)$的协方差为$\pi_0 \pi_1 \lambda^k$，并且
$$ \operatorname{Var}(C_n) = n \, \pi_0 \pi_1 \frac{1 + \lambda}{1 - \lambda} - 2 \pi_0 \pi_1 \frac{\lambda (1 - \lambda^n)}{(1 - \lambda)^2} . $$
3. 第二项如何改变90天中湿天的标准差$5.63$？
:::

::: exercise exr:renw-clt-infinite {level=2}
设$X$是$\{1, 2, \ldots\}$上的随机变量，均值为$\mu < \infty$，且对所有$k$有$\mathbb{P}(X = k) > 0$。一条$\mathbb{N}$上的链以概率$\mathbb{P}(X = k)$从$0$转移到$k - 1$，从$j \ge 1$转移到$j - 1$。证明它是正常返的，并求$f = \mathbf{1}_{\{0\}}$的$s^2$和$\sigma^2$。它们在何时为无穷？与@cor:renw-clt-counts比较。
:::

::: exercise exr:renw-stationary {level=3}
设$\mu < \infty$，并设$S'_0$与各间隔独立，其密度为$\mathbb{P}(X > s) / \mu$。对$n \ge 1$设$S'_n = S'_0 + S_n$，并设$N'_t$为满足$S'_n \le t$的$n \ge 0$的个数。这是一个从剩余寿命开始的更新过程。

1. 证明$V(t) = \mathbb{E}[N'_t]$满足更新方程，其中$z = G$是$S'_0$的分布函数。
2. 证明对所有$t \ge 0$，$V(t) = t / \mu$成立。
3. 设$R'_t$为从$t$到首次出现$S'_n > t$的时间。证明对每个$t$，$R'_t$与$S'_0$同分布。因此，从每个时刻看，过程都是一样的。
:::

::: exercise exr:renw-blackwell-infinite {level=3}
对$\mu = \infty$证明@thm:renw-blackwell的第1部分。设跨度为$1$，设$u_n$如该处证明中所定义，设$\alpha = \limsup u_n$，并选取$n_1 < n_2 < \cdots$满足$u_{n_i} \to \alpha$。

1. 使用$u_n = \sum_{k=1}^n p_k u_{n-k}$证明对每个$k$，当$p_k > 0$成立时，有$u_{n_i - k} \to \alpha$。
2. 证明存在一个数$j_0$，使对每个$j \ge j_0$都有$u_{n_i - j} \to \alpha$。
3. 证明对每个$n$，有$\sum_{j=0}^{n} \mathbb{P}(X > j) \, u_{n-j} = 1$，并推得$\alpha = 0$。
:::

::: exercise exr:renw-uniform-split {level=3}
设$X$的分布为非算术的，且$\mu < \infty$。

1. 用关键更新定理证明，对$0 < u < 1$和$x > 0$，
$$ \mathbb{P}(A_t \le u L_t, \ L_t \le x) \to u \, \frac{\mathbb{E}[X \mathbf{1}_{\{X \le x\}}]}{\mu} . $$
因此在极限情况下，点$t$在其间隙中均匀分布，与间隙的长度无关。
2. 由这个结论再次得到@eq:renw-joint。
:::

::: exercise exr:renw-blackwell-coupling {level=4 source=blackwell1948}
用耦合证明@thm:renw-blackwell的第2部分：设间隔$X$有密度且$\mu < \infty$。设$(S'_n)$是与$(S_n)$独立的@exr:renw-stationary过程，它有自己独立的间隔$X'_1, X'_2, \ldots$。引用Durrett @durrett2019中的两个事实（定理5.4.8和5.4.1）：$\mathbb{R}$上步长可积、均值为$0$的随机游走是常返的；因此它以无限次接近容纳其步长的最小闭子群中的每一点。

1. 固定$\varepsilon > 0$。证明指标$K = \min\{n \ge 0 : |S_n - S'_n| < \varepsilon\}$几乎必然有限。
2. 对$n \le K$设$S''_n = S'_n$，对$n > K$设$S''_n = S'_K + (S_n - S_K)$。证明$(S''_n)$与$(S'_n)$同分布。
3. 设$J$是一个窗口$(t, t + h]$。证明满足$S_n \in J$的指标$n < K$的平均个数当$t \to \infty$时趋于$0$，$S''_n$也是如此。提示：在$J$中第一次更新之后使用@eq:renw-window。
4. 通过比较窗口$(t, t + h]$和$(t - \varepsilon, t + h + \varepsilon]$来完成证明。
:::

::: exercise exr:renw-smith {level=4 source=smith1958}
本题把关键更新定理推广到非单调的函数$z$以及再生过程。

1. 设$z$在几乎处处连续，且$|z| \le g$，其中$g \ge 0$是递减函数，$g(0) < \infty$且$\int_0^\infty g(s) \, ds < \infty$。证明$z$是直接黎曼可积的。用到：有界函数在$[0, b]$上几乎处处连续，则它是黎曼可积的。
2. 设$(Q_t)$是以可数集为取值空间的再生过程，并假定其路径是右连续的分段常数函数，在每个有界时间区间内只有有限次跳跃。设$X$的分布为非算术的，且$\mu < \infty$。证明对每个状态$y$
$$ \mathbb{P}(Q_t = y) \to \frac1\mu \, \mathbb{E}\Big[\int_0^{X_1} \mathbf{1}_{\{Q_s = y\}} \, ds\Big] \quad \text{as } t \to \infty . $$
3. 证明在具有$\rho < 1$的M/G/1队列中，系统在时间$t$为空的概率趋近于$1 - \rho$。
:::

::: exercise exr:renw-compute {level=2 compute=true}
设寿命服从形状参数为$3$、速率为$\frac32$的伽马分布，均值为$2$。

1. 用 @alg:renw-equation 和步长 $0.01$ 求解 $U$ 在 $[0, 10]$ 上的更新方程。给出 $U(1)$、$U(2)$ 和 $U(10)$。
2. 将它们与$N_1$、$N_2$和$N_{10}$各自在$10^6$条模拟路径上的均值比较：差异的大小符合你的预期吗？
3. 将$U(10)$与@eq:renw-mean-residual中的极限进行比较。
:::

::: exercise exr:renw-lean-slln {level=2 lean=true}
更新过程的速率$1/\mu$基于强大数定律$S_n / n \to \mu$。Mathlib 已有两两独立情形的结论，如`ProbabilityTheory.strong_law_ae_real`。证明它对独立同分布的间隔之和成立。然后证明均值为正的间隔，其更新时刻趋于无穷。

```lean
import Mathlib.Probability.StrongLaw
open MeasureTheory ProbabilityTheory Filter Topology

example {Ω : Type*} [MeasurableSpace Ω] {P : Measure Ω} (X : ℕ → Ω → ℝ)
    (hint : Integrable (X 0) P) (hindep : iIndepFun X P)
    (hident : ∀ i, IdentDistrib (X i) (X 0) P P) :
    ∀ᵐ ω ∂P, Tendsto (fun n : ℕ => (∑ i ∈ Finset.range n, X i ω) / n) atTop
      (𝓝 (∫ ω, X 0 ω ∂P)) := by
  sorry

example (S : ℕ → ℝ) (μ : ℝ) (hμ : 0 < μ)
    (h : Tendsto (fun n : ℕ => S n / n) atTop (𝓝 μ)) : Tendsto S atTop atTop := by
  sorry
```
:::
