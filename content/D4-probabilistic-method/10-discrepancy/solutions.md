---
title: 答案与解法
---

## 自我检测

::: answer chk:dsc-opening
1. 集合$S_1$有3个点，因此$\chi(S_1)$是奇数，偏差至少为1。着色$\chi = (1, -1, 1, -1, -1)$得到$\chi(S_1) = 1$、$\chi(S_2) = -1$和$\chi(S_3) = 0$。所以$\operatorname{disc}(\mathcal{S}) = 1$。
2. 这个界保留两位小数是$\sqrt{200 \ln 200} = 32.55$。100个点的集合，其和可达100，所以该定理把可能的最大和缩小到不到三分之一。
3. 它用$\lvert S \rvert \le n$把$\exp(-2 s^2/(4 \lvert S \rvert))$换成$\exp(-s^2/(2n))$，这是对所有集合都成立的一个界。如果每个集合至多有$s$个点，同样的证明给出$\sqrt{2 s \ln(2m)}$（@exr:dsc-random-small-sets）。
:::

::: answer chk:dsc-hadamard
1. $H_4$的各行是$(1, 1, 1, 1)$、$(1, -1, 1, -1)$、$(1, 1, -1, -1)$和$(1, -1, -1, 1)$。所以$S_1 = \{1, 2, 3, 4\}$、$S_2 = \{1, 3\}$、$S_3 = \{1, 2\}$和$S_4 = \{1, 4\}$。
2. 步骤$H^{\mathsf T} \mathbf{1} = n e_1$中，第一列是$\mathbf{1}$，其和为$n$；其余各列都与第一列正交，所以和为0。这就得到@eq:dsc-hadamard-sum中的$(H x) \cdot \mathbf{1} = n x_1$。
3. $(3/4)^{100} \approx 3.2 \cdot 10^{-13}$。因此，100个点在100个点上的所有随机系统，除比例少于$3.2 \cdot 10^{-13}$的以外，偏差都大于$10/8$，即至少为2。
:::

::: answer chk:dsc-partial
1. $y = (0, 1, -1, 0)$。它有2个已着色点，即$\chi_1$和$\chi_2$不同的点，且$y(\{1, 2, 3\}) = 0$。
2. 取$\Delta = 5/2$时，@eq:dsc-box给出$B_1 = \lfloor 4/5 + 1/2 \rfloor = 1$和$B_2 = \lfloor -3/5 + 1/2 \rfloor = -1$，所以盒子是$(1, -1)$。把点1、2、3、4、5染成$+1$，把点6到10染成$-1$。于是$\chi(S_1) = 5 - 1 = 4$和$\chi(S_2) = 2 - 5 = -3$。
3. 上界是$4 \sqrt{100 \ln 20} = 69.2$，而@thm:dsc-random给出$\sqrt{200 \ln 2000} = 39.0$。这里随机上界更好。部分着色上界只有在$m/n$固定而$n$很大时，才在增长阶上占优，而且它只给部分点上色。
:::

::: answer chk:dsc-spencer
1. 第$j$轮有同样的$m$个集合，缩减为$P_j$，并且还有$n_j \le n \le m$个点。
2. 10轮之后至多剩下$0.9^{10} \cdot 1000 = 348.7$个点，所以至多348个。由于$0.9^{66} \cdot 1000 = 0.955 < 1$，第66轮之前没有点剩下，证明在66轮内结束。
3. $120 + 78 \sqrt{\ln 100} = 287.4$。@thm:dsc-random的界是$\sqrt{2 \ln(2 \cdot 10^8)} = 6.18$，小得多。斯宾塞的界阶数更好，但常数很大（@pit:dsc-constants）。
:::

::: answer chk:dsc-beck-fiala
1. 对$t = 1$，计数给出$2a \le p$，因此$a \le p/2 < p$，因为$p \ge 1$。定理说$\operatorname{disc}(\mathcal{S}) \le 1$。每个点最多属于一个集合，所以这些集合互不相交。把每个集合中的点交替着色，$+1, -1, +1, \dots$；于是每个和为0或1。
2. 这样的集合一开始不活跃，在$x(S) = 0$处也是。证明给出$\lvert \chi(S) \rvert < 2t$，因此至多为$2t - 1$。该集合至多有$t$个点，所以$\lvert \chi(S) \rvert \le \lvert S \rvert \le t$，这是对$t \ge 2$更好的上界。
3. 3个奇数之和是奇数，且$\lvert \chi(S) \rvert \le 3$。所以值为1或3。证明中的界$2t - 1 = 7$在这里没有作用。
:::

