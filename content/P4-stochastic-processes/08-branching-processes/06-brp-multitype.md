---
title: 几种类型
---

个体往往并不都一样。孩子不是成人，城里人遇到的人比村里人多。有多种类型的谱系用矩阵代替均值$m$。

::: definition def:brp-multitype (多型分支过程)
一个类型为$1, \ldots, d$的**多型分支过程**，对每种类型$i$，都有一个非负整数构成的随机向量$\xi^{(i)} = (\xi^{(i)}_1, \ldots, \xi^{(i)}_d)$的分布。类型为$i$的个体有$\xi^{(i)}_j$个类型为$j$的后代，并且与所有其他个体相互独立。行向量$Z_n \in \{0, 1, \ldots\}^d$统计第$n$代中各种类型的个体数。均值矩阵$M$的元素为$M_{ij} = \mathbb{E}[\xi^{(i)}_j]$，我们假设这些元素都是有限的。
:::

::: lean def:brp-multitype
:::

给定$Z_n = z$时，$Z_{n+1}$的均值是$zM$，因此起点固定时$\mathbb{E}[Z_n] = Z_0 M^n$。设$q_i$是从一个类型为$i$的个体出发的灭绝概率，并且
$$ f_i(s) = \mathbb{E}\Big[ \prod_{j=1}^d s_j^{\xi^{(i)}_j} \Big] , \qquad s \in [0, 1]^d . $$
第一代给出$\mathbb{P}(Z_{n+1} = 0 \mid Z_0 = e_i) = f_i(s)$，其中$s_j = \mathbb{P}(Z_n = 0 \mid Z_0 = e_j)$，而$e_i$是一个类型为$i$的个体。因此，取$f = (f_1, \ldots, f_d)$时，迭代序列$f_n(0)$递增到$q = (q_1, \ldots, q_d)$，与单一类型的情形相同。

有两处可能出问题。第一，某种类型可能永远不会出现在另一种类型的后代中。我们通过要求$M$是本原的来排除这种情况：某个幂$M^k$的每个元素都是正的。第二，每个个体几乎必然恰好有一个后代。这时谱系永远不会灭绝。我们称这样的过程为奇异的。

::: lemma lem:brp-perron (最大的特征值) {lean="none: the Perron-Frobenius theorem is not in Mathlib, which has only the definition Matrix.IsPrimitive"}
设$M$是非负元素的矩阵，并且是本原的。存在$\rho > 0$和正元素向量$u$，使得$Mu = \rho u$成立。矩阵$M$的每个特征值$\lambda$都满足$\lvert \lambda \rvert \le \rho$。
:::

::: proof
如果它在每个分量上都成立，记作 $x \ge y$。设 $\rho$ 是满足如下条件的最大数 $r$：存在某个 $x \ge 0$，使得 $Mx \ge r x$，且各分量之和为 1。由紧性，这样的数存在；而且它是正数：因为 $M$ 没有一行全为零，所以对某个 $r > 0$，$x = (\frac1d, \ldots, \frac1d)$ 成立。对这样的 $x = u$，置 $Mu \ge \rho u$。假如 $w = Mu - \rho u$ 不恒为零，那么在每个分量上都有 $M^k w > 0$。由 $y = M^k u > 0$，也就是每个分量上都有 $My > \rho y$，这与 $\rho$ 是最大数矛盾。所以 $Mu = \rho u$，从而 $u = \rho^{-k} M^k u > 0$。如果 $Mz = \lambda z$，其中复数 $z \ne 0$，那么由三角不等式可得 $M \lvert z \rvert \ge \lvert \lambda \rvert \lvert z \rvert$，所以 $\lvert \lambda \rvert \le \rho$。
:::

这是佩龙-弗罗贝尼乌斯定理的一部分[@seneta2006, 第一章]。数$\rho$代替了$m$，而$u_i$是类型为$i$的单个个体的值。总值$Z_n \cdot u = \sum_i Z_{n,i} u_i$平均以因子$\rho$增长。

::: proposition prop:brp-multitype (多类型情形的灭绝) {lean="none: the proof rests on the Perron-Frobenius theorem, which is not in Lean yet"}
设$M$为本原的，且该过程非奇异。若$\rho \le 1$，则对每种类型$i$，有$q_i = 1$。若$\rho > 1$，则对每种类型$i$，有$q_i < 1$。
:::

