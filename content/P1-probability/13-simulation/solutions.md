---
title: 答案与解法
---

## 自我检测

::: answer chk:sim-generators
1. 从0出发，状态依次是$0, 1, 6, 7, 4, 5, 2, 3$，然后回到0。所以周期是8，即模8的完整周期。
2. 生成器至多有$2^{32} \approx 4.3 \cdot 10^9$个状态。由@prop:sim-period，周期至多为这个数。经过这么多个数后，序列重复，之后只是重复开头。样本不独立，误差线是假的。
3. 固定种子使运行可重复：失败可以再次运行并找到。固定种子不能说明代码对其他种子有效；某个种子下通过的测试可能是碰巧通过。
:::

::: answer chk:sim-inverse
1. $F(x) = x^3$定义在$[0, 1]$上，所以$F^{-1}(u) = u^{1/3}$，且$0.125^{1/3} = 0.5$。
2. $F^{-1}(u) = u^{1/n}$，所以$X = U^{1/n}$服从最大值的分布。
3. 骰子的分布函数为$F(x) = \lfloor x \rfloor / 6$，其中$0 \le x \le 6$。所以$F^{-1}(u) = \min\{k : k/6 \ge u\} = \lceil 6u \rceil$。若$u$不是$\frac16$的倍数，则$\lceil 6u \rceil = \lfloor 6u \rfloor + 1$。这些倍数的概率为0，所以$X = F^{-1}(U)$以概率1成立。对于$U = 0$（`Float64`可能返回该值），程序返回1，即骰子的一个取值。
:::

::: answer chk:sim-discrete
1. 部分和为 $0.1$、$0.3$ 和 $1$。因此 $U = 0.05$ 得到 0，$U = 0.25$ 得到 1，$U = 0.95$ 得到 2。值 $k$ 需要 $k + 1$ 次比较，平均值为 $1 \cdot 0.1 + 2 \cdot 0.2 + 3 \cdot 0.7 = 2.6$。
2. 第0列给出0。第1列以概率$0.6$给出1，以概率$0.4$给出0。第2列以概率$0.3$给出2，以概率$0.7$给出1。每一列的概率均为$\frac13$，因此该分布为$\left(\frac{1.4}{3}, \frac{1.3}{3}, \frac{0.3}{3}\right) = \left(\frac{7}{15}, \frac{13}{30}, \frac{1}{10}\right) \approx (0.4667, 0.4333, 0.1)$。
3. 构造的每一步处理一个短列，并用一个高列传出的值把该短列的顶部填满。此后该列不再改动。因此每列保存自己的值，至多有另一个别名。
:::

::: answer chk:sim-rejection
1. 接受率是$\frac1M = 0.4$，因此$M = 2.5$。轮数$N$呈几何分布，且$\mathbb{P}(N > 3) = 0.6^3 = 0.216$。
2. $f(x) = 6x(1 - x)$在$x = \frac12$处取得最大值$\frac32$，所以最优的$M$是$1.5$。
3. 在$f(Y) \ge 1$处，测试$V \le f(Y)$始终接受，因此输出的密度与$\min(f, 1)$成正比，而非与$f$成正比。包络必须满足$f \le M g$，如@eq:sim-envelope所示。
:::

::: answer chk:sim-normal
1. $R = \sqrt{-2 \ln e^{-2}} = 2$，角度为$2\pi \cdot \frac14 = \frac\pi2$。所以$(Z_1, Z_2) = (2 \cos \frac\pi2, 2 \sin \frac\pi2) = (0, 2)$。
2. $X = 5 + 2Z$，因为方差4是标准差2的平方（@thm:normal-affine）。
3. 接受率是圆盘面积除以正方形面积，$\frac\pi4 \approx 0.785$。因此有分数$1 - \frac\pi4 \approx 0.215$被拒绝。
:::