::: answer chk:dsc-hereditary
1. 对$J$的限制就是集合$J$。当$\lvert J \rvert$为偶数时其偏差为0，当$\lvert J \rvert$为奇数时为1。$J$的单点集合取值为1，因此$\operatorname{herdisc}(\mathcal{S}) = 1$。
2. 这里$H = 1$。$1/2$中的元素是$2^{-1}$的奇数倍，因此$J = \{1, 2\}$。限制就是集合$\{1, 2\}$，而$z = (1, -1, 0)$给出$z(S_1 \cap J) = 0$。然后$w' = w + z/2 = (1, 0, 0)$。当$k = 0$时，保持$x_1 = 1$，并以偏差至多1给$\{2, 3\}$着色，例如$x = (1, 1, -1)$。于是$x(S_1) - w(S_1) = 1 - 1 = 0$，所以$E(x, w) = 0 \le 3/2$。
3. 四组单点集合$\{1, 2\}$、$\{2, 3\}$、$\{3, 4\}$、$\{1, 3\}$、$\{2, 4\}$、$\{1, 4\}$；$\{1, 2, 3\}$、$\{2, 3, 4\}$；以及$\{1, 2, 3, 4\}$。即$4 + 6 + 2 + 1 = 13$。
:::

::: answer chk:dsc-algorithms
1. 对$c = 4 \sqrt{\ln 16}$我们有$c^2/16 = \ln 16$，所以$n \exp(-c^2/16) = n/16$，等号成立。且$c = 4 \sqrt{2.7726} = 6.66$。
2. 此时坐标$x_1$被固定，该集合变得紧。向量$(1, 0)$和$(1, 1)$张成$\mathbb{R}^2$，所以没有可走的方向了。点$(1, -1/2)$是多面体的顶点。
3. 第$\tau u$步与每个紧集对应的零一向量$v_i$正交，所以$x(S_i) = x \cdot v_i$不变。
:::

## 练习题

::: solution exr:dsc-subsets-four
设$[n]$的一个着色有$p$个点取$+1$，有$n - p$个点取$-1$。取$+1$的点集之和为$p$，取$-1$的点集之和为$-(n - p)$。所以偏差至少为$\max(p, n - p) \ge \lceil n/2 \rceil$。当$p = \lceil n/2 \rceil$时，每个和都在$-(n - p)$与$p$之间，所以每个$\lvert \chi(S) \rvert \le \lceil n/2 \rceil$。因此偏差为$\lceil n/2 \rceil$，而当$n = 4$时为2。
:::

::: solution exr:dsc-set-sums
这些和是$\chi(S_1) = 1 - 1 - 1 = -1$、$\chi(S_2) = -1 + 1 - 1 = -1$、$\chi(S_3) = 1 + 1 + 1 = 3$和$\chi(S_4) = -1 + 1 - 1 = -1$。所以$\operatorname{disc}(\mathcal{S}, \chi) = 3$。着色$(1, 1, -1, -1, 1, -1)$得到和$1, -1, 1, -1$，因此它的偏差为1。每个集合有3个点，所以每个和都是奇数，从不为0。
:::

::: solution exr:dsc-sylvester-four
$H_4$的各行是$(1, 1, 1, 1)$、$(1, -1, 1, -1)$、$(1, 1, -1, -1)$和$(1, -1, -1, 1)$。每列有4个元素$\pm 1$，所以其长度平方为4；任意两列恰好在2处相同，所以它们的点积为0。因此$H_4^{\mathsf T} H_4 = 4 I$。

这些集合是$S_1 = \{1, 2, 3, 4\}$、$S_2 = \{1, 3\}$、$S_3 = \{1, 2\}$和$S_4 = \{1, 4\}$。每个集合都有偶数个点，所以每个和都是偶数。若在$S_2$、$S_3$和$S_4$上和为0，则需要$x_3 = x_2 = x_4 = -x_1$，进而$\chi(S_1) = -2 x_1 \ne 0$。所以偏差至少为2。着色$(1, -1, -1, -1)$给出和$-2, 0, 0, 0$，所以偏差为2。定理给出的界为$\sqrt{4}/2 = 1$。
:::

