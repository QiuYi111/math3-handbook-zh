---
title: 答案与解法
---

## 自测

::: answer chk:brp-opening
1. 三条线都消失的概率为$(1 - s)^3$，因此是$1 - (1 - s)^3$。
2. 该均值计入了这些人和有$0$个儿子的其他人。因此它是 $1.1451/(1 - 0.4981) = 2.28$。
3. 所有超过1000个独立谱系都必须灭绝。其概率小于$0.88^{1000} < 10^{-55}$。
:::

::: answer chk:brp-criticality
1. 因为 $f(0) = 0$，所以 $q = 0$。个体数从不减少，且在几乎必然意义下 $Z_n \to \infty$。
2. 其值为 $q^{10} = 0.8797^{10} = 0.278$。
3. 若 $p_0 = 0$，链必须能够离开状态 $k$，这需要 $p_1 < 1$。若 $p_0 > 0$，该性质自动成立。
:::

::: answer chk:brp-critical
1. 概率约为 $\frac{2}{0.5 \cdot 200} = 0.02$，此时平均尺寸约为 50。
2. 展开 $f_n$：对 $k \ge 1$，有 $\mathbb{P}(Z_n = k \mid Z_n > 0) = \frac{1}{n+1} \big( \frac{n}{n+1} \big)^{k-1}$，这是一个几何分布。
3. 它是$1 - (1 - \mathbb{P}(Z_n > 0))^n \to 1 - e^{-2/\sigma^2}$。
:::

::: answer chk:brp-martingale
1. $\hat p_2 = 1$。脊线上的每个个体恰有两个孩子，下一个脊线个体的同胞开启一个普通谱系。
2. 对于$B < \infty$：数 $X_j$ 至多像 $e^{cj}$ 那样增长（其中 $c < \log m$），而这仅在 $\log m > 0$ 时可能。最后一步再次用到 $m > 1$。
3. 在$\mathbb{P}$下，$W_n = Z_n \to 0$几乎必然成立，因此在$\mathbb{Q}$下，$\mathbb{E}[W] = 0$和 $\liminf_n Z_n = \infty$ 也几乎必然成立。带脊线的树增长到无穷大。
:::

::: answer chk:brp-progeny
1. $S_3 = 2$占27种结果中的6种，所以$\mathbb{P}(N = 3) = \frac13 \cdot \frac{6}{27} = \frac{2}{27}$。这两棵树分别是路径树（概率为 $p_1^2 p_0 = \frac{1}{27}$）和有根节点与两个孩子组成的树（概率为 $p_2 p_0^2 = \frac{1}{27}$）。
2. 和 $h_0, \ldots, h_4$ 为 $0, -1, 1, 0, -1$。第一个最小值在 $r = 1$ 处，平移后为 $(2, -1, -1, 0, -1)$。
3. 事件$N = n$仅依赖于$\xi_1, \ldots, \xi_n$。对于$m > 1$，概率之和为$q < 1$。
:::

::: answer chk:brp-multitype
1. 不能：矩阵$M$的两行为$(0, 1)$和$(1, 0)$，其幂交替变化。偶数代构成一个子代数为0或2的临界过程，所以谱系必然灭绝。
2. $q_1 < q_2$。这些数服从泊松分布，且对每类孩子，类型1的均值都更大。因此对 $s \ne (1, 1)$，$f_1(s) < f_2(s)$；在 $s = q$处，这给出 $q_1 < q_2$。
3. 结论$q_i \le 1 - \varepsilon u_i < 1$对每个$i$都成立。
:::

::: answer chk:brp-epidemics
1. 是的，差值为$0.0008$，远低于上界。
2. 概率为 $1 - q^3 = 1 - 0.2032^3 = 0.992$。
3. 此时上界为常数$R_0 + R_0^2$，它不趋于$0$。
:::

## 练习题

