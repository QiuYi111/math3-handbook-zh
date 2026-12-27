---
title: 鞅的极限
---

一条能存活的超临界谱系会趋于无穷大。它在时间$n$时的规模是否为$m^n$的阶？设$1 < m < \infty$。由@prop:mconv-branching，比值$W_n = Z_n / m^n$构成非负鞅，所以几乎必然收敛到极限$W$，且$\mathbb{E}[W] \le 1$。若该极限为正，则规模为$Z_n \approx W m^n$。最早几代留下一个随机因子，此后的增长都有规律。

@fig:brp-martingale以洛特卡分布为例说明了这一点。如果$\sigma^2 < \infty$，则$\mathbb{E}[W] = 1$和$\operatorname{Var}(W) = \sigma^2/(m(m - 1))$（@exr:mconv-branching-l2）。对于洛特卡分布，方差为$15.3$。一条谱系存活的概率为$0.1203$，所以在存活的条件下，$W$的均值为$1/0.1203 = 8.31$。一条存活的谱系平均比$m^n$大八倍。

::: figure fig:brp-martingale {fig=p4-brp-martingale width=1.0}
60条模拟谱系按洛特卡分布得到的比值$W_n = Z_n / m^n$。60代后仍存活的谱系用彩色表示，其余用灰色表示。彩色路径在开始时变化剧烈。40代以后，每条路径都几乎保持平稳，各自稳定在一个高度上。
:::

对于一类分布，$W$的分布是可以精确求出的。

::: example ex:brp-geometric-limit (几何分布后代的极限)
设 $p_k = (1 - r) r^k$（$k \ge 0$），其中 $\frac12 < r < 1$。均值为 $m = \frac{r}{1 - r} > 1$，且 $f(s) = \frac{1}{1 + m (1 - s)}$。如同 @ex:brp-geometric 中那样，我们考察 $1 - f$ 的倒数。这里 $\frac{1}{1 - f(s)} = 1 + \frac{1}{m (1 - s)}$，这样的 $n$ 步给出
$$ \frac{1}{1 - f_n(s)} = 1 + \frac1m + \cdots + \frac{1}{m^{n-1}} + \frac{1}{m^n (1 - s)} . $$
当$s = 0$且$n \to \infty$时，右边趋于$\frac{m}{m - 1}$。所以这条谱系存活的概率为$a = 1 - q = \frac{m - 1}{m}$，且$q = \frac1m$。

现在令 $u > 0$ 和 $s = e^{-u/m^n}$，使得 $f_n(s) = \mathbb{E}[e^{-u W_n}]$。则 $m^n (1 - s) \to u$，而由$W_n \to W$得
$$ \mathbb{E}[e^{-uW}] = 1 - \frac{1}{1/a + 1/u} = q + (1 - q) \, \frac{a}{a + u} . $$
最后的分数属于均值为$\frac1a$的指数分布。根据对@prop:brp-yaglom的多项式论证，这些均值确定了分布。所以$W = 0$以概率$q$成立；并且在存活的条件下，$W$服从均值为$\frac{m}{m - 1}$的指数分布。对于$m = 2$，一半的谱系会消亡，而存活谱系的规模约为$2^n$乘以一个均值为2的指数变量。第6章的Yule过程在连续时间下也有同类极限（@prop:ctq-yule）。
:::

但对其他分布，极限在存活的条件下可能为$0$。这时$m^n$就不是衡量规模的正确尺度。本节的定理恰好说明了这一点。它的条件只比均值有限略强。

::: theorem thm:brp-kesten-stigum (凯斯滕-斯蒂格姆定理) {lean="none: the Kesten-Stigum theorem is not in Mathlib and needs the spine method"}
设$1 < m < \infty$，并设$\log^+ x = \max(\log x, 0)$满足$\log^+ 0 = 0$。

1. 若$\mathbb{E}[\xi \log^+ \xi] < \infty$，则$\mathbb{E}[W] = 1$；而且当谱系存活时，几乎必然有$W > 0$。
2. 若$\mathbb{E}[\xi \log^+ \xi] = \infty$，则几乎必然有$W = 0$。
:::

**凯斯滕-斯蒂格姆定理**出自1966年[@kestenstigum1966]。我们采用莱昂斯、佩曼特尔和佩雷斯的证明[@lyonspemantleperes1995]。这个证明从另一种视角看谱系：从晚代的一个随机个体的视角。这样的个体更可能来自大家庭。

::: definition def:brp-size-biased (按规模偏倚的分布)
设 $0 < m < \infty$。后代分布 $(p_k)$ 的**按规模偏倚的分布**为
$$ \hat p_k = \frac{k p_k}{m} , \qquad k = 1, 2, \ldots $$
:::

::: lean def:brp-size-biased
:::