::: solution exr:dsc-progression-count
在$[5]$中有5个单点集合。步长为1时有$4 + 3 + 2 + 1 = 10$个含2到5个点的等差数列。步长为2时有$\{1, 3\}$、$\{2, 4\}$、$\{3, 5\}$和$\{1, 3, 5\}$。步长为3时有$\{1, 4\}$和$\{2, 5\}$，步长为4时有$\{1, 5\}$。总数为$5 + 10 + 4 + 2 + 1 = 22$。满足$a < b$的集合$\{a, b\}$，是以$a$为首项、步长$b - a$、含2个点的等差数列。所以$n(n - 1)/2$个两点集合中的每一个都包含在$\mathcal{P}_n$中。
:::

::: solution exr:dsc-binary-numbers
$h(0.1) = 0.1 \log_2 10 + 0.9 \log_2 (10/9) = 0.469$和$h(0.2) = 0.2 \log_2 5 + 0.8 \log_2 (5/4) = 0.722$，保留三位小数。不等式$0.6 n - 1 > 0.469 n$即$0.131 n > 1$，所以$n > 7.63$，最小的$n$是8。在$\{-1, 1\}^{20}$中半径为2的球有$\binom{20}{0} + \binom{20}{1} + \binom{20}{2} = 1 + 20 + 190 = 211$个点。该界为$2^{20 h(0.1)} = 2^{9.38} \approx 666$，约为点数的三倍。
:::

::: solution exr:dsc-random-small-sets
沿用@thm:dsc-random的证明，取$t = \sqrt{2 s \ln(2m)}$。对非空集合$S$，Hoeffding 不等式给出：对$\sigma > 0$有$\mathbb{P}(\chi(S) \ge \sigma) \le \exp(-\sigma^2/(2 \lvert S \rvert)) \le \exp(-\sigma^2/(2s))$。取整数步长$\sigma = \lfloor t \rfloor + 1 > t$得到$\mathbb{P}(\lvert \chi(S) \rvert > t) < 2 e^{-t^2/(2s)} = 1/m$。对$m$个集合用并集界，即可完成证明。

当$m = 10^6$、$s = 100$时，界为$\sqrt{200 \ln(2 \cdot 10^6)} = 53.9$。对$n = 10^6$个点上的任意大小集合，@thm:dsc-random给出$\sqrt{2 \cdot 10^6 \ln(2 \cdot 10^6)} = 5387$，大一百倍。
:::

::: solution exr:dsc-binomial-lower
设 $p_i = \binom{n}{i} \alpha^i (1 - \alpha)^{n - i}$为 $0 \le i \le n$。这些数是正数，其和为 $(\alpha + 1 - \alpha)^n = 1$。对于 $i < n$，
$$ \frac{p_{i+1}}{p_i} = \frac{(n - i) \alpha}{(i + 1)(1 - \alpha)} , $$
而且当且仅当$i \le n \alpha - (1 - \alpha) = k - 1 + \alpha$时，这个值至少为1。因此，$p_{i+1} \ge p_i$适用于$i \le k - 1$，而$p_{i+1} < p_i$适用于$i \ge k$。于是，$p_k$是这些$n + 1$个数中最大的一个，且$p_k \ge 1/(n + 1)$。由于$\alpha^k (1 - \alpha)^{n - k} = 2^{n (\alpha \log_2 \alpha + (1 - \alpha) \log_2 (1 - \alpha))} = 2^{-h(\alpha) n}$，我们得到$\binom{n}{k} \ge 2^{h(\alpha) n}/(n + 1)$。

所以对于$\alpha \le 1/2$，@prop:dsc-binomial-sum给出的界在相差一个因子$n + 1$的范围内是正确的。指数中不能用比$h(\alpha)$小的数代替$h(\alpha)$。
:::

::: solution exr:dsc-hadamard-weak
仅由$(s + x_1)^2 \ge 0$，@eq:dsc-hadamard-sum推出$\lVert 2 A x \rVert^2 \ge n^2 - n$。$n$个平方$(2 (A x)_i)^2$中最大的一个至少等于平均值$n - 1$，所以存在某个集合满足$\lvert \chi(S_i) \rvert \ge \sqrt{n - 1}/2$。其次，$\sqrt{n - 1} \ge \sqrt{n} - 1$：当$n \ge 1$时，两边都不小于0，平方后得到$n - 1 \ge n - 2 \sqrt{n} + 1$，也就是$\sqrt{n} \ge 1$。当$H_8$时，由@thm:dsc-hadamard-lower得到$\operatorname{disc} \ge \sqrt{8}/2 = 1.41$。偏差是整数，所以至少为2。
:::

