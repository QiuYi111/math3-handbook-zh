---
title: 泊松点过程
---

引言提示了两个性质：每个区域中的计数服从泊松分布，不相交区域中的计数相互独立。我们以此作为定义。分布$\operatorname{Poisson}(0)$是集中于$0$的点质量，而$\operatorname{Poisson}(\infty)$是集中于$\infty$的点质量。

::: definition def:ppp-poisson (泊松点过程)
设$\Lambda$是波兰空间$S$的博雷尔集上的σ-有限测度。若满足以下条件，则$S$上的点过程$N$是以$\Lambda$为强度的**泊松点过程**：

1. 对每个$A \in \mathcal{B}(S)$，$N(A) \sim \operatorname{Poisson}(\Lambda(A))$；
2. $N(A_1), \ldots, N(A_k)$对所有不相交的$A_1, \ldots, A_k \in \mathcal{B}(S)$都是独立的。
:::

::: lean def:ppp-poisson
:::

$\operatorname{Poisson}(m)$的均值是$m$，所以$\Lambda$是$N$的强度测度。在$\mathbb{R}^d$上，$\Lambda = \lambda \cdot \text{Lebesgue measure}$的过程是速率为$\lambda$的齐次泊松过程。

::: lemma lem:ppp-poisson-sum (独立泊松变量的和) {lean="none: this library has only finite sums, not countable sums and infinite means"}
设$Z_1, Z_2, \ldots$相互独立，$Z_j \sim \operatorname{Poisson}(m_j)$，$m_j \in [0, \infty]$。则$\sum_j Z_j \sim \operatorname{Poisson}\big(\sum_j m_j\big)$。
:::

::: proof
若某个$m_j = \infty$，则两边都是无穷。因此设所有$m_j$有限，并记$T_n = Z_1 + \cdots + Z_n$和$M_n = m_1 + \cdots + m_n$。由@prop:chf-sum和@prop:chf-table，$T_n$的特征函数是$\prod_{j \le n} \exp(m_j(e^{it} - 1)) = \exp(M_n(e^{it} - 1))$。这是$\operatorname{Poisson}(M_n)$的特征函数，因此由@thm:chf-uniqueness得$T_n \sim \operatorname{Poisson}(M_n)$。事件$\{T_n \le k\}$递减到$\{\sum_j Z_j \le k\}$，所以$\mathbb{P}(\sum_j Z_j \le k) = \lim_n \sum_{i=0}^{k} e^{-M_n} M_n^i / i!$。令$M = \lim M_n$。若$M < \infty$，极限是把$M$换成$M_n$后的和。若$M = \infty$，则对每个$k$它都是$0$，所以几乎必然有$\sum_j Z_j = \infty$。
:::

## 存在性与唯一性

::: theorem thm:ppp-existence (泊松点过程的存在性) {lean="none: the construction as a sum of independent mixed binomial processes is long and is not in Lean yet"}
设$\Lambda$是非空波兰空间$S$的博雷尔集上的σ-有限测度。

1. 存在一个强度为$\Lambda$的泊松点过程。
2. 所有强度为$\Lambda$的泊松点过程具有相同的分布。
3. 若$\Lambda(\{x\}) = 0$对每个$x \in S$成立，则几乎必然不存在两个过程点重合。
:::