::: answer chk:sim-monte-carlo
1. 标准误差是$2 / \sqrt{10^4} = 0.02$，区间是$3.2 \pm 1.96 \cdot 0.02 = [3.161, 3.239]$。半宽要达到$0.01$，需要$n = (1.96 \cdot 2 / 0.01)^2 = 392^2 = 153664$个样本。
2. 配对平均值为$A = \frac12 (\sqrt U + \sqrt{1 - U})$。函数$\sqrt u$递增，所以由@prop:sim-antithetic得$\rho \le 0$，且$\operatorname{Var}(A) \le \frac{\sigma^2}{2}$，即两个独立样本的方差。代入数值，$\sigma^2 = \frac12 - \frac49 = \frac1{18}$，$\operatorname{Cov}(\sqrt U, \sqrt{1 - U}) = \frac\pi8 - \frac49 \approx -0.0517$，所以$\rho \approx -0.93$。反向配对约比两个独立样本好14倍。
3. 也是98%。控制变量$1 - u$是$u$的仿射函数，所以它与$e^U$的相关系数绝对值相同、符号相反。而@eq:sim-control中的$v(b^*) = \sigma^2 (1 - \rho^2)$只依赖于$\rho^2$。最优的$b^*$会变号。
:::

::: answer chk:sim-metropolis
1. 从$i$到$j$：$\min(1, 0.04 / 0.1) = 0.4$。从$j$到$i$：$\min(1, 0.1 / 0.04) = 1$。
2. 该算法仅通过比值$\pi(j) / \pi(i)$使用$\pi$，而此比值中常数会相互抵消。
3. 不一定。接受率高通常意味着步长小，而步长小的链在空间中移动得慢。@ex:sim-two-humps中取$w = 0.5$的链接受了91.5%的提议，但平均值最差。
:::

::: answer chk:sim-testing
1. $E_i = 100$，且$X^2 = (100 + 100 + 0 + 25 + 25 + 0) / 100 = 2.5$。自由度为$k - 1 = 5$时，95%分位点是$11.07$，所以检验不拒绝骰子公平。
2. $D_{400} > 1.36 / \sqrt{400} = 0.068$.
3. 这些点满足$x_{(k)} \approx 3 + 2 z_k$，其中$z_k$是标准正态分位数。所以这个样本看起来像是$3 + 2Z$的样本，即$\mathcal N(3, 4)$的样本，均值为3，标准差为2。
:::

## 练习题

::: solution exr:sim-inverse-practice
1. $F(x) = x^2$，所以 $F^{-1}(u) = \sqrt u$，而 $u = 0.25$给出 $0.5$。
2. 解 $u = \frac12 + \frac1\pi \arctan x$: $F^{-1}(u) = \tan\big(\pi (u - \frac12)\big)$，并由 $u = 0.25$得 $\tan(-\frac\pi4) = -1$。
3. 解 $u = 1 / (1 + e^{-x})$: $e^{-x} = (1 - u)/u$，得 $F^{-1}(u) = \ln \frac{u}{1 - u}$，而 $u = 0.25$得 $\ln \frac13 \approx -1.0986$。
:::

::: solution exr:sim-lcg-hand
当$a = 3$时，状态为$1, 3, 2, 6, 4, 5, 1$，所以周期是6。当$a = 2$时，状态为$1, 2, 4, 1$，周期是3。从种子0出发，生成器停在0，周期为1。由于$x_k = a^k x_0 \bmod 7$，从种子$x_0 \ne 0$出发的周期是最小的$k \ge 1$，满足$a^k \equiv 1 \pmod 7$。幂次给出的周期依次为1、3、6、3、6、2，对应$a = 1, \dots, 6$。所以$a = 3$和$a = 5$的周期是6。它们是模7的原根。
:::

::: solution exr:sim-discrete-order
1. 部分和是 $0.1, 0.3, 0.6, 1$。因此 $U = 0.35$ 得到 3，$U = 0.72$ 得到 4。
2. 按顺序1、2、3、4，值$k$需要$k$次比较，平均为$\sum_k k \cdot \frac{k}{10} = \frac{1 + 4 + 9 + 16}{10} = 3$。按顺序4、3、2、1，值4需要1次比较，值3需要2次，依此类推，平均为$1 \cdot 0.4 + 2 \cdot 0.3 + 3 \cdot 0.2 + 4 \cdot 0.1 = 2$。第二个顺序对某些$U$给出了不同的值，但分布相同。按概率递减的顺序搜索最快。
:::

::: solution exr:sim-sample-size
半宽是$1.96 \sqrt{p(1 - p)/n}$。取$p = 0.3$、半宽$0.005$时，$n = 1.96^2 \cdot 0.21 / 0.005^2 \approx 32270$。由于$p(1 - p) \le \frac14$，取$n = 1.96^2 \cdot 0.25 / 0.005^2 = 38416$就对每个$p$都够用。半宽减半，样本数要增加到四倍。
:::

