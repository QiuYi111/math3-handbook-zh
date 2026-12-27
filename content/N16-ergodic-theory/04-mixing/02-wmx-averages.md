---
title: 平均值意义下的遍历性
---

平移的重叠$\mu(A \cap T^{-n}B)$没有极限，但它在$n$上的平均值有极限。这刻画了遍历性，而且只需检验一组小函数族。下一个引理给出了这样的函数族。

::: lemma lem:wmx-pi-dense (稠密线性张成)
设$\mathcal{C} \subseteq \mathcal{B}$是一个π-系统，满足$X \in \mathcal{C}$，并生成$\mathcal{B}$。那么由$1_C$（其中$C \in \mathcal{C}$）的线性组合在$L^2(\mu)$中稠密。
:::

::: proof
设$f \in L^2$与所有$1_C$正交。它的实部和虚部也具有同样的性质，因此可设$f = f^+ - f^-$为实数。有限测度$E \mapsto \int_E f^+ \, d\mu$和$E \mapsto \int_E f^- \, d\mu$在$\mathcal{C}$上一致。由@thm:salg-uniqueness可知它们相等，因此$f^+ = f^-$几乎处处成立，并且$f = 0$。由@prop:hilb-perp-perp可知，函数$1_C$的闭线性张成是$L^2$。
:::

乘积空间中的矩形$A \times B$就是这样的π-系统。$\Sigma_k$中的柱集也是如此，再加上$\emptyset$和$\Sigma_k$。

::: proposition prop:wmx-cesaro (平均值意义下的遍历性)
对于每个系统，无论是否可逆，下列条件是等价的。

1. 这个系统是遍历的。
2. 对于所有 $f, g \in L^2$，我们有 $\frac1N \sum_{n=0}^{N-1} \langle U^n f, g \rangle \to \int f \, d\mu \int \overline{g} \, d\mu$。
3. 极限2对某个族$\mathcal{F} \subseteq L^2$中的所有$f, g$成立，且该族的线性张成在$L^2$中稠密。
4. 对于所有 $A, B \in \mathcal{B}$，我们有 $\frac1N \sum_{n=0}^{N-1} \mu(A \cap T^{-n}B) \to \mu(A)\mu(B)$。
:::

::: proof
*从1到2。*在遍历系统中，$U$的不变向量是常数，到其上的投影为$f \mapsto \int f \, d\mu$。由@thm:bkh-von-neumann可知，平均值$A_N f$在$L^2$中趋于$\int f \, d\mu$。与$g$取内积。

*从2到4。*取$f = 1_B$和$g = 1_A$。

*从4到3。*设$\mathcal{F}$为指示函数族。