::: solution exr:dsc-disc-lindisc
$[n]$的着色满足$\chi([n]) \equiv n \pmod 2$，并且$\lvert \chi([n]) \rvert \le 1$可以取到。所以当$n$取偶数时$\operatorname{disc} = 0$，当$n$取奇数时$\operatorname{disc} = 1$。限制到$J$上时唯一可能的着色是$J$，其偏差为0或1；而由单点组成的集合$J$的偏差为1。所以$\operatorname{herdisc} = 1$。

对于$\operatorname{lindisc}$，设$w \in [-1, 1]^n$。和$\sum_j x_j$取遍所有值$-n, -n + 2, \dots, n$，而$\sum_j w_j$落在$[-n, n]$中。所以存在某个$x$满足$\lvert \sum_j (x_j - w_j) \rvert \le 1$，且$\operatorname{lindisc} \le 1$。当$n$为偶数时，得到$\operatorname{disc} = 0 < 1 = \operatorname{herdisc}$，并且由下一段得到$\operatorname{lindisc} = 1$。

设$S$是集合系统中的一个非空集合，其中有点$j_0 \in S$。对$j \ne j_0$，令$w_{j_0} = 0$，$w_j = 1$。对每个$x$，
$$ \sum_{j \in S} (x_j - w_j) = x_{j_0} + \sum_{j \in S, \, j \ne j_0} (x_j - 1) . $$
每一项$x_j - 1$都是0或$-2$，所以和是奇数，其绝对值至少为1。因此$\operatorname{lindisc}(\mathcal{S}) \ge 1$。
:::

::: solution exr:dsc-lindisc-start
设$x_j = w_j$，其中$w_j = \pm 1$。设$J_1$是满足$w_j = \pm 1/2$的$j$组成的集合。若$J_1$非空，取$\mathcal{S}|_{J_1}$的一个着色$z$，其偏差至多为$H$；当$j \in J_1$时令$w'_j = w_j + z_j/2$，否则令$w'_j = w_j$。则$w'_j \in \{-1, 0, 1\}$，且
$$ \Bigl\lvert \sum_{j \in S_i} (w'_j - w_j) \Bigr\rvert = \frac{\lvert z(S_i \cap J_1) \rvert}{2} \le \frac{H}{2} . $$
设$x_j = w'_j$，其中$w'_j = \pm 1$。设$J_0$是满足$w'_j = 0$的$j$组成的集合。若$J_0$非空，用$\mathcal{S}|_{J_0}$的一个着色给它着色，其偏差至多为$H$。则$\lvert \sum_{j \in S_i} (x_j - w'_j) \rvert = \lvert x(S_i \cap J_0) \rvert \le H$。合起来得$\lvert \sum_{j \in S_i} (x_j - w_j) \rvert \le H + H/2 = 3H/2$。这就是@thm:dsc-lindisc的证明中断言$k = 1$的情形。
:::

::: solution exr:dsc-lean-choose
```lean
import Mathlib.Data.Nat.Choose.Bounds
import Mathlib.Data.Nat.Choose.Sum
import Mathlib.Basic.Real.Basic
import Mathlib.Tactic

open Nat Finset

/-- A binomial coefficient is at most `n ^ k / k!`, over the reals. -/
example (n k : ℕ) : (n.choose k : ℝ) ≤ (n : ℝ) ^ k / (k ! : ℝ) := by
  exact_mod_cast Nat.choose_le_pow_div k n

/-- In the natural numbers, a binomial coefficient is at most `n ^ k`. -/
example (n k : ℕ) : n.choose k ≤ n ^ k :=
  Nat.choose_le_pow n k

/-- The sum of the binomial coefficients up to `k` is at most the sum of `n ^ i / i!`. -/
example (n k : ℕ) :
    (∑ i ∈ range (k + 1), (n.choose i : ℝ)) ≤ ∑ i ∈ range (k + 1), (n : ℝ) ^ i / (i ! : ℝ) := by
  apply sum_le_sum
  intro i _
  exact_mod_cast Nat.choose_le_pow_div i n

/-- The number of points of the Hamming ball of radius 2 in a cube of dimension 20. -/
example : ∑ i ∈ range 3, (20 : ℕ).choose i = 211 := by
  decide
```