::: solution exr:sim-chi-squared-hand
期望频数是$(500, 300, 200)$，并且
$$ X^2 = \frac{40^2}{500} + \frac{20^2}{300} + \frac{20^2}{200} = 3.2 + 1.33 + 2 = 6.53 . $$
自由度为$k - 1 = 2$时，95%分位点是$5.99$。所以检验在水平$0.05$上拒绝该分布。
:::

::: solution exr:sim-alias-hand
高度是$h = \left(2, \frac43, \frac13, \frac13\right)$，其中 Small 为$= [2, 3]$，Large 为$= [0, 1]$。

1. $s = 3$，$l = 1$：$\mathrm{Prob}(3) = \frac13$，$\mathrm{Alias}(3) = 1$，$h(1) = \frac43 - \frac23 = \frac23$。第1列移入 Small $= [2, 1]$。
2. $s = 1$，$l = 0$：$\mathrm{Prob}(1) = \frac23$，$\mathrm{Alias}(1) = 0$，和$h(0) = 2 - \frac13 = \frac53$。
3. $s = 2$，$l = 0$：$\mathrm{Prob}(2) = \frac13$，$\mathrm{Alias}(2) = 0$，$h(0) = \frac53 - \frac23 = 1$。第0列留在 Large。
4. Small 是空的，所以$\mathrm{Prob}(0) = 1$，$\mathrm{Alias}(0) = 0$。

表为$\mathrm{Prob} = \left(1, \frac23, \frac13, \frac13\right)$，$\mathrm{Alias} = (0, 0, 0, 1)$。由@eq:sim-alias-law，值0从第0、1、2列得到$\frac14 \left(1 + \frac13 + \frac23\right) = \frac12$。值1从第1、3列得到$\frac14 \left(\frac23 + \frac23\right) = \frac13$。值2和3各得到$\frac14 \cdot \frac13 = \frac1{12}$。
:::

::: solution exr:sim-integral-transform
先设$0 < u < 1$，$y = F^{-1}(u)$。我们证明$F(y) = u$。由切换规则取$x = y$，得$u \le F(y)$。对每个$x < y$，再次由切换规则有$F(x) < u$。由于$F$连续，$F(y) = \lim_{x \uparrow y} F(x) \le u$。所以$F(y) = u$。

现在切换规则给出$\{F(X) \ge u\} = \{X \ge y\}$。所以
$$ \mathbb{P}(F(X) \ge u) = 1 - \mathbb{P}(X < y) = 1 - F(y) = 1 - u , $$
由于$F$在$y$处没有跳跃，所以$\mathbb{P}(X < y) = \mathbb{P}(X \le y) = F(y)$。因此对一切$u \in (0, 1)$，都有$\mathbb{P}(F(X) < u) = u$。事件$\{F(X) < u + \frac1n\}$递减趋于$\{F(X) \le u\}$，故由概率的连续性（@thm:continuity-of-probability），$\mathbb{P}(F(X) \le u) = \lim_n (u + \frac1n) = u$。当$u$接近 1 时，取小于 1 的数求极限，同理可得$F(X) \in [0, 1]$，并且$\mathbb{P}(F(X) = 0) = \mathbb{P}(F(X) = 1) = 0$由同一公式给出。这就是$(0, 1)$上均匀分布的分布函数。
:::

::: solution exr:sim-antithetic-square
1. $\operatorname{Var}(U^2) = \frac15 - \frac19 = \frac4{45}$，因此$2n$个样本的简单平均值的方差为$\frac{4}{45 \cdot 2n} = \frac{2}{45 n}$。
2. 配对平均值是 $A = \frac12 \big(U^2 + (1 - U)^2\big) = U^2 - U + \frac12$。于是 $\operatorname{Var}(A) = \mathbb{E}[(U^2 - U)^2] - \left(\frac13 - \frac12\right)^2 = \frac1{30} - \frac1{36} = \frac1{180}$。用 $n$ 对时，方差是 $\frac1{180 n}$，是 $\frac{2}{45 n} = \frac{8}{180 n}$ 的八分之一。
3. 对于$h(u) = (u - \frac12)^2$，$h(1 - U) = h(U)$，所以$\rho = 1$，且$\operatorname{Var}(A) = \sigma^2 = \frac1{80} - \frac1{144} = \frac1{180}$。两个独立样本给出$\frac{\sigma^2}{2} = \frac1{360}$，所以反向配对差了一倍。该函数不是单调的，@prop:sim-antithetic不适用。
:::

