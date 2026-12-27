---
title: Lévy构造
---

从一个正态变量$Z$开始，令$B(0) = 0$，$B(1) = Z$。用直线连接这两点。现在在$t = \frac12$处加一个点：两个端点的均值加一个正态修正项。然后对$\frac14$和$\frac34$做同样的事，依此类推，每增加一层，修正项缩小为原来的1/$\sqrt{2}$。@fig:brown-levy从 numpy 随机种子$3$开始，运行六层。

::: figure fig:brown-levy {fig=p3-brown-levy width=1.0 panels=6 cols=3}
Lévy构造，numpy 随机种子为$3$。面板$n$用彩色画出第$n$层的折线；从面板$1$起，底下用灰色虚线画出第$n - 1$层的折线。每一层保留原有的点，并在每个中点加一个点：相邻两点的均值加上一个独立正态修正项，其方差为$2^{-(n+1)}$。
:::

中点法则源于协方差的计算。如果$B$是布朗运动，则
$$ \operatorname{Cov}\big(B_{1/2} - \tfrac12 B_1, B_1\big) = \tfrac12 - \tfrac12 = 0 , \qquad \operatorname{Var}\big(B_{1/2} - \tfrac12 B_1\big) = \tfrac12 - \tfrac12 + \tfrac14 = \tfrac14 . $$
所以$B_{1/2} = \frac12 B_1 + Y$，其中$Y \sim N(0, \frac14)$与$B_1$独立。Lévy把这个过程反过来：先抽取$B_1$，再抽取$Y$，然后在每个中点依此类推@levy1948。

## Schauder函数

设$D_n = \{k 2^{-n} : 0 \le k \le 2^n\}$为$[0, 1]$中第$n$级的二进点。

::: definition def:brown-schauder (舒尔函数)
$[0, 1]$上的**Schauder 函数**为$s_0(t) = t$，以及当$n \ge 1$、$k$为奇数且$1 \le k < 2^n$时的帐篷函数$s_{n,k}$。帐篷函数$s_{n,k}$在$\big[(k-1) 2^{-n}, (k+1) 2^{-n}\big]$外取值为$0$，在该区间的每一半上为线性，且在其中心$k 2^{-n}$处的值为$2^{-(n+1)/2}$。
:::

@fig:brown-schauder画出了前三个层级。第$n$级的帐篷内部互不相交，且每个帐篷的峰值位于$D_n \setminus D_{n-1}$中的一点。

::: figure fig:brown-schauder {fig=p3-brown-schauder width=1.0 panels=3}
前几级的 Schauder 函数。（a）$s_0(t) = t$和高度为$2^{-1}$的帐篷$s_{1,1}$。（b）高度为$2^{-3/2}$的帐篷$s_{2,1}$和$s_{2,3}$。（c）第$3$级的四个帐篷，高度为$2^{-2}$。
:::