对于洛特卡分布$\hat p_1 = 0.184$和$\hat p_2 = 0.222$。按规模偏倚的分布的均值为$\mathbb{E}[\xi^2]/m = 3.37$。所以，如果从所有儿子中随机选一个，他父亲平均有$3.37$个儿子，而不是$1.15$个。

## 带主干的树

把一条谱系画成一棵树，如@fig:brp-opening所示，并给每个个体的子女排好顺序。设$\mathbb{P}$为这棵树的分布，设$\mathcal{F}_n$为截至第$n$代的σ-代数。现在构造另一棵随机树，其中有一条标记路径，称为主干（@fig:brp-spine）。

1. 初始个体$v_0$在主干上。
2. 主干上每个个体$v_j$的子女数服从按规模偏倚的分布。其中随机均匀选出一个，作为主干上的下一个个体$v_{j+1}$。
3. 其他个体的子女数都服从分布$(p_k)$。所有这些选择相互独立。

由于$\hat p_0 = 0$，主干永不终止。设$\mathbb{Q}$为忘记哪条路径被标记时这第二棵树的分布。

::: figure fig:brp-spine {fig=p4-brp-spine width=0.85}
一棵带主干的树，画到第4代为止。主干$v_0, v_1, \ldots, v_4$用彩色表示。个体$v_0, \ldots, v_3$有$\hat p$个子女，从主干上长出的灰色子树是普通的分枝树。
:::

::: lemma lem:brp-spine (测度变换) {lean="none: the proof needs the Galton-Watson tree and a change of measure on it, which Mathlib does not have"}
对每个$n$，当$A \in \mathcal{F}_n$时$\mathbb{Q}(A) = \mathbb{E}[W_n ; A]$。此外
$$ \mathbb{E}[W] = \mathbb{Q}\big( \liminf_n W_n < \infty \big) . $$
:::

::: proof
*密度。* 设$t$为一棵有限树，创始者之后至多有$n$代，设$c(v)$为$v$的孩子数。树的前$n$代以概率$\mathbb{P}(t) = \prod_v p_{c(v)}$分布在$v$（位于$n$之前的各代中的个体）上，记作$t$。对于第二棵树，还要固定脊线的末端$v_n$，它是$t$的第$n$代中的一员。这就确定了$v_0, \ldots, v_n$。在固定这条脊线的条件下，$t$的概率为
$$ \prod_{j=0}^{n-1} \hat p_{c(v_j)} \frac{1}{c(v_j)} \prod_{v \ne v_0, \ldots, v_{n-1}} p_{c(v)} = m^{-n} \, \mathbb{P}(t) , $$
因为$\hat p_k / k = p_k / m$。选取$v_n$有$Z_n(t)$种方式，所以$\mathbb{Q}(t) = Z_n(t) \, m^{-n} \, \mathbb{P}(t)$。这样的树有可数多棵，并且$\mathcal{F}_n$中的每个事件都是其中若干棵树的并集。

*在$\mathbb{Q}$下收敛。* 由第一部分可知，在$\mathbb{Q}$下，$W_n > 0$几乎必然成立。对于$A \in \mathcal{F}_n$，
$$ \mathbb{E}_{\mathbb{Q}}[1/W_{n+1} ; A] = \mathbb{P}(A \cap \{Z_{n+1} > 0\}) \le \mathbb{P}(A \cap \{Z_n > 0\}) = \mathbb{E}_{\mathbb{Q}}[1/W_n ; A] . $$
所以$1/W_n$在$\mathbb{Q}$下是非负超鞅，并且收敛（@prop:mconv-supermartingale）。因此$W_n$在$(0, \infty]$中收敛；并且在相差$\mathbb{Q}$的零测集的意义下，$\liminf_n W_n < \infty$与$\sup_n W_n < \infty$是同一个事件。

*均值。* 设$K > 0$，并设$B_n = \{W_j \le K \text{ for } j \le n\} \in \mathcal{F}_n$。则$\mathbb{E}[W_n ; B_n] = \mathbb{Q}(B_n)$。变量$W_n \mathbf{1}_{B_n}$不超过$K$。在$\mathbb{P}$下，它们几乎必然收敛到$W \mathbf{1}_{B}$，且$B = \{\sup_j W_j \le K\}$。所以$\mathbb{E}[W ; \sup_j W_j \le K] = \mathbb{Q}(\sup_j W_j \le K)$。令$K \to \infty$。在$\mathbb{P}$下，上确界几乎必然有限，并且左边趋于$\mathbb{E}[W]$。
:::

第一部分有它自己的用处。取$A = \{Z_n > 0\}$和变量$1/W_n$：对每个$m \in (0, \infty)$，它给出$\mathbb{P}(Z_n > 0) = \mathbb{E}_{\mathbb{Q}}[1/W_n] = m^n \, \mathbb{E}_{\mathbb{Q}}[1/Z_n]$。在均值给定时，带脊的树若生长缓慢，线存活得就更频繁。