该代码已用 Lean 4.36.0 和 Mathlib 检查过。当$k$接近$n/10$时，界$\binom{n}{k} \le n^k/k!$比@prop:dsc-binomial-sum弱。当$n = 20$和$k = 2$时，它给出$1 + 20 + 200 = 221$，接近计数211。
:::

::: solution exr:dsc-compute-walk
我们绘制该系统的随机种子是`RandomSystem(200, 200, 0.5, rng)`，PCG生成器的种子是$(2026, 1)$。换用其他种子会得到不同的数值。

1. 二十个随机着色，种子为$(s, 1)$（$s = 1, \dots, 20$），其偏差的平均值为$25.50$，最小18，最大42。@thm:dsc-random的界为$\sqrt{400 \ln 400} = 48.95$。
2. 贪心染色的偏差为18。
3. 最大次数为$t = 123$，浮动着色的偏差为123，低于它的界$2t - 1 = 245$。@thm:dsc-beck-fiala的界对稠密系统较弱，而该着色低于这个界。
4. 取$\gamma = 0.05$、种子取1到5的行走，对$\delta = \sqrt{200}/2$得到偏差16、19、14、16、19（平均值$16.80$），对$\delta = \sqrt{200}$得到17、19、21、21、13（平均值$18.20$），对$\delta = 2 \sqrt{200}$得到24、30、18、20、27（平均值$23.80$）。

$\delta$最小的行走平均表现最好，贪心着色与之接近。两者都约为@thm:dsc-random的界的三分之一。$\delta$较大时，各集合还没变紧之前和就能先增长，而$\delta = 2 \sqrt{200}$的平均值接近随机着色的平均值。
:::

::: solution exr:dsc-box-count-r
沿用@prop:dsc-box-count的证明，使用相同的集合$T$，所以$\lvert T \rvert \le 2^{cn}$。现在$\mathbb{E}[L] \le cn/r$，马尔可夫不等式给出$\mathbb{P}(B \notin T) \le \mathbb{P}(L \ge cn) \le 1/r$。因此至少有$(1 - 1/r) 2^n$种着色其盒子在$T$中。对于$r > 1$，这个数值为正，所以$T$非空。由抽屉原理，$T$中的某个盒子至少包含$(1 - 1/r) 2^n / 2^{cn} = (1 - 1/r) \, 2^{(1 - c) n}$种着色。对于$r = 2$，这等于$2^{(1 - c) n - 1}$。
:::

::: solution exr:dsc-partial-fifth
使用满足$\Delta = \lambda \sqrt{n}$的盒子，以及@lem:dsc-partial-general证明中的权重。那里对$\mathbb{E}[\log_2 (1/w(B_i))]$的界没有用到@eq:dsc-partial-condition，所以对$m$个集合求和至多为$n/10 = cn/2$，其中$c = 1/5$。由@prop:dsc-box-count，某个盒子至少包含$2^{0.8 n - 1}$种着色。

当$n \ge 13$时，我们有$0.078 n \ge 1.014 > 1$，所以$0.8 n - 1 > 0.722 n > h(0.2) n$。设$\chi_1$是盒子中的一个着色。由@prop:dsc-binomial-sum（取$\alpha = 1/5$），与$\chi_1$的汉明距离至多为$n/5$的着色最多有$2^{h(0.2) n}$个。盒子里的着色更多，所以盒中存在某个$\chi_2$满足$d_H(\chi_1, \chi_2) > n/5$。于是$y = (\chi_1 - \chi_2)/2$给超过$n/5$个点着色，并且对每个$i$都有$\lvert y(S_i) \rvert < \lambda \sqrt{n}$。
:::

::: solution exr:dsc-beck-fiala-lindisc
从$x = w$出发，按@thm:dsc-beck-fiala的证明来做。满足$w_j = \pm 1$的点一开始就固定不动。规则是：每个活跃集合满足$x(S) = w(S)$，这在开始时成立。计数$a(t + 1) \le tp$与$x$无关，所以齐次方程组有非零解$z \ne 0$，并且每一步移动都使活跃集合保持$z(S) = 0$。所以每一步之后规则仍成立，至多经过$n$步，$x$就是一个着色。

