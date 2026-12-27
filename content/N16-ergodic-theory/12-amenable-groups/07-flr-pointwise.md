---
title: 点态定理
---

我们证明立方体 $Q_n = [0, n)^d$ 上的逐点定理。然后我们给出 $\mathbb{Z}$ 的一个 Følner 序列，使该定理对它不成立。

## 立方体上的最大平均值

第三章的证明使用了整数的顺序。在$\mathbb{Z}^d$中我们采用维塔利（@thm:ldiff-vitali-lemma）的覆盖思想：在许多立方体中，我们从最大的开始，选择互不相交的立方体（@fig:flr-vitali）。

::: lemma lem:flr-corners (重立方体的角点)
设 $a : \mathbb{Z}^d \to [0, \infty)$ 在有限集之外取值为 $0$，并设 $\lambda > 0$。令 $E$ 为这样一个集合：它由所有满足下述条件的 $v \in \mathbb{Z}^d$ 组成：存在某个 $n \ge 1$ 使 $\sum_{u \in v + Q_n} a(u) > \lambda n^d$。则
$$ \lvert E \rvert \le \frac{2^d}{\lambda} \sum_{u \in \mathbb{Z}^d} a(u) . $$ {#eq:flr-corners}
:::

::: proof
对 $v \in E$，选取这样的 $n$，记为 $n(v)$。立方体 $v + Q_{n(v)}$ 是*重的*。我们有 $n(v)^d < \frac1\lambda \sum_u a(u)$，而重立方体必与满足 $a \ne 0$ 的有限集相交。因此 $E$ 是有限的。

选取一个边长最大的重立方体。把所有与它相交的重立方体移除。再从剩余的重立方体中选取一个边长最大的，如此继续，直到一个也不剩。这样选出的立方体 $v_1 + Q_{n_1}, \dots, v_k + Q_{n_k}$ 互不相交。

设 $v \in E$。它的立方体与某个选出的立方体 $v_i + Q_{n_i}$ 相交，其中 $n_i \ge n(v)$。公共点可写成 $v + u = v_i + u'$，其中 $u \in Q_{n(v)}$ 且 $u' \in Q_{n_i}$。因此，$v - v_i = u' - u$ 的所有坐标都在 $(-n_i, n_i)$ 中。这样的点共有 $(2n_i - 1)^d \le 2^dn_i^d$ 个。所以 $\lvert E \rvert \le 2^d \sum_i n_i^d$。而且 $\lambda n_i^d$ 小于 $v_i + Q_{n_i}$ 上 $a$ 之和。所选立方体互不相交，所以这些和加起来至多为 $\sum_u a(u)$。
:::

::: figure fig:flr-vitali {fig=n16-flr-vitali width=0.95 panels=2}
维塔利对 $30$ 个正方形的选取。左图：选出的正方形颜色较深。它们互不相交，且其他每个正方形都与一个至少同样大的已选正方形相交。右图：每个已选正方形的三倍扩张覆盖了所有正方形。
:::

每个重立方体都落在某个已选立方体的三倍扩张中。这就给出立方体并集的因子 $3^d$。对于它们的角点，用 $2^d$ 就够了。

::: proposition prop:flr-maximal (最大平均值的弱上界)
让$\mathbb{Z}^d$作用于$(X, \mathcal{B}, \mu)$，并保持$\mu$。对于$f \in L^1(\mu)$和$\lambda > 0$
$$ \mu \Big\{ \sup_{n \ge 1} A_{Q_n}\lvert f \rvert > \lambda \Big\} \le \frac{2^d}{\lambda} \lVert f \rVert_1 . $$ {#eq:flr-maximal}
:::

::: proof
我们可以取$f \ge 0$。对于$R \ge 1$，令$E_R$为这样的$x$组成的集合：对某个$n \le R$，有$A_{Q_n}f(x) > \lambda$。固定$x$和$N$，对$u \in Q_{N+R}$令$a(u) = f(T_ux)$，对所有其他$u$令$a(u) = 0$。令$v \in Q_N$满足$T_vx \in E_R$。那么对某个$n \le R$，$f(T_{v+u}x)$在$u \in Q_n$上的和大于$\lambda n^d$。点$v + u$位于$Q_{N+R}$中，因此$v$属于集合$E$中的@lem:flr-corners。这些$v$的数量至多是$\frac{2^d}{\lambda}$乘以$f(T_ux)$在$u \in Q_{N+R}$上的和。我们在$x$上积分。每个$T_u$都保持$\mu$，所以$N^d \mu(E_R) \le \frac{2^d}{\lambda} (N + R)^d \lVert f \rVert_1$。除以$N^d$，令$N \to \infty$，再令$R \to \infty$。
:::

::: theorem thm:flr-pointwise ($\mathbb{Z}^d$ 点态遍历定理)
让$\mathbb{Z}^d$作用于概率空间$(X, \mathcal{B}, \mu)$并保持$\mu$，且设$f \in L^1(\mu)$。则$A_{Q_n}f \to \mathbb{E}[f \mid \mathcal{I}_{\mathbb{Z}^d}]$几乎处处成立且在$L^1(\mu)$中成立。
:::

::: proof
立方体构成一个Følner序列（@ex:flr-cubes），因此$L^1$中的收敛是@thm:flr-mean-ergodic。设$P$为在$\mathcal{I}_{\mathbb{Z}^d}$上的条件期望。

*一个稠密集合。* 对于不变函数$f$，无需证明。对于有界函数$u$及$f = V_hu - u$，在每一点处有$\lvert A_{Q_n}f \rvert \le \sup \lvert u \rvert \cdot \lvert (h + Q_n) \triangle Q_n \rvert / n^d \to 0$，且由@lem:flr-invariant得$Pf = 0$。设$D$为所有这些函数的线性张成。由@thm:flr-mean-ergodic的证明可知，不变函数$L^2$与形如$V_hu - u$、其中$u \in L^2$的函数张成$L^2$的一个稠密子空间。函数$u \in L^2$是有界函数在$L^2$中的极限。因此，$D$在$L^2$中稠密，在$L^1$中也稠密。

所有函数。设$f \in L^1$和$\varepsilon > 0$，选取$g \in D$满足$\lVert f - g \rVert_1 < \varepsilon$。几乎处处
$$ \limsup_{n \to \infty} \lvert A_{Q_n}f - Pf \rvert \le \sup_{n \ge 1} A_{Q_n}\lvert f - g \rvert + \lvert P(f - g) \rvert . $$ {#eq:flr-limsup}
设$\lambda > 0$。由@prop:flr-maximal可知，右边的第一项只在测度至多为$2^d\varepsilon / \lambda$的集合上大于$\lambda$。对第二项，$\varepsilon / \lambda$是这样的界，因为$\lVert P(f - g) \rVert_1 \le \varepsilon$。所以左边只在测度至多为$(2^d + 1)\varepsilon / \lambda$的集合上大于$2\lambda$。这对每个$\varepsilon$都成立，所以对每个$\lambda = 1, \frac12, \frac13, \dots$，该测度为$0$。
:::

## 过快的序列

::: proposition prop:flr-bad-sequence (没有极限的区间)
设$l_n = \lfloor \log_2 n \rfloor + 1$，其中$n \ge 1$。把这些长度的区间首尾相接：$c_1 = 0$，$c_{n+1} = c_n + l_n$，$F_n = [c_n, c_n + l_n)$。那么$(F_n)$是$\mathbb{Z}$的一个Følner序列。对于$\{0, 1\}^{\mathbb{Z}}$上以$f(x) = x_0$为测度的公平硬币移位，几乎每个$x$都满足
$$ \limsup_{n \to \infty} A_{F_n}f(x) = 1 , \qquad \liminf_{n \to \infty} A_{F_n}f(x) = 0 . $$ {#eq:flr-bad}
:::

::: proof
步骤$1$改变$F_n$的两个点，且$\frac{2}{l_n} \to 0$。所以由@lem:flr-generators可知，$(F_n)$是Følner序列。

平均值$A_{F_n}f(x)$是符号$x_u$的平均，其中$u \in F_n$。若符号全为$1$，平均值就是$1$。此事件$E_n$的测度为$2^{-l_n}$。由于$l_n \le \log_2 n + 1$，有$2^{-l_n} \ge \frac{1}{2n}$，而这些数之和是无穷大。这些区间互不相交，所以事件$E_n$相互独立。由博雷尔-坎特利第二引理（@thm:borel-cantelli-second），几乎每个$x$都属于无限多个$E_n$。符号全为$0$的事件也一样。所有平均值都在$[0, 1]$中，因此@eq:flr-bad成立。
:::

由@thm:flr-mean-ergodic可知，当$n$很大时，对大多数$x$，平均值接近$\frac12$。但几乎每个$x$都反复成为例外（@fig:flr-bad）。

::: figure fig:flr-bad {fig=n16-flr-bad width=0.95 panels=2}
左：@prop:flr-bad-sequence 的第一个区间 $F_n$，每行对应一个 $n$。右：一个计算序列 $x$ 的 $200\,000$ 枚公平硬币的平均值 $A_{F_n}f(x)$，共 $n \le 15\,454$ 次。大点显示了最后时刻的值 $1$ 和 $0$，分别在 $n = 4053$ 和 $n = 14\,717$ 时。
:::

## tempered序列

立方体$Q_n$排除了这种情况。点$u \in Q_n$和点$v \in Q_k$的差$u - v$（其中$k < n$）全都在$(-n, n)^d$中，而这些点少于$2^d\lvert Q_n \rvert$个。

::: definition def:flr-tempered (平稳序列)
一个**tempered Følner序列**是这样一种Følner序列$(F_n)_{n \ge 1}$：存在$C$，使得
$$ \Big\lvert \bigcup_{k<n} F_k^{-1}F_n \Big\rvert \le C \lvert F_n \rvert \qquad \text{for all } n \ge 2 . $$ {#eq:flr-tempered}
:::

对@prop:flr-bad-sequence的区间，它们的并集包含从$1$到$c_n$的所有整数，因为没有空隙。这里$c_n \ge n - 1$，但$\lvert F_n \rvert \le \log_2 n + 1$。所以这个序列不是tempered的。

::: theorem thm:flr-lindenstrauss (Lindenstrauss的结论)
设$(F_n)$是可数群$\Gamma$的tempered Følner序列，并设$\Gamma$作用在概率空间$(X, \mathcal{B}, \mu)$上且保持$\mu$。那么对每个$f \in L^1(\mu)$，几乎处处有$A_{F_n}f \to \mathbb{E}[f \mid \mathcal{I}_\Gamma]$[@lindenstrauss2001]。
:::

每个Følner序列都有一个tempered子序列（@exr:flr-tempered-subsequence）。因此每个可数amenable群都有一个序列，使得逐点定理在其所有作用中都成立。此处的证明都不依赖于@thm:flr-lindenstrauss（见@exr:flr-lindenstrauss）。

::: check chk:flr-pointwise
1. 在@lem:flr-corners中，令$d = 1$、$a(0) = 1$，并对$u \ne 0$令$a(u) = 0$。取小的$\varepsilon > 0$，求$E$对$\lambda = \frac1k - \varepsilon$的值。比较@eq:flr-corners的两边。
2. 在@prop:flr-bad-sequence中，用$l_n = n$代替$\lfloor \log_2 n \rfloor + 1$。证明$f$的平均值几乎处处收敛到$\frac12$。这个序列是tempered的吗？
:::