::: proof
*第一步：有限质量的一块。* 设$B$是博雷尔集，$0 < \Lambda(B) < \infty$，并设$\mu = \Lambda(\cdot \cap B) / \Lambda(B)$。设$\kappa \sim \operatorname{Poisson}(\Lambda(B))$，并设$X_1, X_2, \ldots$服从分布$\mu$，且相互独立。它们的存在性由@cor:kext-existence的第1部分保证。设$N_B(A)$计数满足$X_i \in A$的$i \le \kappa$。设$A_1, \ldots, A_k$互不相交，其并为$B$，并设$n = n_1 + \cdots + n_k$。由@eq:ppp-multinomial，
$$ \begin{aligned} \mathbb{P}(N_B(A_1) = n_1, \ldots, N_B(A_k) = n_k) &= e^{-\Lambda(B)} \frac{\Lambda(B)^n}{n!} \cdot \frac{n!}{n_1! \cdots n_k!} \prod_{j=1}^{k} \Big(\frac{\Lambda(A_j)}{\Lambda(B)}\Big)^{n_j} \\ &= \prod_{j=1}^{k} e^{-\Lambda(A_j)} \frac{\Lambda(A_j)^{n_j}}{n_j!} . \end{aligned} $$ {#eq:ppp-split}
因子$\Lambda(B)^n$和$n!$相消，且$\Lambda(B) = \sum_j \Lambda(A_j)$。所以计数$N_B(A_j)$相互独立，分别服从$\operatorname{Poisson}(\Lambda(A_j))$。如果一组互不相交的集合没有覆盖$B$，加上$B$的剩余部分后就覆盖了。因此$N_B$是以$\Lambda(\cdot \cap B)$为强度的泊松点过程。

*第二步：合并所有部分。* 因为$\Lambda$是σ-有限的，$S$是质量有限且互不相交的博雷尔集$B_1, B_2, \ldots$的并。对每个满足$\Lambda(B_j) > 0$的$j$，按第一步构造$N_{B_j}$，其中所有$j$的变量都相互独立。这些变量仍取@cor:kext-existence的值，索引集可数。若$\Lambda(B_j) = 0$，令$N_{B_j} = 0$。设$N = \sum_j N_{B_j}$。它的点是所有部分的点。每一对“部分$j$”和“不超过该部分计数的数$i$”都可数，因此可以把所有点排成一个序列。另外，几乎必然有$N(B_1 \cup \cdots \cup B_n) < \infty$。所以$N$是点过程。

由@lem:ppp-poisson-sum，$N(A) = \sum_j N_{B_j}(A)$服从分布$\operatorname{Poisson}(\sum_j \Lambda(A \cap B_j)) = \operatorname{Poisson}(\Lambda(A))$。对互不相交的$A_1, \ldots, A_k$，所有变量$N_{B_j}(A_i)$都相互独立：$j$上由构造保证，$i$上由第一步保证。因此，对$i = 1, \ldots, k$的所有$j$，这些和在@thm:indep-grouping下相互独立。这就证明了第1部分。

*步骤3：唯一性。* 定义给出了不相交集合中计数的联合分布。因此，第2部分由@prop:ppp-law得出。

*第4步：点互不相同。* 设$\Lambda(C) < \infty$且$\varepsilon > 0$。对每个$x$，当$r \to 0$时，球$D(x, r)$满足$\Lambda(C \cap D(x, r)) \to \Lambda(C \cap \{x\}) = 0$。所以每个$x$是某个球$D$的中心，且$\Lambda(C \cap D) < \varepsilon$。空间可分，所以可数多个这样的球覆盖$S$。把它们切成互不相交的博雷尔集$D_1, D_2, \ldots$，并令$m_j = \Lambda(C \cap D_j) < \varepsilon$。如果$N$有两个点在$C$中重合，则某个$C \cap D_j$至少含两个点。对$Z \sim \operatorname{Poisson}(m)$，$\mathbb{P}(Z \ge 2) = 1 - e^{-m}(1 + m) \le 1 - (1 - m)(1 + m) = m^2$。因此$C$中出现重合的概率至多为$\sum_j m_j^2 \le \varepsilon \sum_j m_j = \varepsilon \, \Lambda(C)$。令$\varepsilon \to 0$，再让$C$取遍$n = 1, 2, \ldots$时的$B_1 \cup \cdots \cup B_n$。
:::

第一步本身也是一个算法。函数`PoissonNumber`通过反演从泊松分布中抽样。

::: algorithm alg:ppp-sample (抽取有限质量的泊松点过程) {lean="none: the proof that the method is correct rests on the existence of Poisson point processes, which is not in Lean yet"}
```go file=examples/P4/pointproc/pointproc.go region=sample
// Sample returns the points of a Poisson point process with an intensity
// measure of finite total mass m: a Poisson number of independent points,
// each drawn from the normalized intensity.
func Sample[P any](rng *rand.Rand, m float64, draw func(*rand.Rand) P) []P {
    pts := make([]P, PoissonNumber(rng, m))
    for i := range pts {
        pts[i] = draw(rng)
    }
    return pts
}
```
:::

::: figure fig:ppp-plane {fig=p4-ppp-plane width=1.0 panels=2}
在单位正方形上进行的一次泊松过程模拟，强度为$50$，使用numpy种子$5$。（a）点的位置。（b）网格的$25$个格子中的点数；这些点数相互独立，服从分布$\operatorname{Poisson}(2)$。
:::

::: example ex:ppp-nearest (最近的一次命中)
将伦敦的袭击视为平面上的齐次泊松过程，每平方千米的速率为$\lambda = 537/144 = 3.729$。固定一栋房屋，令$R$表示从这栋房屋到最近一次袭击点的距离。事件$R > r$表示一个面积为$\pi r^2$的圆盘内没有袭击点，因此$\mathbb{P}(R > r) = e^{-\lambda \pi r^2}$。对于$r = 0.5$公里，该概率为$e^{-2.929} = 0.0535$。平均距离为$\int_0^\infty e^{-\lambda \pi r^2} \, dr = 1/(2 \sqrt{\lambda}) = 0.259$公里。
:::

## 给定点的个数

::: proposition prop:ppp-conditional (给定点数时各点的分布) {lean="none: the law of the points given their number needs the existence construction, which is not in Lean yet"}
设$N$为强度是$\Lambda$的泊松点过程，设$0 < \Lambda(B) < \infty$和$n \ge 1$。在给定$N(B) = n$的条件下，限制$A \mapsto N(A \cap B)$服从$n$个相互独立的点的分布，每个点的分布为$\Lambda(\cdot \cap B) / \Lambda(B)$。
:::

::: proof
设$A_1, \ldots, A_k$为两两不相交的集合，其并集为$B$，并设$n_1 + \cdots + n_k = n$。式@eq:ppp-split的右边是$\mathbb{P}(N(A_1) = n_1, \ldots, N(A_k) = n_k)$，因为各计数相互独立且服从泊松分布。该事件是$\{N(B) = n\}$的子事件。因此其条件概率等于右边除以$e^{-\Lambda(B)} \Lambda(B)^n / n!$。再由@eq:ppp-split，该商等于对应于$\mu = \Lambda(\cdot \cap B) / \Lambda(B)$的多项式概率@eq:ppp-multinomial。任意一组两两不相交的集合，与$B$取交集后，再加上$B$中剩余的部分，就构成这样的列表。因此该结论可由@prop:ppp-law在概率$\mathbb{P}(\cdot \mid N(B) = n)$下推出。
:::

当$S = [0, \infty)$取为……，且$B = [0, t]$与$\Lambda = \lambda \, dx$取为指定形式时，这一结论化为@prop:mkv-order-statistics。

::: example ex:ppp-line (直线上的泊松过程)
设$N$是$[0, \infty)$上速率为$\lambda$的齐次泊松过程，并设$N_t = N([0, t])$。路径$t \mapsto N_t$递增、右连续且取有限值，并且几乎必然满足$N_0 = 0$。由@thm:ppp-existence的第3部分可知，几乎必然地，其跳跃大小均为$1$。对于不相交的区间，增量$N_t - N_s = N((s, t])$相互独立，其分布为$\operatorname{Poisson}(\lambda(t - s))$。因此，经一个零测集上的改动后，$(N_t)$按@def:mkv-poisson-process的定义是泊松过程。

反过来，设$(N_t)$是速率为$\lambda$的泊松过程，如P3所述，其跳跃时刻为$T_1 < T_2 < \cdots$。由于$\{T_n \le t\} = \{N_t \ge n\}$，$(N_t)$的分布决定了$(T_n)$的分布，从而决定了以$T_n$为点的点过程的分布。因此，跳跃时刻构成一个齐次泊松过程，并且对每个博雷尔集$A$，$\#\{n : T_n \in A\}$都服从泊松分布，而不仅限于区间。
:::

## 拉普拉斯泛函

下一个公式把关于泊松过程的陈述转化为简短的计算。

::: proposition prop:ppp-laplace (泊松过程的拉普拉斯泛函) {lean="none: the Laplace functional needs the existence construction and monotone limits, which are not in Lean yet"}
点过程$N$是以σ-有限强度$\Lambda$为强度的泊松点过程，当且仅当对每个可测的$f \colon S \to [0, \infty]$，
$$ \mathbb{E}\Big[\exp\Big(-\int f \, dN\Big)\Big] = \exp\Big(-\int (1 - e^{-f}) \, d\Lambda\Big) . $$ {#eq:ppp-laplace}
:::

::: proof
对$Z \sim \operatorname{Poisson}(m)$和$a > 0$有$\mathbb{E}[e^{-aZ}] = \sum_k e^{-m} (m e^{-a})^k / k! = \exp(-m(1 - e^{-a}))$。这对$m = \infty$也成立，此时两边都为$0$。设$N$服从泊松分布，设$f = \sum_j a_j \mathbf{1}_{A_j}$为简单函数，其中$A_j$互不相交且$a_j \in (0, \infty)$。各计数$N(A_j)$相互独立，所以
$$ \mathbb{E}\Big[\exp\Big(-\sum_j a_j N(A_j)\Big)\Big] = \prod_j \exp(-\Lambda(A_j)(1 - e^{-a_j})) = \exp\Big(-\int (1 - e^{-f}) \, d\Lambda\Big) . $$
对于一般的$f$，取简单函数$f_n \uparrow f$。由单调收敛定理，有$\int f_n \, dN \uparrow \int f \, dN$和$\int (1 - e^{-f_n}) \, d\Lambda \uparrow \int (1 - e^{-f}) \, d\Lambda$。由控制收敛定理，左边收敛，因为被积函数不超过$1$。这就证明了@eq:ppp-laplace。

反之，设$N$满足@eq:ppp-laplace。存在强度为$\Lambda$的泊松点过程，且具有相同的拉普拉斯泛函。因此由@prop:ppp-law可知，$N$具有该过程的分布。
:::

::: check chk:ppp-poisson
1. 设$N$是在$\mathbb{R}^2$上的速率为$2$的齐次泊松过程。求单位圆盘内无点且正方形$[2, 3]^2$中恰有一个点的概率。
2. 已知单位正方形中有这个过程的三个点，求这三个点都落在$[0, \frac12] \times [0, 1]$内的概率。
3. 设$\Lambda = 3 \delta_0$定义在$\mathbb{R}$上。描述强度为$\Lambda$的泊松点过程。@thm:ppp-existence的哪一部分不成立？
:::