于是问题“在$\mathbb{P}$下是否有$W = 0$？”变成了“在$\mathbb{Q}$下$W_n$是否无界？”从$\mathbb{Q}$可以看出答案：起决定作用的是脊线周围的大族。

::: proof (@thm:brp-kesten-stigum的证明)
设$X_j$为$v_{j-1}$的孩子数。在$\mathbb{Q}$下，$X_1, X_2, \ldots$独立同分布，服从$\hat p$。
$$ \mathbb{E}_{\mathbb{Q}}[\log X_1] = \sum_{k \ge 1} \frac{k p_k}{m} \log k = \frac1m \, \mathbb{E}[\xi \log^+ \xi] . $$
对 $c > 0$，将尾和公式（@prop:tail-formula）应用于 $(\log X_1)/c$ 的整数部分可得：若该均值有限，则 $\sum_n \mathbb{Q}(\log X_n > cn)$ 有限，否则为无穷。由 Borel 和 Cantelli 的两个引理，$\log X_n > cn$ 几乎必然只对有限多个 $n$ 成立，或对无穷多个成立。

*第二部分.* 均值是无穷的。生成$n$包含$v_{n-1}$的所有后代，因此$W_n \ge X_n / m^n$。对于每一个$c$，都存在无穷多个$n$满足$X_n > e^{cn}$，且在$c > \log m$条件下，这几乎必然地给出$\sup_n W_n = \infty$在$\mathbb{Q}$下成立。该引理给出$\mathbb{E}[W] = 0$。

*第一部分。* 均值为有限。第$n$代由$v_n$以及$X_j - 1$的$v_j$个兄弟姐妹的后代组成（$j = 1, \ldots, n$）。$v_j$的兄弟姐妹各自开启一条普通的线，在第$n$代平均留下$m^{n - j}$个后代。所以，在已知所有$X_j$的条件下，
$$ \mathbb{E}_{\mathbb{Q}}[W_n \mid X_1, X_2, \ldots] = m^{-n} + \sum_{j=1}^{n} (X_j - 1) \, m^{-j} \le B = 1 + \sum_{j=1}^{\infty} X_j \, m^{-j} . $$
取 $0 < c < \log m$。几乎必然地 $X_j \le e^{cj}$ 对所有大的 $j$ 成立，因此 $B < \infty$。对于 $b > 0$，Fatou引理给出 $\mathbb{E}_{\mathbb{Q}}[\liminf_n W_n ; B \le b] \le b$。所以 $\liminf_n W_n < \infty$ 几乎必然地在 $\{B \le b\}$ 上对每个 $b$ 成立，并且因此几乎必然成立。该引理给出 $\mathbb{E}[W] = 1$。

*生存时为正。* 设$r = \mathbb{P}(W = 0)$。由@eq:brp-property取$j = 1$，在已知$Z_1 = k$的条件下，极限$W$等于$\frac1m$乘以$k$个独立同分布的$W$之和。它等于$0$当且仅当所有这些副本都等于$0$，所以$r = \sum_k p_k r^k = f(r)$。由于$m > 1$，存在$p_k$满足$k \ge 2$；此时$f$是严格凸函数，方程$f(s) = s$在$[0, 1]$中至多有两个根$q$和$1$。由第一部分，$\mathbb{E}[W] = 1$排除了$r = 1$。所以$r = q$。事件$W = 0$意味着灭绝，而它的概率也是$q$，所以这两个事件在差一个零测集的意义下相等。
:::

::: example ex:brp-log-heavy (均值有限还不够)
设对$k \ge 3$有$p_k = \frac{C}{k^2 (\log k)^2}$，并设$p_0 = 1 - \sum_{k \ge 3} p_k$，其中$C > 0$是常数。均值为$C \sum_{k \ge 3} \frac{1}{k (\log k)^2} < \infty$；只要适当选取$C$，均值就大于 1，因为$k p_k \ge 3 p_k$可以同时满足$p_0 = \frac12$和$m \ge \frac32$。但$\mathbb{E}[\xi \log^+ \xi] = C \sum_{k \ge 3} \frac{1}{k \log k} = \infty$。所以即使存活，也有$Z_n / m^n \to 0$。均值$m^n$来自极大的家庭；这些家庭太罕见，以致单条线遇不到它们很多次。
:::

于是它小于$m^n$，但并不是按指数因子缩小：在每种情况下，几乎必然有$\frac1n \log Z_n \to \log m$，其中$1 < m < \infty$（@exr:brp-growth-rate）。

::: check chk:brp-martingale
1. 设$p_0 = \frac14$，$p_2 = \frac34$。求$\hat p$，并描述$\mathbb{Q}$下的树。
2. 在部分的证明中，我们在哪里用到$m > 1$？
3. @lem:brp-spine及其证明对每个$m \in (0, \infty)$都成立。当$m = 1$时，它说的是什么？请与@thm:brp-criticality比较。
:::