::: solution exr:sim-metropolis-hand
比值为 $\pi(j)/\pi(i) = j/i$。从 1 到 2 的转移被接受，从 1 到 0 的转移被拒绝。矩阵是
$$ P = \begin{pmatrix} \frac12 & \frac12 & 0 & 0 \\ \frac14 & \frac14 & \frac12 & 0 \\ 0 & \frac13 & \frac16 & \frac12 \\ 0 & 0 & \frac38 & \frac58 \end{pmatrix} . $$
例如 $P(3, 2) = \frac12 \cdot \frac23$ 和 $P(4, 3) = \frac12 \cdot \frac34$。取 $\pi = \frac1{10}(1, 2, 3, 4)$：$\pi(1) P(1, 2) = \frac1{20} = \pi(2) P(2, 1)$，$\pi(2) P(2, 3) = \frac1{10} = \pi(3) P(3, 2)$，以及 $\pi(3) P(3, 4) = \frac3{20} = \pi(4) P(4, 3)$。所以由@prop:detailed-balance-stationary可知，$\pi$ 是平稳分布。该链是不可约的，且 $P(1, 1) > 0$，所以它是非周期的，并由@thm:markov-convergence收敛到 $\pi$。
:::

::: solution exr:sim-ks-free
$D_n$的分布只取决于$X_1, \dots, X_n$的联合分布。由@thm:inverse-transform，可以取$X_k = F^{-1}(U_k)$，其中$U_1, \dots, U_n$相互独立且均服从均匀分布。由切换规则，$X_k \le x$当且仅当$U_k \le F(x)$。因此对一切$x$，$F_n(x) = G_n(F(x))$。于是
$$ D_n = \sup_{x} \big| G_n(F(x)) - F(x) \big| = \sup_{t \in F(\mathbb{R})} |G_n(t) - t| . $$
由于$F$连续，极限为 0 和 1，由介值定理，它的值$F(\mathbb{R})$包含区间$(0, 1)$，并且都在$[0, 1]$内。以概率 1，没有哪个$U_k$等于 0 或 1，所以$G_n(t) - t$在$t = 0$和$t = 1$处为 0，并且在那里从内部连续。因此，对$F(\mathbb{R})$取上确界与对$[0, 1]$取上确界相等。
:::

::: solution exr:sim-lean
这个集合是区间 $(0, F(x)]$。切换规则把 $G(u) \le x$ 变成 $u \le F(x)$，而 $F(x) \le 1$ 使条件 $u \le 1$ 自动成立。于是 `Real.volume_Ioc` 给出它的长度。

```lean
open MeasureTheory Set

example (F G : ℝ → ℝ) (hF : ∀ x, F x ≤ 1)
    (hG : ∀ u ∈ Ioc (0 : ℝ) 1, ∀ x, G u ≤ x ↔ u ≤ F x) (x : ℝ) :
    volume {u : ℝ | u ∈ Ioc 0 1 ∧ G u ≤ x} = ENNReal.ofReal (F x) := by
  have h : {u : ℝ | u ∈ Ioc 0 1 ∧ G u ≤ x} = Ioc 0 (F x) := by
    ext u
    simp only [mem_setOf_eq, mem_Ioc]
    constructor
    · rintro ⟨⟨h0, h1⟩, hu⟩
      exact ⟨h0, (hG u ⟨h0, h1⟩ x).1 hu⟩
    · rintro ⟨h0, hu⟩
      exact ⟨⟨h0, hu.trans (hF x)⟩, (hG u ⟨h0, hu.trans (hF x)⟩ x).2 hu⟩
  rw [h, Real.volume_Ioc, sub_zero]
```

若$F(x) \le 0$，则区间为空，且`ENNReal.ofReal (F x)`为 0，所以证明中不需要单独讨论这种情况。
:::

::: solution exr:sim-envelope-compute
程序包中的测试 `TestWrongEnvelope` 对每个常数抽取 $10^5$ 个样本。界限为 $1.36 / \sqrt{10^5} = 0.00430$。

| $M$ | 平均值 | $D_n$ |
|---:|---:|---:|
| $2.109375$ | $0.3332$ | $0.00211$ |
| $1.5$ | $0.3440$ | $0.04600$ |