设$Z_0$和$Z_{n,k}$为相互独立的$N(0, 1)$变量，并定义
$$ F_0(t) = Z_0 \, s_0(t) , \qquad F_n(t) = \sum_{k \text{ odd}} Z_{n,k} \, s_{n,k}(t) \quad (n \ge 1) . $$ {#eq:brown-levy-series}
部分和$P_N = F_0 + \cdots + F_N$是@fig:brown-levy中第$N$级的多边形。事实上，$F_n$在$D_{n-1}$上为零，并在$D_n$的点之间为线性。在$d = k 2^{-n}$处（$k$为奇数），它向两个邻点的平均值加上$2^{-(n+1)/2} Z_{n,k}$。每个$P_N$都是独立高斯项的和，因此$\operatorname{Cov}\big(P_N(s), P_N(t)\big) = \sum_e e(s) \, e(t)$是 Schauder 函数$e$直到第$N$级之和。图@fig:brown-schauder的程序检查：直到第$14$级时，该和在两组时刻上与$\min(s, t)$的差不超过$10^{-3}$。

::: algorithm alg:brown-levy (Lévy 在二进网格上的构造)
```go file=examples/P3/brownian/brownian.go region=levy
// LevyPath runs Lévy's construction on [0, 1] up to the given level. The
// result holds B(k 2^-level) for k = 0, ..., 2^level. Level 0 sets B(0) = 0
// and B(1) = Z. Passing from level n to n + 1 puts at each new midpoint the
// mean of the two neighbours plus an independent N(0, 2^-(n+2)) correction.
func LevyPath(rng *rand.Rand, level int) []float64 {
    m := 1 << level
    b := make([]float64, m+1)
    b[m] = rng.NormFloat64()
    for n, gap := 0, m; n < level; n, gap = n+1, gap/2 {
        sd := math.Sqrt(math.Ldexp(1, -(n + 2)))
        for l := 0; l < m; l += gap {
            mid := l + gap/2
            b[mid] = (b[l]+b[l+gap])/2 + sd*rng.NormFloat64()
        }
    }
    return b
}

```
:::

该算法需要$2^L$次正态抽样，生成第$L$级网格需要$O(2^L)$步。每个新层级细化上一层级所画的路径，旧值保持不变。

## 级数的收敛性

::: proposition prop:brown-gaussian-tail (高斯尾界)
设 $Z \sim N(0, 1)$ 且 $\varphi(x) = e^{-x^2/2} / \sqrt{2\pi}$。对 $x > 0$，
$$ \mathbb{P}(Z \ge x) \le \frac{\varphi(x)}{x} . $$
:::

::: proof
对于$u \ge x$我们有$u/x \ge 1$，所以$\mathbb{P}(Z \ge x) = \int_x^\infty \varphi(u) \, du \le \int_x^\infty \frac{u}{x} \varphi(u) \, du = \frac{\varphi(x)}{x}$。
:::

::: theorem thm:brown-levy-construction (Lévy 的构造)
几乎必然地，级数$\sum_{n \ge 0} F_n(t)$（即@eq:brown-levy-series）在$[0, 1]$上一致收敛。其和$B(t)$是$[0, 1]$上的布朗运动：$B$是$[0, 1]$上的高斯过程，均值为$0$，协方差为$\min(s, t)$，且每条路径连续。
:::

::: proof
第一步：二进点上的值。我们用关于$n$的归纳法证明：$P_n$在第$n$级的$2^n$个区间上的增量相互独立，服从分布$N(0, 2^{-n})$。当$n = 0$时，唯一的增量是$Z_0$。设$n \ge 1$，取$d = k 2^{-n}$使$k$为奇数，并设$d_\pm = d \pm 2^{-n}$。令$X = \frac12\big(P_n(d_+) - P_n(d_-)\big)$（即第$n - 1$级一个增量的一半），并令$Y = 2^{-(n+1)/2} Z_{n,k}$。则$X$和$Y$独立，且都服从分布$N(0, 2^{-(n+1)})$。两个新增量为
$$ P_n(d) - P_n(d_-) = X + Y , \qquad P_n(d_+) - P_n(d) = X - Y . $$
第$n$级的所有增量直至第$n$级都是独立正态变量的线性组合，因此构成高斯向量。每个增量的方差为$2 \cdot 2^{-(n+1)} = 2^{-n}$。来自同一$d$的两个增量协方差为$\operatorname{Var} X - \operatorname{Var} Y = 0$，来自不同$d$的增量使用独立的变量对$(X, Y)$。由@prop:lind-uncorrelated-independent可知它们相互独立。由于对$m > n$有$F_m = 0$在$D_n$上成立，因此在$D_n$上的值不再改变。所以由@prop:brown-increments可知，二进点上的极限$B$具有布朗运动的有限维分布。

第二步：一致收敛。第$n$级的帐篷内部互不相交，因此$\sup_t \lvert F_n(t) \rvert = 2^{-(n+1)/2} M_n$，其中$M_n = \max_k \lvert Z_{n,k} \rvert$，是$2^{n-1}$个变量的最大值。由@prop:brown-gaussian-tail，取$x = 2\sqrt{n}$，
$$ \mathbb{P}\big(M_n > 2\sqrt{n}\big) \le 2^{n-1} \cdot 2 \, \frac{\varphi(2\sqrt{n})}{2\sqrt{n}} = \frac{(2 e^{-2})^n}{2\sqrt{2\pi n}} . $$
由于$2e^{-2} < 1$，这些数之和有限。由 Borel-Cantelli 第一引理（P1，@thm:borel-cantelli-first），几乎必然地，对所有充分大的$n$有$M_n \le 2\sqrt{n}$。于是对充分大的$n$有$\sup_t \lvert F_n(t) \rvert \le 2\sqrt{n} \, 2^{-(n+1)/2}$，且这些界之和有限。由 Weierstrass M 判别法（N3，@prop:nsp-m-test），级数一致收敛，连续函数之和连续。在该结论不成立的零测集上，令$B = 0$。

第三步：所有时刻。设$0 \le t_1 < \cdots < t_m \le 1$，并选取二进点$t_i^{(j)} \to t_i$，使$j \to \infty$。由第一步，向量$V_j = \big(B(t_i^{(j)})\big)_i$的特征函数为$\exp\big(-\frac12 \sum_{i,l} u_i u_l \min(t_i^{(j)}, t_l^{(j)})\big)$。由路径的连续性，几乎必然地$V_j \to V = \big(B(t_i)\big)_i$。所以$e^{i \langle u, V_j \rangle} \to e^{i \langle u, V \rangle}$，且这些变量都有界，界为$1$。由控制收敛定理（N6，@thm:mct-dominated）得$\mathbb{E} e^{i \langle u, V \rangle} = \exp\big(-\frac12 \sum_{i,l} u_i u_l \min(t_i, t_l)\big)$。所以$V \sim N(0, \Sigma)$，其中$\Sigma_{il} = \min(t_i, t_l)$。
:::

为得到$[0, \infty)$上的全部，取$[0, 1]$上的独立副本$B^{(0)}, B^{(1)}, \ldots$，并对满足以下条件的$t = k + r$：$k$为整数且$0 \le r < 1$，令
$$ B_t = B^{(0)}(1) + \cdots + B^{(k-1)}(1) + B^{(k)}(r) . $$
路径连续，因为在每个整数点$k$处，副本$B^{(k)}$从$0$开始。任何划分的各段上的增量都是独立副本的增量之和，所以由@prop:brown-increments可知$B$是布朗运动。因此布朗运动存在。

## 维纳测度

设$C = C[0, \infty)$为连续函数$w : [0, \infty) \to \mathbb{R}$的集合，设$\mathcal{C}$为由坐标$w \mapsto w(t)$生成的σ-代数。

::: definition def:brown-wiener-measure (维纳测度)
**维纳测度**是定义在$(C, \mathcal{C})$上的概率$\mathbb{W}$，在此测度下，坐标过程$X_t(w) = w(t)$是一个布朗运动。
:::

存在性：每条路径都连续的布朗运动$B$定义一个映入$C$的映射$\omega \mapsto B(\omega)$。该映射可测，因为每个坐标$B_t$都是随机变量。它的像分布是维纳测度。唯一性：由 Borel 集$A$构成的柱集$\{w : (w(t_1), \ldots, w(t_m)) \in A\}$组成一个生成$\mathcal{C}$的 π-系统。两个维纳测度在柱集上一致，所以由 N6，@thm:salg-uniqueness，它们在$\mathcal{C}$上也一致。σ-代数$\mathcal{C}$是紧集上一致收敛度量的 Borel σ-代数 [@billingsley1999]。如同第12章中的典范链，我们可以取$\Omega = C$和$B_t(w) = w(t)$。维纳在1923年构造了这个测度，当时测度论还没有概率的语言 [@wiener1923]。

::: check chk:brown-levy
1. 在$t = \frac12$和$t = \frac14$处写出$P_1(t)$，用$Z_0$和$Z_{1,1}$表示。
2. 求$\operatorname{Var} P_1(\frac14)$，并与$\frac14$比较。哪个层级补上了缺少的方差？
3. 为什么证明的第二步需要对最大值$M_n$给出界，而不仅仅对每个$Z_{n,k}$给出界？
:::
