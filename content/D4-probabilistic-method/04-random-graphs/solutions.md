---
title: 答案与解法
---

## 自我检测

::: answer chk:gnp-opening
1. 一共有$N = 6$对顶点，所以$G(4, 1/2)$没有边的概率是$2^{-6} = 1/64$。图$G(4, 3)$在3条边的$\binom{6}{3} = 20$个图中是均匀分布的，其中4个是三角形，所以概率是$1/5$。
2. 不，它是递减的。第一部分不需要单调性，因此适用。第二部分是针对递增性质的。将其两边角色互换后的证明，可得到关于递减性质的相同结论，其中包含$p = (m + \omega \sqrt{m})/N$。
3. 跳法是几何分布的：跳过前两对，取第三对，概率为$(1/2)^2 \cdot (1/2) = 1/8$。
:::

::: answer chk:gnp-monotone
1. “有度为0的顶点”是递减性质：删去边后，孤立顶点仍是孤立的。“有度恰好为1的顶点”两者都不是。空图没有，一条边时有，而$K_n$在$n \ge 3$时也没有。
2. 该事件是每一对都有$1/2 < U_e \le 3/4$，因此其概率为$(1/4)^3 = 1/64$。
3. 这里$\omega = 5$，$k = 5$，所以$\mathbb{P}_{0.05}(Q) \ge 1 - 2^{-5} = 31/32 \approx 0.969$。
:::

::: answer chk:gnp-subgraphs
1. $P_4$的子图中，平均每个顶点边数最多的是路径，比值为$1/2$、$2/3$和$3/4$。所以$m(P_4) = 3/4$，阈值是$n^{-4/3}$。
2. $K_{2,3}$有$d = 6/5$。4个顶点的子图最多有4条边，即4-圈，比值为1，顶点更少的子图更少。含全部5个顶点的真子图边数更少。所以$K_{2,3}$是严格平衡的，阈值是$n^{-5/6}$。
3. $m(K_4) = 3/2$，因此阈值是$n^{-2/3}$，而$n^{-1/2}$远高于它：是的，以高概率成立。$m(K_5) = 2$，所以$p = n^{-1/2}$处于阈值。由@rem:gnp-poisson-copies结合$c = 1$和$a_{K_5} = 120$，一个$K_5$出现的概率趋近于$1 - e^{-1/120} \approx 0.0083$。所以否。
:::

::: answer chk:gnp-connectivity
1. 这里 $c = 2$，极限是 $e^{-e^{-2}} \approx 0.873$。
2. 由@eq:gnp-isolated-moment与$r = 2$得$\mathbb{E}[X^{\underline{2}}] = n(n - 1)(1 - p)^{2n - 3}$。在$p = \ln n / n$处它为$n^2 e^{-2 \ln n + o(1)}$，其趋于1。
3. 用$q = 1 - p$：$C_2 = 1 - q = p$，$C_3 = 1 - q^2 - 2 C_2 q^2 = 1 - q^2 (1 + 2p) = 3p^2 - 2p^3$。
:::

::: answer chk:gnp-sparse
1. $\alpha(1/2) = 0.193$，$\alpha(0.9) = 0.00536$。取$\ln 10^6 = 13.8$，定理允许连通分量至多有约$71.5 K'$和$2577 K'$个顶点，对所有常数$K' > 1$都成立。
2. 对于$k = 2$，@eq:gnp-tree-components给出$n c e^{-2c}/2$。孤立边的平均值$\binom{n}{2} \frac{c}{n} (1 - c/n)^{2n - 4} \sim \frac{n}{2} c \, e^{-2c}$，结果相同。
3. 由@prop:gnp-cycles-poisson可知，4-圈的数量服从泊松极限分布，其期望为$2^4/8 = 2$，因此极限为$e^{-2} \approx 0.135$。
:::