正确的采样器通过，错误的采样器差十倍而失败。当$M = 1.5$时，采样器以概率$\min(1, f(Y)/1.5)$接受$Y$，所以它抽取的密度在$[0, 1]$上与$\min(f(x), 1.5)$成正比。该分布在众数$\frac14$附近的概率质量较小，其均值大于$\frac13$。
:::

::: solution exr:sim-metropolis-compute
测试`TestMetropolisErrorBars`保存$n = 199000$个状态。两种步长的朴素标准误都是$0.0050$，因为它只取决于分布的离散程度和$n$。分批标准误是：对于$w = 0.5$，为$0.0957$；对于$w = 2.5$，为$0.0250$。所以
$$ n_{\text{eff}} \approx 199000 \cdot \Big(\frac{0.0050}{0.0957}\Big)^2 \approx 540 , \qquad n_{\text{eff}} \approx 199000 \cdot \Big(\frac{0.0050}{0.0250}\Big)^2 \approx 7960 . $$
慢的链大约相当于 540 个独立样本，较好的链大约相当于 8000 个。两者都远少于 199000 个状态。
:::

::: solution exr:sim-rejection-general
1. 对每个满足$q(x) > 0$的$x$，$\mathbb{P}(Y = x, \text{accept}) = q(x) \cdot \frac{p(x)}{M q(x)} = \frac{p(x)}{M}$。当$q(x) = 0$时，也有$p(x) = 0$。对$x$求和得$\frac1M$，即接受率。在接受的条件下，所取的值为$x$，概率为$p(x)$。各轮独立，所以输出服从分布$p$，正如@thm:rejection-correct的证明中那样。
2. 除以$c$得：$f \le (\tilde M / c) g$，于是测试$V \tilde M g(Y) \le \tilde f(Y)$就是测试$V (\tilde M / c) g(Y) \le f(Y)$。所以采样器@thm:rejection-correct所用的就是用$M = \tilde M / c$时的这个样本。输出的密度为$f$，接受率为$c / \tilde M = \int \tilde f / \tilde M$。
:::

::: solution exr:sim-box-muller-full
映射$T(u_1, u_2) = (z_1, z_2)$是从$(0, 1)^2$到去掉半直线$\{z_2 = 0, z_1 \ge 0\}$后的平面的双射，该半直线的概率为 0。令$r^2 = z_1^2 + z_2^2$。逆映射给出$u_1 = e^{-r^2/2}$和$u_2 = \theta / (2\pi)$，并且$\partial \theta / \partial z_1 = -z_2 / r^2$，$\partial \theta / \partial z_2 = z_1 / r^2$。所以
$$ \det \frac{\partial(u_1, u_2)}{\partial(z_1, z_2)} = \frac{1}{2\pi} \det \begin{pmatrix} -z_1 e^{-r^2/2} & -z_2 e^{-r^2/2} \\ -z_2 / r^2 & z_1 / r^2 \end{pmatrix} = -\frac{1}{2\pi} e^{-r^2/2} . $$
$(U_1, U_2)$在正方形上的密度为 1。由@thm:jd-change-of-variables，$(Z_1, Z_2)$的密度为$\frac{1}{2\pi} e^{-(z_1^2 + z_2^2)/2} = \varphi(z_1) \varphi(z_2)$。所以由@thm:independence-product-density，$Z_1$和$Z_2$相互独立，且都服从标准正态分布。
:::

::: solution exr:sim-polar-method
1. 该点在面积为$\pi$的圆盘内均匀分布。当$0 < s \le 1$且$0 \le t \le 2\pi$时，集合$\{S \le s, \Theta \le t\}$是半径为$\sqrt s$、圆心角为$t$的扇形，面积为$\frac12 s t$。所以$\mathbb{P}(S \le s, \Theta \le t) = s \cdot \frac{t}{2\pi}$。这是$(0, 1)$上和$[0, 2\pi)$上均匀分布的分布函数之积，所以$S$和$\Theta$相互独立，且分别服从这两个均匀分布。
2. $V_1 / \sqrt S = \cos \Theta$和$V_2 / \sqrt S = \sin \Theta$。因此输出是$\big(\sqrt{-2 \ln S} \cos \Theta, \sqrt{-2 \ln S} \sin \Theta\big)$，它是@thm:box-muller在$U_1 = S$和$U_2 = \Theta / (2\pi)$上的输出。这两个数相互独立且服从均匀分布，所以这两个数相互独立且服从标准正态分布。
3. 一对被接受的概率是$\frac{\pi}{4}$，即圆盘面积除以正方形$(-1, 1)^2$的面积。圆心的概率为 0。配对的个数服从几何分布，期望为$\frac4\pi \approx 1.27$。
:::