::: solution exr:brp-one-quarter
$f(s) = \frac14 + \frac34 s^2 = s$的根是$\frac13$和$1$，所以$q = \frac13$。迭代值为$f_1(0) = \frac14$、$f_2(0) = \frac14 + \frac{3}{64} = \frac{19}{64} = 0.2969$和$f_3(0) = \frac14 + \frac34 \big( \frac{19}{64} \big)^2 = 0.3161$。
:::

::: solution exr:brp-moments
给定$Z_n$，变量$Z_{n+1}$的均值为$m Z_n$，方差为$\sigma^2 Z_n$。因此$\operatorname{Var}(Z_{n+1}) = \mathbb{E}[\sigma^2 Z_n] + \operatorname{Var}(m Z_n)$。由$Z_0 = 1$可得解为$\operatorname{Var}(Z_n) = \sigma^2 m^{n-1} (1 + m + \cdots + m^{n-1})$。对于洛特卡定律及$n = 10$，其均值为$3.88$，方差为$170.8$，标准差为$13.1$。大多数线都灭绝了，均值来自少数较大的项：给定$Z_{10} > 0$，其值为$3.88/0.1535 = 25.3$。
:::

::: solution exr:brp-lotka-mean
9999个男孩有$\sum_k k \cdot (\text{boys with } k \text{ sons}) = 11450$个儿子，因此平均值是$11450/9999 = 1.1451$。一个随机的男孩属于一个有$k$个儿子的家庭的概率是$\hat p_k$。所以，他平均有$\sum_k (k - 1) \hat p_k = \mathbb{E}[\xi^2]/m - 1 = 2.37$个兄弟。
:::

::: solution exr:brp-gf-criticality
1. 对于$s \le q$我们有$f_n(0) \le f_n(s) \le f_n(q) = q$，和$f_n(0) \to q$。对于$q < s < 1$，函数$f$是严格凸的，因为$q < 1$和$p_1 < 1$给出$f$中的一个带有$k \ge 2$的项。所以$f(s) < s$在$(q, 1)$上成立。因此$f_n(s)$递减至$f(x) = x$在$[q, s]$中的一个根，该根为$q$。
2. 对于$0 < s < 1$，$s^K \, \mathbb{P}(1 \le Z_n \le K) \le \sum_{k \ge 1} \mathbb{P}(Z_n = k) s^k = f_n(s) - f_n(0) \to 0$。
3. 它表明，在一个固定的后期时刻，中等规模出现的可能性很小，因此在生存概率上$Z_n \to \infty$。它并不排除路径在稀有时刻反复回到中等规模的情况。该定理通过瞬态性几乎必然地排除了这种情况。
:::

::: solution exr:brp-lotka-digits
我们得到$f(0.879) - 0.879 = 8.6 \cdot 10^{-5} > 0$和$f(0.880) - 0.880 = -4.3 \cdot 10^{-5} < 0$。函数$f(s) - s$是凸函数，在$q$和$1$处为$0$，因此在$[0, q)$上为正，在$(q, 1)$上为负。故得$0.879 < q < 0.880$。再取一个值$f(0.8795) - 0.8795 = 2.1 \cdot 10^{-5} > 0$，得$0.8795 < q < 0.880$，所以$q = 0.880$精确到三位数字。
:::

::: solution exr:brp-dwass-founders
*引理.* 恰好 $k$ 个$n$个循环移位，其部分和首次达到$-k$是在$n$。设$h_i$为部分和，将路径延伸至所有整数$i$，通过$h_{i+n} = h_i - k$。移位$r$是“良好”的，当且仅当$h_{r+n-l} > h_r - k$对$1 \le l < n$成立，即$h_{r-l} > h_r$。更早的值高出了$k, 2k, \ldots$，因此该移位是“良好”的，当且仅当$h_r$在$r$之前的所有值中均低于它们。该路径来自$+\infty$，趋向于$-\infty$，且每一步最多下降1。因此，对于每一个整数高度，恰好存在一个这样的位置$r$，即首次到达该高度的位置。若$r$是首次到达高度$a$的时间，则$r + n$是首次到达高度$a - k$的时间。因此，每个周期的$n$个位置中，恰好有$k$次首次到达。