取一个集合$S$，以及它不再活跃的第一个时刻。在该时刻$x(S) = w(S)$。此后只有$S$的至多$t$个浮动点会变化，每个点的变化小于2。所以$\lvert \sum_{j \in S} (x_j - w_j) \rvert < 2t$。这对每个$w$都成立，且@eq:dsc-lindisc中的最大值能取到，所以$\operatorname{lindisc}(\mathcal{S}) < 2t$。

在限制$\mathcal{S}|_J$中，每个点至多属于$t$个集合。所以由@thm:dsc-beck-fiala得$\operatorname{herdisc}(\mathcal{S}) \le 2t - 1$，由@thm:dsc-lindisc得$\operatorname{lindisc}(\mathcal{S}) \le 4t - 2$。直接界更好：当$t \ge 2$时$2t < 4t - 2$；而当$t = 1$时，直接界的估计是严格的。
:::

::: solution exr:dsc-intervals
设$P_0 = 0$，假设$P_{k-1} \in [-1, 1]$。则$P_{k-1} - w_k \in [-2, 2]$。若$P_{k-1} - w_k \le 0$，令$x_k = 1$，于是$P_k = P_{k-1} - w_k + 1 \in [-1, 1]$。否则令$x_k = -1$，于是$P_k \in (-1, 1]$。所以每个$P_k$都落在$[-1, 1]$中。区间$\{a, \dots, b\}$有
$$ \sum_{j=a}^{b} (x_j - w_j) = P_b - P_{a-1} \in [-2, 2] . $$
所以对每个$w$和$\operatorname{lindisc}(\mathcal{S}) \le 2$，@eq:dsc-lindisc中的最小值至多为2。对于$w = 0$，区间$\{1\}$对每个$x$都满足$\lvert x_1 - w_1 \rvert = 1$，因此$\operatorname{lindisc}(\mathcal{S}) \ge 1$。
:::

::: hint exr:dsc-six
设$f(\lambda) = e^{-\lambda^2/2} (\lambda^2/\ln 2 + 6)$。其导数为$\lambda e^{-\lambda^2/2} (2/\ln 2 - \lambda^2/\ln 2 - 6) < 0$，所以$f$递减，且$f(2) = 1.59$。当$m = n$和$t = n_j/n \le 1$时，第$j$轮中@exr:dsc-partial-fifth的条件是$f(\lambda) \le t/10$。设$\lambda(t)$是$f(\lambda) = t/10$的根；则$\lambda(t) > 2$，且$\lambda(1) = 3.277$。第$j$轮使每个和增加不到$\lambda(t_j) \sqrt{n_j} = F(t_j) \sqrt{n}$，其中$F(t) = \lambda(t) \sqrt{t}$。

只要$n_j \ge 13$就继续做轮次。则$n_{j+1} \le 0.8 n_j$且$t_j \le 0.8^j$。取$u = \lambda^2$，关系式$\ln f = \ln t - \ln 10$给出$t \, du/dt = -1/(1/2 - 1/(u + 6 \ln 2))$，当$u \ge 4$时它至少为$-2.7$。所以$d(u t)/dt = u + t \, du/dt > 0$，并且$F$递增。计算机求和给出$\sum_{j \ge 0} F(0.8^j) = 36.33$。当剩下至多12个点时，任意给它们着色；这使每个和至多改变12。总和小于$36.33 \sqrt{n} + 12$，而当$n \ge 11$时它小于$40 \sqrt{n}$。
:::

::: hint exr:dsc-beck-fiala-matrix
从$x = w$开始做浮动着色。若$\sum_{j \in F} \lvert a_{ij} \rvert > 1$成立，就称行$i$是活跃的，其中$F$是浮动点集合，并让活跃行保持$(A (x - w))_i = 0$。活跃行的$\lvert a_{ij} \rvert$与$j \in F$之和大于$a$且至多为$p$，所以$a < p$，并且如@thm:dsc-beck-fiala的证明那样存在一步移动。某行不再活跃后，它的浮动点总权重至多为1，每个点的变化小于2。所以该行变化小于2。对定理，把这一做法用于关联矩阵除以$t$，取$w = 0$。于是$\lvert \chi(S) \rvert < 2t$[@beckfiala1981]。
:::