::: solution exr:sim-control-optimal
该估计量使用$h(X) - b(c(X) - \mathbb{E}[c(X)])$，其均值为$\theta$。由@prop:jd-covariance-rules，其方差为$v(b) = \sigma^2 - 2b \operatorname{Cov}(h, c) + b^2 \operatorname{Var}(c)$。这是关于$b$的二次式，二次项系数为正，在$b^* = \operatorname{Cov}(h, c) / \operatorname{Var}(c)$处$v'(b) = 0$。于是
$$ v(b^*) = \sigma^2 - \frac{\operatorname{Cov}(h, c)^2}{\operatorname{Var}(c)} = \sigma^2 \Big( 1 - \frac{\operatorname{Cov}(h, c)^2}{\sigma^2 \operatorname{Var}(c)} \Big) = \sigma^2 (1 - \rho_{hc}^2) . $$
取$h(u) = e^u$和$c(u) = u$：分部积分得$\mathbb{E}[U e^U] = 1$，所以$\operatorname{Cov}(e^U, U) = 1 - \frac{e - 1}{2} = \frac{3 - e}{2} \approx 0.14086$。又$\operatorname{Var}(U) = \frac1{12}$，故$b^* = 6(3 - e) \approx 1.690$。还有$\sigma^2 = \frac{e^2 - 1}{2} - (e - 1)^2 \approx 0.24204$。所以$\rho_{hc}^2 = 0.14086^2 / (0.24204 / 12) \approx 0.984$，控制变量消除了 98.4% 的方差。
:::

::: solution exr:sim-antithetic-monotone
设$h$为递增的；递减情况与$-h$相同。对$(0, 1)$中的所有$u$和$v$，数$h(u) - h(v)$与$h(1 - u) - h(1 - v)$符号相反或均为零，因为$u \ge v$推出$1 - u \le 1 - v$。所以
$$ \big( h(u) - h(v) \big) \big( h(1 - u) - h(1 - v) \big) \le 0 . $$
令$u = U$，$v = V$，其中$V$是$U$的独立副本，然后取期望。展开乘积。由于$(U, 1 - U)$和$(V, 1 - V)$同分布且相互独立，四项之和为
$$ 2 \, \mathbb{E}[h(U) h(1 - U)] - 2 \, \mathbb{E}[h(U)] \, \mathbb{E}[h(1 - V)] = 2 \operatorname{Cov}\big(h(U), h(1 - U)\big) \le 0 . $$
所以 $\rho \le 0$。
:::

::: solution exr:sim-hastings
当$j \ne i$时，链从$i$到$j$的转移概率为$P(i, j) = Q(i, j) \, a(i, j)$。若$Q(i, j) = 0$，则$Q(j, i) = 0$，此时细致平衡等式两边都是 0。否则
$$ \pi(i) P(i, j) = \min\big( \pi(i) Q(i, j), \ \pi(j) Q(j, i) \big) , $$
因为$\pi(i) Q(i, j) \min(1, r) = \min(\pi(i) Q(i, j), \pi(i) Q(i, j) r)$成立，其中$r = \pi(j) Q(j, i) / (\pi(i) Q(i, j))$。当$i$和$j$互换时右边不变，所以$\pi(i) P(i, j) = \pi(j) P(j, i)$。对于$j = i$，无需检验。因此由@prop:detailed-balance-stationary，$\pi$是平稳分布。算法只在比值$\pi(j) / \pi(i)$中用到$\pi$，其中的常数因子会消去。当$Q$对称时，该规则就是@alg:metropolis的规则。
:::