*公式*。由$k$出发，列表的长度为$k + S_j - j$，经过$j$步后，因此$N$是首次出现$S_j - j = -k$的时刻。如同证明@prop:brp-dwass一样，$n$个事件$E_r$具有相同的概率，在事件$S_n - n = -k$上，其中恰好发生$k$个。所以$n \, \mathbb{P}(N = n) = k \, \mathbb{P}(S_n = n - k)$。
:::

::: solution exr:brp-borel-dual
由$q = e^{-m(1 - q)}$得$m' e^{-m'} = m q e^{-mq} = m e^{-m}$。由$f$的凸性，得$m' = m q = f'(q) < 1$。由@cor:brp-borel，
$$ \mathbb{P}(N = n \mid N < \infty) = \frac{(m e^{-m})^n n^{n-1}}{q m \, n!} = \frac{(m' e^{-m'})^n n^{n-1}}{m' \, n!} , $$
这就是$m'$的博雷尔定律。对于$m = 2$、$m' = 0.4064$，其均值是$\frac{1}{1 - m'} = 1.68$。
:::

::: solution exr:brp-vaccination
1. $1 - q = 0.797$ 和 $1 - q^3 = 0.992$。
2. 一个感染者仅会传染给易感人群，因此初始平均值为$R_0 (1 - v)$。对于$v \ge \frac12$，其最大值为1，一般情况下对于$v \ge 1 - \frac{1}{R_0}$也是如此。
3. 期望是 $1.4$。泊松分布的迭代公式给出 $q = 0.489$，因此概率为 $0.511$。
:::

::: solution exr:brp-two-schools
$cM$的最大特征值是$1.1 c$，因此该直线恰好在$c \le \frac{1}{1.1} = 0.909$处消失。当$a$代替$0.9$时，多项式$\lambda^2 - (a + 0.5) \lambda + 0.5 a - 0.12$在$1 - a - 0.5 + 0.5a - 0.12 = 0$处有较大的根为1，所以$a = 0.76$。对于$a \le 0.76$，在1处的值非负，且根的和至多为$1.26 < 2$，因此两个根均不超过1。
:::

::: solution exr:brp-infinite-variance
设$0 < s < t < 1$，设$g$为@lem:brp-iterates证明中的函数。在点$t$处对泰勒定理，且$f''$递增，得$f(s) \ge f(t) + f'(t)(s - t) + \frac12 f''(s) (t - s)^2$。设$t \uparrow 1$：$f(s) - s \ge \frac12 f''(s) (1 - s)^2$。由于$f(s) \ge s$，故也$\frac{1 - s}{1 - f(s)} \ge 1$，因此$g(s) \ge \frac12 f''(s)$。当$s \uparrow 1$时，此式趋于$\infty$，因为$\mathbb{E}[\xi(\xi - 1)] = \infty$。当$g \ge 0$且$f_j(0) \to 1$时，平均值$\frac1n \sum_{j < n} g(f_j(0))$趋于$\infty$。这就是$\frac{1}{n \mathbb{P}(Z_n > 0)} - \frac1n \to \infty$。在生存条件下给出的平均规模为$1/\mathbb{P}(Z_n > 0)$。
:::

::: solution exr:brp-kolmogorov-rate
现在$f'''$在$[0, 1)$上有界，由$\mathbb{E}[\xi(\xi-1)(\xi-2)]$。所以$f(s) = s + \frac{\sigma^2}{2}(1 - s)^2 + O((1 - s)^3)$和$\frac{1 - s}{1 - f(s)} = 1 + O(1 - s)$给出$g(s) = \frac{\sigma^2}{2} + O(1 - s)$。由定理$1 - f_j(0) = \mathbb{P}(Z_j > 0) = O(1/j)$适用于$j \ge 1$。因此$\frac{1}{\mathbb{P}(Z_n > 0)} = 1 + \sum_{j < n} g(f_j(0)) = \frac{\sigma^2}{2} n + O\big( 1 + \sum_{1 \le j < n} \frac1j \big)$。
:::

::: solution exr:brp-growth-rate
*上界。* 对于 $\varepsilon > 0$，马尔可夫不等式给出 $\mathbb{P}(Z_n > m^n e^{\varepsilon n}) \le e^{-\varepsilon n}$。对 $n$ 求和是有限的，因此由博雷尔-坎特elli定理的第一条引理得 $\limsup_n \frac1n \log Z_n \le \log m + \varepsilon$。

*下界。* 设 $m_K = \mathbb{E}[\min(\xi, K)]$，它趋近于 $m$，并取 $K$ 与 $m_K > 1$。截断过程具有有界的后代数量。由 @thm:brp-kesten-stigum 知，该过程的增长类似于正数倍的 $m_K^n$，除了其灭绝概率为 $q_K < 1$。若第 $j$ 代有 $k$ 个成员，则他们的 $k$ 截断分支相互独立，且每个分支都是真实分支的一部分。因此，在给定 $Z_j = k$ 的条件下，事件 $A = \{\liminf_n \frac1n \log Z_n < \log m_K\}$ 的概率至多为 $q_K^k$。故得 $\mathbb{P}(A \cap \{Z_n \to \infty\}) \le \mathbb{P}(A, Z_j \ge k) + \mathbb{P}(Z_j < k, Z_n \to \infty) \le q_K^k + \mathbb{P}(Z_j < k, Z_n \to \infty)$。设 $j \to \infty$，然后有 $k \to \infty$：该概率为 $0$。现在令 $K \to \infty$。
:::

::: solution exr:brp-general-epidemic
$p_k = \int_0^\infty e^{-x} e^{-R_0 x} \frac{(R_0 x)^k}{k!} \, dx = \frac{1}{1 + R_0} \big( \frac{R_0}{1 + R_0} \big)^k$是一个具有均值$R_0$和$f(s) = \frac{1}{1 + R_0 (1 - s)}$的几何规律。$f(s) = s$的根是$1$和$\frac{1}{R_0}$。因此，该过程在$R_0 > 1$中存活的概率为$1 - \frac{1}{R_0}$。对于$R_0 = 2$，这是$0.5$，而对立的是$0.797$。在这次流行病中，第一人感染无人的概率为$\frac13$，而对立的是$e^{-2} = 0.135$。数值$R_0$仅表示均值，风险则取决于整个分布规律。
:::

::: solution exr:brp-progeny-gf
1. 给定$\xi = k$，$N = 1 + N_1 + \cdots + N_k$，其中包含$N_i$个$N$的独立副本，以及$s^N = 0$适用于$N = \infty$和$s < 1$。因此得$G(s) = \sum_k p_k \, s \, G(s)^k$，且情形$s = 1$由连续性推出。设$G_n$为世代$0, \ldots, n$中成员数量的同一函数，在事件$Z_{n+1} = 0$上成立。则有$G_{n+1} = s f(G_n)$且满足$G_0 = s p_0 \ge 0$。若$x = s f(x)$且满足$x \in [0, 1]$，则有$G_0 = s f(0) \le x$，归纳可得$G_n \le x$。由于$G_n \uparrow G$，故有$G(s) \le x$。
2. $\xi$的条件，结合$\mu = \mathbb{E}[N] = \frac{1}{1 - m}$。若$V = \operatorname{Var}(N)$有限，则$V = m V + \sigma^2 \mu^2$，因此$V = \frac{\sigma^2}{(1 - m)^3}$。关于有限性，设$V_n$为$Z_0 + \cdots + Z_n$的方差。同样地，$V_{n+1} \le m V_n + \sigma^2 \mu^2$与$V_0 = 0$，因此对每个$n$有$V_n \le \frac{\sigma^2 \mu^2}{1 - m}$。由单调收敛性得$\mathbb{E}[N^2] < \infty$。
:::

::: solution exr:brp-watson
1. 设 $x = 1 - q > 0$ 和 $c = \mathbb{E}[\xi(\xi - 1)]$。在 1 之后继续 $f$ 由 $1 + m(s - 1) + \frac12 c (s - 1)^2$ 实现，如同证明 @lem:brp-iterates 所示。若 $q > 0$，则泰勒定理给出 $q = f(1 - x) = 1 - m x + \frac12 f''(\theta) x^2 \le 1 - mx + \frac12 c x^2$。因此 $(m - 1) x \le \frac12 c x^2$，并将它除以 $x$。对于 $q = 0$，用点 $s > 0$ 替代 $q$，并令 $s \downarrow 0$：$f(0) = 0 \le 1 - m + \frac12 c$。
2. 这里 $f''(s) = m^2 e^{-m(1 - s)} \ge m^2 e^{-m(1 - q)} = m^2 q$ 代表 $s \ge q$。同样的公式给出 $\varepsilon x \ge \frac12 m^2 q x^2$，所以
$$ \frac{2}{m^2} \le \frac{1 - q}{\varepsilon} \le \frac{2}{m^2 q} . $$
对于$s < 1$，值$e^{-m(1 - s)}$在$m$越大时越小，因此$q$随$m$减小。故对于$1 < m \le 2$，数$q$至少等于它在$m = 2$时的值$0.2032$。右不等式现在给出$1 - q \to 0$为$\varepsilon \downarrow 0$。所以两个界限都趋近于2。
3. $c = \sigma^2 + m^2 - m = 2.7107$，且上界为$0.107$。真值为$0.120$。因此该名称存活的概率约为八分之一，而根号1将其隐藏。
:::

::: solution exr:brp-dying-lines
1. 一棵有限树 $t$ 的概率为 $\prod_v p_{c(v)}$。节点个数为 $1 + \sum_v c(v)$，因此 $\prod_v q^{c(v) - 1} = q^{-1}$。故在灭绝条件下，$t$的概率为 $\frac1q \prod_v p_{c(v)}$，即 $\prod_v p_{c(v)} q^{c(v) - 1}$。数值 $p_k q^{k-1}$ 满足某种规律，因为 $f(q)/q = 1$，其生成函数为 $f(qs)/q$。因此所有有限树都具有该分支过程的概率，且几乎必然灭绝，因为这些概率之和为 1。
2. 平均值是 $f'(q)$。凸函数 $f(s) - s$在 $q$ 和 $1$ 处为 $0$，在两者之间为负，且是严格凸的，因此 $f'(q) < 1$。对于洛特卡定律 $f'(q) = 0.871$。
3. 他们看起来像是每个家庭平均有$0.871$个儿子，且更多男性没有儿子：$p_0/q = 0.566$而不是$0.498$。从这样的记录中可以推断，所有名字都将灭绝。
:::

::: solution exr:brp-compute
迭代得到$q = 0.879662$。使用种子1和上限1000进行模拟，有88061条线灭绝，占比为$0.8806$。它应接近$\mathbb{P}(Z_{50} = 0) = f_{50}(0) = 0.8796$，比$q$仅少$0.0001$。该比例的标准差为$\sqrt{0.8796 \cdot 0.1204/10^5} = 0.0010$，而该比例恰好处于一个标准差之外。在到达第50代之前，程序因超过上限停止了10247条线。其中每条线的灭绝概率都小于$q^{1000} < 10^{-55}$，因此上限没有任何影响。
:::

::: solution exr:brp-lean-chord
写出$s = (1 - s) \cdot 0 + s \cdot 1$，并使用`ConvexOn`定义中的不等式。

```lean
import Mathlib

theorem below_chord (f : ℝ → ℝ) (hf : ConvexOn ℝ (Set.Icc 0 1) f)
    {s : ℝ} (hs : s ∈ Set.Icc (0 : ℝ) 1) :
    f s ≤ (1 - s) * f 0 + s * f 1 := by
  have h := hf.2 (x := 0) (y := 1) (by simp) (by simp)
    (sub_nonneg.2 hs.2) hs.1 (by ring)
  simpa [smul_eq_mul] using h
```
:::