*从3到2。*设$b_N(f, g) = \frac1N \sum_{n<N} \langle U^n f, g \rangle - \int f \, d\mu \int \overline{g} \, d\mu$。它对$f$线性，对$g$共轭线性，并且$\lvert b_N(f, g) \rvert \le 2 \lVert f \rVert \lVert g \rVert$。因此$b_N(f, g) \to 0$对$\mathcal{F}$的张成中的$f$和$g$成立。对一般的$f, g$，在张成中选靠近它们的$f', g'$。差值$b_N(f - f', g) + b_N(f', g - g')$很小，且关于$N$一致。

*从4到1。*设$T^{-1}A = A$，取$B = A$。均值的每一项都是$\mu(A)$，因此$\mu(A) = \mu(A)^2$。
:::

## 马尔可夫移位

设$P$为一个随机矩阵，其平稳分布为$\pi$。具有$\pi_i = 0$的状态出现的概率为$0$，因此只有其他状态有意义。对于长度为$a$的词$u$，以及词$v$和$n \ge a$，我们将所有以$u$开头且在位置$n$处为$v$的词的测度相加。由@eq:mps-markov可知，这给出了
$$ \mu([u] \cap \sigma^{-n}[v]) = \mu[u] \, (P^{n-a+1})_{u_{a-1} v_0} \, \frac{\mu[v]}{\pi_{v_0}} \qquad \text{if } \pi_{v_0} > 0 . $$ {#eq:wmx-markov-correlation}

::: theorem thm:wmx-markov (遍历马尔可夫移位)
设$P$为一个随机$k \times k$矩阵，$\pi P = \pi$为平稳分布，且$S = \{ i : \pi_i > 0 \}$。

1. 如果$i \in S$和$P_{ij} > 0$，那么$j \in S$。因此$P_S$是随机矩阵，它由$P$中行、列都在$S$中的部分构成。
2. $P$和$\pi$的马尔可夫移位，无论是单边还是双边，当且仅当$P_S$不可约时是遍历的。特别地，当$P$不可约时，它是遍历的。
:::

::: proof
1. 如果 $j \notin S$，则 $0 = \pi_j = \sum_i \pi_i P_{ij}$，因此对每个 $i \in S$都有 $P_{ij} = 0$。
2. 几乎每个序列的所有符号都在$S$中，因此可以去掉其他状态，并设$S = \{0, \dots, k - 1\}$和$P_S = P$。现在所有$\pi_i$都是正数。

   设$P$不可约，令$q_N$为$\frac1N \sum_{n=1}^{N} P^n$的第$i$行。它是概率向量，且$q_N P - q_N$等于$\frac1N$乘以$P^{N+1}$的第$i$行与$P$之差，因此它趋于$0$。因此$(q_N)$的任何子列的极限都是平稳分布。由@thm:stationary-exists-unique可知这样的分布只有一个，所以$q_N \to \pi$。现在对@eq:wmx-markov-correlation关于$n$求平均。有限个$n < a$不起作用，因此$\mu([u] \cap \sigma^{-n}[v])$的平均值趋于$\mu[u] \, \pi_{v_0} \mu[v] / \pi_{v_0} = \mu[u] \mu[v]$。对单边移位，@lem:wmx-pi-dense和@prop:wmx-cesaro的形式3完成证明。对双边移位，使用固定从$-s$到$s$的符号、且全部$s \ge 0$的柱集。它们是$\sigma^s[u]$，其中$u$长度为$2s + 1$；并且$\mu(\sigma^s[u] \cap \sigma^{-n} \sigma^t[v]) = \mu([u] \cap \sigma^{-(n+s-t)}[v])$对$n \ge t$成立。因此这些平均值有相同的极限。

   设$P$不可约。那么存在状态$i, j$，对所有$n \ge 1$都有$(P^n)_{ij} = 0$。由@eq:wmx-markov-correlation可知，对所有$n \ge 1$都有$\mu([i] \cap \sigma^{-n}[j]) = \pi_i (P^n)_{ij} = 0$，尽管$[i]$和$[j]$具有正测度。这与@thm:mps-ergodic-forms的形式5矛盾。
:::

## 环面映射

设 $M$ 是一个整数矩阵 $d \times d$，且满足 $\det M \ne 0$。由 @thm:mps-toral，映射 $Tx = Mx$ 在 $\mathbb{T}^d$ 上保持 $m$。它仅在 $\lvert \det M \rvert = 1$ 时可逆。二倍映射对应于 $d = 1$、$M = 2$ 的情形。一个复数 $\lambda$ 是单位根，当且仅当 $\lambda^p = 1$ 对某个 $p \ge 1$ 成立。

::: theorem thm:wmx-toral (遍历的环面映射)
$Tx = Mx$的$\mathbb{T}^d$在$\det M \ne 0$下的映射是遍历的，当且仅当$M$没有单位根特征值。
:::

::: proof
设$B = M^{\mathsf T}$。它与$M$有相同的特征值；它将$\mathbb{Z}^d$一一映入自身；并且由@eq:mps-wave-toral可得$e_k \circ T = e_{Bk}$。

先假设对所有$p \ge 1$和所有$k \in \mathbb{Z}^d \setminus \{0\}$，都有$B^p k \ne k$。设$f \in L^2$是不变的，傅里叶系数为$c_k$。在$f \circ T = \sum_k c_k e_{Bk}$中，波$e_{Bk}$的系数是$c_k$，所以$c_{Bk} = c_k$。令$k \ne 0$。点$k, Bk, B^2k, \dots$两两不同，因为若$B^i k = B^j k$且$i < j$，则$B^{j-i} k = k$。它们的系数都是$c_k$，且$\lvert c_l \rvert^2$之和有限，所以$c_k = 0$。因此$f = c_0$，且$T$是遍历的。

现在设对某个$p \ge 1$和$k \ne 0$有$B^p k = k$，且$p$尽可能小。函数$e_k + e_{Bk} + \dots + e_{B^{p-1}k}$是不变的。它是$p$个不同波之和，其中没有一个是常数，因此$T$不是遍历的。

这样的对$p, k$何时存在？如果$B^p k = k$，那么$1$是$B^p$的特征值，而$B^p$的特征值是$B$的特征值$\lambda$的幂$\lambda^p$。所以某个$\lambda$是单位根。反之，设对特征值$\lambda$有$\lambda^p = 1$。那么$\det(B^p - 1) = 0$。具有有理元素的奇异矩阵的核中有非零有理向量$k \ne 0$，并且$k$的某个倍数在$\mathbb{Z}^d$中。
:::

猫映射的特征值为$\frac{3 \pm \sqrt5}{2}$，因此它是遍历的。@fig:wmx-characters展示了证明中的两种情况。

::: figure fig:wmx-characters {fig=n16-wmx-characters width=0.95}
波数$k \in \mathbb{Z}^2$在$M^{\mathsf T}$下的轨道。左图：对于猫映射，$(1, 0)$的轨道趋于无穷远。右图：对于行分别为$(0, -1)$和$(1, 0)$的矩阵，轨道有四个点。
:::

::: check chk:wmx-averages
1. 一个随机矩阵有行$(\frac12, \frac12, 0)$、$(\frac13, \frac23, 0)$和$(0, \frac12, \frac12)$。它的马尔可夫移位是遍历的吗？
2. 对哪些整数$a \ne 0$，映射$x \mapsto ax$在$\mathbb{T}$上是遍历的？
3. 设$R$为圆旋转$\frac12$。求$\lim_N \frac1N \sum_{n<N} m(A \cap R^{-n}A)$在$A = [0, \frac12)$和$A = [0, \frac14)$处的值。第一个值能否表明$R$是遍历的？
:::