::: solution exr:sim-importance
1. $\mathbb{E}\big[h(Y) f(Y) / g(Y)\big] = \int h(y) \frac{f(y)}{g(y)} g(y) \, dy = \int h f = \theta$。由@thm:variance-of-sum，
$$ \operatorname{Var}(\hat\theta) = \frac1n \Big( \int \frac{h^2 f^2}{g} - \theta^2 \Big) . $$
2. 取$g = h f / \theta$时，每一项都是常数$h f / g = \theta$，方差为 0。程序没法用这个$g$，因为$g$中含有未知量$\theta$。
3. $f(y) / g(y) = \exp\big(-\frac{y^2}{2} + \frac{(y - 4)^2}{2}\big) = e^{8 - 4y}$。单项的二阶矩为$\mathbb{E}[\mathbf{1}_{Y > 4} e^{16 - 8Y}]$。记$Y = 4 + W$，其中$W \sim \mathcal N(0, 1)$。它等于$e^{-16} \mathbb{E}[e^{-8W} \mathbf{1}_{W > 0}] = e^{-16} e^{32} (1 - \Phi(8))$，因为$e^{-8w} \varphi(w) = e^{32} \varphi(w + 8)$。所以单项的方差为$e^{16}(1 - \Phi(8)) - p^2 \approx 4.52 \cdot 10^{-9}$，标准差为$2.12 \, p$。相对半宽为 10% 需要$n = (1.96 \cdot 2.12 / 0.1)^2 \approx 1730$个样本。普通估计量需要$n \approx 3.84 / (p \cdot 0.01) \approx 1.2 \cdot 10^7$个，是它的七千倍。测试`TestImportanceTail`的结果与此相符。取$10^4$个样本时，重要抽样给出$3.206 \cdot 10^{-5}$，相对标准误为$0.022$。普通蒙特卡罗方法取$10^6$个样本时给出$3.4 \cdot 10^{-5}$，相对标准误为$0.18$。
:::

::: solution exr:sim-alias-split
当第 3 步或第 5 步确定了某一列的各元素时，称这一列已完成。要证明的是：未完成列的高度$h$之和等于这些列的个数。开始时总和为$\sum n p(i) = n$。第 3 步使$s$完成，并把$h(l)$降低$1 - h(s)$，所以总和减少$h(s) + (1 - h(s)) = 1$，而列的个数减少 1。

循环在 Small 或 Large 为空时结束，最多经过 $n$轮。若 Small 为空，则所有未完成的高度至少为 1，且总和等于其数量，因此它们全部等于 1。若 Large 为空，则所有高度均小于 1，且总和等于其数量，这只有在没有剩余列时才可能成立。因此第 5 步将概率 1 仅赋予高度为 1 的列。

对于这个定律：质量$h_0(j) = n p(j)$在值$j$处开始。每一轮中，若$j$是高列$l$，就把质量$1 - h(s)$移到列$s$的顶端，而$j$把其余质量留在自己的列中。因此表中$j$的总质量保持为$n p(j)$，采样器以概率$p(j)$给出$j$，正如@eq:sim-alias-law所述。

每一轮中，列$l$保留在两个列表之一里。因此最后一个$l$在第5步完成，把自身的值作为别名。所以至少有一列没有真正的别名，至多有$n - 1$列被拆分。
:::

::: solution exr:sim-randu-planes
1. 推导见@sec:sim-testing。由于$0 < u_k < 1$，和$9 u_k - 6 u_{k+1} + u_{k+2}$严格位于$-6$与$10$之间。因此$c \in \{-5, \dots, 9\}$。
2. 两个平行平面$\mathbf{n} \cdot \mathbf{x} = c$和$\mathbf{n} \cdot \mathbf{x} = c + 1$相距$1 / |\mathbf{n}|$，其中$\mathbf{n} = (9, -6, 1)$，且$|\mathbf{n}| = \sqrt{81 + 36 + 1} = \sqrt{118}$。
3. RANDU的完整周期把它的点均匀分布在每个平面上，各平面上的密度相同。因此平面$c$所占的份额与该平面在立方体内的面积成正比。对于立方体内的均匀点，$f_S(c)$等于该面积除以$|\mathbf{n}|$，所以各份额接近$f_S(c)$。总和$A = 9 U_0 - 6 U_1$的密度从$-6$处的0线性上升到0处的$\frac19$，然后保持为$\frac19$直到3，最后在9处下降到0。接着有$f_S(c) = \int_{c - 1}^{c} f_A$。因此$f_S(-5) = \int_{-6}^{-5} \frac{s + 6}{54} \, ds = \frac1{108} \approx 0.00926$和$f_S(2) = \frac19 \approx 0.1111$。检验测得的份额为$0.00936$和$0.1117$。
4. $(6 \cdot 2^{31})^{1/3} \approx 2344$。RANDU只用15个平面，远少于允许的上限，所以其间距$0.092$很大。对于这个模数，好的乘数会使三元组落在多得多的平面上，且这些平面彼此更近。
:::