::: answer chk:gnp-giant
1. $\beta_1 = 1 - e^{-2} = 0.8647$, $\beta_2 = 1 - e^{-1.7293} = 0.8226$, $\beta_3 = 1 - e^{-1.6452} = 0.8070$. 迭代值逐渐减小至 $\beta(2) = 0.7968$。
2. 当$c \le 1$时，对$\beta > 0$有$1 - e^{-c\beta} < c\beta \le \beta$，所以 0 是唯一的根。当$c = 1/2$时，$[0, 1]$内的唯一根是$\beta = 0$。
3. $\beta(3) = 0.9405$，因此大约$(1 - 0.9405) \cdot 10^6 \approx 59\,500$个顶点位于巨型连通分量之外。其中约$10^6 e^{-3} \approx 49\,800$个是孤立的，根据度数的泊松极限可得。
:::

::: answer chk:gnp-beyond
1. $A_z$只依赖于形如$\{z, x\}$、满足$x \in U \cup W$的数对。对于不同的$z$，这些数对组成的集合彼此不相交，且各边的指示量相互独立。
2. 该证明给出$z = 2^3 + 2^1 = 10$。最小的见证值也是 10：从 3 到 9 的每个数，在第 1 位或第 4 位上的数字是 1，或者在第 2 位上的数字是 0。
3. 极限为 0。对每个常数$c'$，当$n$很大时，$(\ln n + c)/n$小于$(\ln n + \ln \ln n + c')/n$。由@prop:gnp-monotone-coupling和@prop:gnp-hamilton，上极限至多为$e^{-e^{-c'}}$，而当$c' \to -\infty$时，这个上极限趋于 0。
:::

## 练习题

::: solution exr:gnp-isolated-mean
平均值为$n (1 - p)^{n - 1}$。其对数$\ln n + (n - 1) \ln(1 - p) = \ln n - (n - 1)p + O(np^2) = O((\ln n)^2 / n)$趋于 0，所以平均值趋于 1。当$n = 100$时它是$0.940$，当$n = 1000$时它是$0.983$。
:::

::: solution exr:gnp-pendant-triangle
$H$有 4 个顶点和 4 条边，所以$d(H) = 1$。三角形的密度为 1，其他所有子图的密度都更小，所以$m(H) = 1$。$H$是平衡的，但不是严格平衡的，因为三角形的密度与它相同。阈值为$n^{-1/m(H)} = 1/n$。
:::

::: solution exr:gnp-beta-two
从 1 开始迭代得到$0.8647, 0.8226, 0.8070, 0.8009, \dots$，最终稳定在$\beta(2) = 0.797$。因此大约有$0.797 \cdot 10^5 \approx 79\,700$个顶点位于巨连通分量中。
:::

::: solution exr:gnp-union-coupling
若$p = 1$，则$p' = 1$，且两个图都是完全图。否则，$r = 1 - (1 - p')/(1 - p)$落在$[0, 1]$中。一个数对不是并图的边，当且仅当它既不是第一个图的边，也不是第二个图的边，其概率为$(1 - p)(1 - r) = 1 - p'$。不同数对之间相互独立，因此并图服从$G(n, p')$的分布。并图包含$G(n, p)$，所以对$G(n, p)$成立的递增性质$Q$对并图也成立，从而有$\mathbb{P}_p(Q) \le \mathbb{P}_{p'}(Q)$。
:::

::: solution exr:gnp-bt-decreasing
若$G \in Q^c$且$G \subseteq G'$，则$G' \notin Q$，否则，由于$Q$是递减的，$G \in Q$。所以$Q^c$是递增的，并且因为$Q$非平凡，它也是非平凡的。设$p^*$为$Q^c$根据@thm:gnp-bollobas-thomason得到的阈值。由于$\mathbb{P}_p(Q) = 1 - \mathbb{P}_p(Q^c)$，当$p / p^* \to 0$时，$\mathbb{P}_p(Q) \to 1$，而当$p / p^* \to \infty$时，$\mathbb{P}_p(Q) \to 0$。
:::

::: solution exr:gnp-edges-poisson
边数$X$服从二项分布，试验次数为$N$，因此$\mathbb{E}[X^{\underline{r}}] = N^{\underline{r}} p^r$。这里$Np = a(1 - 1/n) \to a$，且$N^{\underline{r}} / N^r \to 1$，所以对每个$r$都有$\mathbb{E}[X^{\underline{r}}] \to a^r$。由@prop:gnp-factorial-moments可得泊松极限，其均值为$a$。
:::

::: solution exr:gnp-degree-one
一个顶点的度为 1 的概率是$(n - 1) p (1 - p)^{n - 2}$。这里$(n - 1)p = (1 + o(1)) \ln n$和$(1 - p)^{n - 2} = e^{-np + o(1)} = (1 + o(1)) \, e^{-c} / (n \ln n)$。因此其均值为$(1 + o(1)) \, n \ln n \, e^{-c} / (n \ln n) \to e^{-c}$。孤立顶点的平均个数为$n (1 - p)^{n - 1} = (1 + o(1)) \, e^{-c} / \ln n \to 0$。
:::

::: solution exr:gnp-gilbert-small
$n = 4$时的递推式给出以下各项$k = 1, 2, 3$：
$$ C_4 = 1 - q^3 - 3 C_2 q^4 - 3 C_3 q^3 = 1 - q^3 - 3p q^4 - 3(3p^2 - 2p^3) q^3 . $$
当$p = 1/2$时，该值为$1 - 1/8 - 3/32 - 3/16 = 19/32$。在 4 个标号顶点的 64 个图中，有 16 个是树。4 条边的 15 个图都是连通的：3 个顶点之间最多有 3 条边，两对顶点之间最多有 2 条边。再加上 5 条边的 6 个图和$K_4$，共有$16 + 15 + 6 + 1 = 38$个连通图，即$38/64 = 19/32$。
:::

::: solution exr:gnp-cycles-mean
长度为$k$的循环有$n^{\underline{k}} / (2k)$个，每个循环出现的概率为$p^k$。因此，长度为$k$的循环的平均个数至多为$c^k / (2k)$，所有循环的平均个数至多为$\sum_{k \ge 3} c^k / (2k) \le \sum_{k \ge 1} c^k / (2k) = \frac{1}{2} \ln \frac{1}{1 - c}$。当$c = 1/2$时，该上界为$0.347$。它对$n$不再按上述方式增长：循环出现的概率$c^k / n^k$与循环顶点的$n^k$种选择相互抵消，而$k$中的级数在$c < 1$时收敛。
:::

::: solution exr:gnp-components-count
@thm:gnp-connectivity的证明之后的段落指出，以高概率不存在顶点数在 2 到$n/2$之间的连通分量。在该事件下，每个连通分量要么是孤立顶点，要么顶点数超过$n/2$，且至多有一个连通分量很大。以高概率，孤立顶点少于$n$，因此存在大分量，其大小为$K = X + 1$，其中$X$是孤立顶点的个数。由@thm:gnp-isolated-poisson，$K - 1$依分布收敛到均值为$e^{-c}$的泊松分布。
:::

::: solution exr:gnp-star-threshold
事件$X \ge 1$是递增的。一个顶点的度至少为 3 的概率至多为$\binom{n - 1}{3} p^3 \le (np)^3/6$，所以当$n^{4/3} p \to 0$时，$\mathbb{E} X \le (n^{4/3} p)^3 / 6 \to 0$，而马尔可夫不等式给出$\mathbb{P}(X \ge 1) \to 0$。

现在令$n^{4/3} p \to \infty$。由单调性，可以减小$p$而不影响结论，还可以同时使$np \to 0$。此时，一个顶点的度至少为 3 的概率为$(1 + o(1))(np)^3/6$，因此$\mu = \mathbb{E} X \sim n (np)^3 / 6 \to \infty$。记$X = \sum_v I_v$。对$u \ne v$，在给定对$\{u, v\}$的条件下，指示量$I_u$和$I_v$相互独立。设$a_1$和$a_0$分别是$n - 2$次试验的二项计数至少为 2 和至少为 3 的概率。则
$$ \operatorname{Cov}(I_u, I_v) = p(1 - p)(a_1 - a_0)^2 \le p \, a_1^2 \le p (np)^4 . $$
所以$\operatorname{Var} X \le \mu + n^2 p (np)^4$，并且$\operatorname{Var} X / \mu^2 \le 1/\mu + 36 / (n^2 p) \to 0$，因为$n^2 p \ge n^{4/3} p$。切比雪夫不等式给出$\mathbb{P}(X = 0) \to 0$。阈值$n^{-4/3}$是$n^{-1/m}$，其中$m(K_{1,3}) = 3/4$，这与@thm:gnp-subgraph-threshold的预测一致。
:::

::: solution exr:gnp-unicyclic
一个有$k$个顶点和$k$条边的连通图是一棵生成树再加一条边，所以这样的图至多有$k^{k - 2} \binom{k}{2} \le k^k / 2$个。一个$k$元顶点集要成为这样的连通分量，必须有上述某个图出现，且离开该集合的$k(n - k)$个数对都不构成边。在$\binom{n}{k} \le n^k / k!$和$k! \ge (k/e)^k$下，这类连通分量的平均个数至多为
$$ \frac{n^k e^k}{k^k} \cdot \frac{k^k}{2} \cdot \frac{c^k}{n^k} \, e^{-ck} e^{ck^2/n} = \frac{1}{2} \big( c e^{1 - c} \big)^k e^{ck^2/n} . $$
对于$k \le \ln^2 n$，当$n$足够大时，最后一个因子至多为2。因此，这些连通分量中的顶点数的期望值至多为$\sum_{k \ge 3} k (c e^{1 - c})^k$，这是有限的，因为$c e^{1 - c} < 1$对$c \ne 1$成立。
:::

::: solution exr:gnp-rado-universal
1. 设$F$的顶点为$x_1, \dots, x_k$。把$x_1$映到任意一个顶点。当$x_1, \dots, x_j$都已映射时，令$U$为$x_{j + 1}$的邻居在已映射顶点中的像，令$W$为其余已映射顶点的像。围绕$(U, W)$的见证$z$是新的顶点，且与其他已映射顶点的邻接关系符合要求，所以把$x_{j + 1}$映到$z$。这个像诱导出$F$的一个副本。
2. 设$S$为有限集，$U$和$W$是$S$之外互不相交的有限集。对$(U, W \cup S)$在$R$中的一个见证位于$S$之外，也是$R - S$中的见证。
3. 对$(W, U)$在$R$中的一个见证，与$U$中的每个顶点都在补图中相邻，与$W$中的顶点都不相邻。因此补图是 Rado 图，由@prop:gnp-rado可知它与$R$同构。
:::

::: solution exr:gnp-sprinkling
由@exr:gnp-union-coupling，该并集服从$G(n, c/n)$的分布。固定满足假设性质的图$G_1 = G(n, p_1)$，令$L \ge 2 n^{2/3}$为其大连通分量中的顶点数；若$L < 2n^{2/3}$，则至多有一个大连通分量。大连通分量至多有$L / n^{2/3}$个，所以把它们分成两个非空组$A$和$B$的方法至多有$2^{L / n^{2/3}}$种。每组至少有$n^{2/3}$个顶点，所以$\lvert A \rvert \lvert B \rvert \ge n^{2/3} (L - n^{2/3}) \ge n^{2/3} L / 2$。这些数对不是$G_1$的边，且$G(n, p_2)$与$G_1$相互独立。因此，$A$与$B$之间没有一条是$G(n, p_2)$的边，其概率至多为$\exp(-p_2 n^{2/3} L / 2) = \exp(-L n^{-1/3} / (2 \ln n))$。对所有分法使用并集上界，大连通分量保持分离的概率至多为
$$ \exp\Big( \frac{L}{n^{2/3}} \Big( \ln 2 - \frac{n^{1/3}}{2 \ln n} \Big) \Big) \le \exp\Big( 2 \ln 2 - \frac{n^{1/3}}{\ln n} \Big) \to 0 . $$
若没有一种分法能使大连通分量保持分离，则$G(n, p_2)$的边把所有大连通分量连成一个。
:::

::: hint exr:gnp-evolution
Erdős 和 Rényi 证明，当$m \sim cn$满足$c > 1/2$时，$G(n, m)$的最大连通分量约有$G(c) \, n$个顶点，其中$1 - G(c) = \frac{1}{2c} \sum_{k \ge 1} \frac{k^{k - 1}}{k!} (2c e^{-2c})^k$。在$G(n, p)$中，这变成$p \approx 2c/n$，而@prop:gnp-models用的正是这个关系。这个和是树形连通分量中顶点所占的比例，它来自@eq:gnp-tree-components：把其中的$c$换成$2c$。取$t = 2c(1 - \beta)$时可以验证$t e^{-t} = 2c \, e^{-2c}$，从而得到$G(c) = \beta(2c)$。他们的方法统计树和恰含一个圈的连通分量，做法如@sec:gnp-sparse所示，并证明其余顶点构成一个连通分量。探索法直接找到巨连通分量；运行两次，还可证明它是唯一的。
:::

::: hint exr:gnp-bt-paper
该文考虑有限集$X$，它有$M$个元素，并考察$X$的子集组成的非平凡递增集族$\mathcal{A}$。随机子集$X_p$以概率$p$独立地取每个元素，且$\mathbb{P}(X_p \in \mathcal{A})$有一个阈值。证明与@lem:gnp-union中一样，利用独立副本的并集。对于图，$X$是$[n]$的$N$个数对组成的集合，$X_p$是$G(n, p)$的边集，$\mathcal{A}$是$Q$中各图的边集组成的集合。不需要在取同构时保持封闭。
:::

::: solution exr:gnp-connected-compute
依次取三种$p$的值，用生成器`rand.NewPCG(2026, 2)`和`Scan(1000, ps, 1000, Connected, rng)`，程序给出以下分数。

| $c$ | 估计 | $e^{-e^{-c}}$ |
| --- | --- | --- |
| $-1$ | 0.057 | 0.066 |
| $0$ | 0.372 | 0.368 |
| $1$ | 0.688 | 0.692 |

估计值的标准误差约为$0.008$、$0.015$和$0.015$，因此差异处于1000个样本的噪声范围内。测试`TestConnectedScan`会输出这些值，并检查每个值是否都在限值的0.05以内。
:::

::: solution exr:gnp-lean-apply
`G(V, p)`是`SimpleGraph V`上的测度`binomialRandom V p`，由随机对集`setBer(Sym2.diagSetᶜ, p)`定义。引理`binomialRandom_apply`把集合`S`的概率写成每对`e : Sym2 V`对应的一个伯努利分布之积。分布`Ber(¬ e.IsDiag, False, p)`以概率`p`取值`¬ e.IsDiag`，否则取值`False`。因此，对角对永远不会是边，其他每一对都以概率`p`独立地成为边，如@def:gnp-model所示。

```lean
import Mathlib.Probability.Combinatorics.BinomialRandomGraph.Defs

open MeasureTheory ProbabilityTheory unitInterval SimpleGraph

variable {V : Type*} [Finite V] (p : I)

/-- The probability of a set of graphs, by `binomialRandom_apply`. -/
example [Countable V] (S : Set (SimpleGraph V)) :
    G(V, p) S = Measure.infinitePi (fun e : Sym2 V ↦ Ber(¬ e.IsDiag, False, p))
      ((fun G e ↦ e ∈ G.edgeSet) '' S) :=
  binomialRandom_apply p S
```

该代码使用 Lean 4.36.0 和 Mathlib 进行了检查。
:::