::: proof
*设$\rho > 1$。* 我们考察$f$在$(1, \ldots, 1)$附近的情形。设$\lvert x \rvert$是$x$各分量之和；若$\lvert \xi^{(i)} \rvert > K$，就把$\xi^{(i)}$换成$0$。由单调收敛，存在某个$K$，使得新的均值矩阵$M'$满足$M'u \ge r u$，其中某个$r > 1$。数$a_l \in [0, 1]$满足$1 - \prod_l (1 - a_l) \ge \sum_l a_l - \frac12 (\sum_l a_l)^2$。因此，当$\varepsilon > 0$和$s = (1, \ldots, 1) - \varepsilon u$都很小时，
$$ 1 - f_i(s) \ge \varepsilon (M'u)_i - \tfrac12 \varepsilon^2 K^2 \max_j u_j^2 \ge \varepsilon r u_i - \tfrac12 \varepsilon^2 K^2 \max_j u_j^2 \ge \varepsilon u_i . $$
这是$f(s) \le s$。由于$f$对每个变量都递增，并且有$0 \le s$，归纳法给出$f_n(0) \le s$，因此$q \le s$和$q_i \le 1 - \varepsilon u_i < 1$。

*设$\rho \le 1$。* 这时$Z_n \cdot u$是非负的超鞅，所以几乎必然收敛。它的取值在一个给定的界之下或者达到该界，因此从某个时刻起保持不变。若$\rho < 1$，它的均值$\rho^n \, \mathbb{E}[Z_0 \cdot u]$趋于$0$，这个常值就是$0$。设$\rho = 1$，并假设这个常数以正概率等于某个$c > 0$。

我们断言，对某个类型$j$，变量$\xi^{(j)} \cdot u$不是常值。它的均值是$(Mu)_j = u_j$。如果所有这些变量都是常值，那么取最小值的个体恰好有一个后代，而且该后代也取最小值。由于$M$是本原的，它的后代能到达每种类型，所以所有$u_i$都相等。于是每个个体都恰好有一个后代，过程就是奇异的。

满足 $z \cdot u = c$ 的 $z$ 所成的集合 $H$ 是有限集。从每个 $z \in H$ 出发，经过 $k$ 代之后，会以正概率出现命题的一个类型 $j$，因为 $M^k > 0$。在下一步，取值以正概率发生变化，因为相互独立的随机变量之和如果其每一项都不为常数，就不是常数。因此存在一个 $\varepsilon > 0$，使得从每个 $z \in H$ 出发，取值在 $k + 1$ 步之内以至少 $\varepsilon$ 的概率离开 $c$。由马尔可夫性，取值在 $c$ 停留 $l(k + 1)$ 步的概率至多为 $(1 - \varepsilon)^l$。因此它以概率 $0$ 永远停留，矛盾。
:::

::: example ex:brp-two-types (互相传染的两个群体)
设每个个体的后代数都是相互独立的泊松变量，均值分别为
$$ M = \begin{pmatrix} 0.9 & 0.6 \\ 0.2 & 0.5 \end{pmatrix} . $$
例如，类型1的个体会传染一个泊松人数的个体，均值为$1.5$，其中每个人独立地以概率$0.6$为类型1（@exr:dl-poisson-thinning）。特征多项式为$\lambda^2 - 1.4 \lambda + 0.33$，根为$1.1$和$0.3$。因此$\rho = 1.1 > 1$，并且$u = (3, 1)$。每种类型单独都会灭绝，因为$0.9 < 1$和$0.5 < 1$，但合在一起却能存活。类型2的个体平均只有$0.7$个后代，却仍能建立一条无限谱系。迭代给出$q_1 = 0.7909$和$q_2 = 0.9227$。长期来看，两种类型同样常见，因为$(1, 1) M = 1.1 \, (1, 1)$。
:::

最后一句用到了理论的另一半。若$\rho > 1$，$M$是本原的，且$v > 0$是满足$vM = \rho v$和$v \cdot u = 1$的行向量，那么$Z_n / \rho^n \to W v$几乎必然成立，其中$W \ge 0$是一个随机数。Kesten 和 Stigum 证明了：$\mathbb{P}(W > 0) > 0$当且仅当对所有$i, j$$\mathbb{E}[\xi^{(i)}_j \log^+ \xi^{(i)}_j] < \infty$成立[@kestenstigum1966]。我们不证明这一点。

::: pitfall pit:brp-primitive (不是本原的均值矩阵)
设每个个体的后代数都是相互独立的泊松变量，均值由$M = \begin{pmatrix} 1.2 & 0.3 \\ 0 & 0.5 \end{pmatrix}$给出。最大特征值是$1.2 > 1$，但类型2的个体只有类型2的后代，均值为$0.5$。因此$q_2 = 1$，而$q_1 < 1$。$M$的任何幂在左下角都没有正元素。若$M$不是本原的，单个的数$\rho$未必能决定所有类型的结局。
:::

::: check chk:brp-multitype
1. 类型1的个体有一个类型2的后代，类型2的个体以各为$\frac12$的概率有0个或2个类型1的后代。$M$是本原的吗？这个谱系会灭绝吗？
2. 在这个例子中，$q_1$和$q_2$哪个更大？先给出理由，再看答案。
3. 在$\rho > 1$的证明中，哪里用到了$u$只有正元素这一点？
:::
