---
title: 弗雷歇空间
---

G1由$C(\mathbb{R})$上实值函数的半范数$p_k$构造了完备度量（@exr:fsp-metric-r）。对复值函数，取实部和虚部。同一公式对每个可数族都适用。

::: theorem thm:lcvx-frechet-metric (可数族给出一个度量)
设$X$是局部凸空间，其半范数族是序列$p_1, p_2, \ldots$，并令
$$ d(x, y) = \sum_{k \ge 1} 2^{-k} \min \big( 1, p_k(x - y) \big) . $$ {#eq:lcvx-metric}
1. $d$是$X$上的一个度量，具有$d(x + z, y + z) = d(x, y)$。
2. 度量$d$给出该半范数族的拓扑。
3. 序列$(x_j)$是关于$d$的柯西序列，当且仅当对每个$k$，当$i, j \to \infty$时$p_k(x_i - x_j) \to 0$。
:::

::: proof
第1部分。每一项至多为$2^{-k}$，而$d$只依赖于$x - y$。因为$p_k(-z) = p_k(z)$，所以$d(x, y) = d(y, x)$。若$d(x, y) = 0$，则对每个$k$都有$p_k(x - y) = 0$，所以$x = y$。由于$t \mapsto \min(1, t)$递增，且对$a, b \ge 0$有$\min(1, a + b) \le \min(1, a) + \min(1, b)$，故三角不等式逐项成立。

第二部分：设 $\varepsilon > 0$，选取 $N$ 满足 $2^{-N} < \varepsilon/2$。若 $\max_{k \le N} p_k(y - x) < \varepsilon/2$，则
$$ d(x, y) < \sum_{k \le N} 2^{-k} \frac{\varepsilon}{2} + \sum_{k > N} 2^{-k} < \frac{\varepsilon}{2} + 2^{-N} < \varepsilon . $$
因此，每个球 $B_d(x, \varepsilon)$ 含有$x$处的一个基本集。反之，设$U(x; p_{k_1}, \dots, p_{k_m}; r)$是一个基本集，其中$r \le 1$；又设$K = \max_i k_i$。若$d(x, y) < 2^{-K} r$，则对$k \le K$，这一单项给出$\min(1, p_k(y - x)) < r \le 1$，所以$p_k(y - x) < r$。因此球 $B_d(x, 2^{-K} r)$ 位于该基本集内。

第三部分：将$x_i$和$x_j$代入$x$和$y$的位置后，可知$d(x_i, x_j) \to 0$成立当且仅当每个$p_k(x_i - x_j) \to 0$成立。
:::

::: lean thm:lcvx-frechet-metric
:::

这个度量不是范数，因为它在整个$X$上满足$d \le 1$。把$p_k$换成$\max_{j \le k} p_j$，得到相同的拓扑，并且半范数族是递增的。

::: definition def:lcvx-frechet (弗雷歇空间)
**弗雷歇空间**是这样的局部凸空间：它的拓扑由一列半范数$p_1, p_2, \ldots$给出，并且它是完备的。也就是说，每个满足$p_k(x_i - x_j) \to 0$（当$i, j \to \infty$时）对每个$k$都成立的序列$(x_j)$都在$X$中收敛。
:::

::: lean def:lcvx-frechet
:::

由@thm:lcvx-frechet-metric，弗雷歇空间是具有不变度量@eq:lcvx-metric的完备度量空间。

::: example ex:lcvx-frechet-spaces (弗雷歇空间)
1. 每个巴拿赫空间，带有单一范数。
2. $C(\mathbb{R})$ 配备半范数 $p_k$。把@exr:fsp-metric-r用于实部和虚部，可知其度量 @eq:lcvx-metric 是完备的。
3. $C^\infty[0, 1]$具有范数$q_k$。@exr:lcvx-smooth-complete要求证明其完备性。
4. $\mathbb{R}^{\mathbb{N}}$ 配备$p_n(x) = |x_n|$。柯西序列在每个坐标上收敛，因此它收敛。由@cor:lcvx-no-norm可知，这个弗雷歇空间没有连续范数。
:::

## Baire 定理适用

弗雷歇空间是完备度量空间，因此 Baire 定理（@thm:baire-category）在其中成立。

::: theorem thm:lcvx-frechet-baire (弗雷歇空间中的开映射与巴拿赫-斯坦豪斯定理)
设$X$和$Y$是弗雷歇空间，其半范数族分别为$(p_k)$和$(q_l)$。

1. 把$X$满射到$Y$的连续线性映射$T$把开集映成开集。因此连续线性双射$T : X \to Y$有连续的逆映射。
2. 设$T_j : X \to Y$为连续线性映射，且$T_j x$对每个$x \in X$收敛。则$T x = \lim_j T_j x$为连续线性映射。对每个$l$，存在一个$C$和一个$k$，使得$q_l(T_j x) \le C \max_{i \le k} p_i(x)$对所有$j$和$x$成立。
:::

::: lean thm:lcvx-frechet-baire
:::

把球换成基本集后，第五章的证明依然成立，我们不再重复。在@thm:omap-open-mapping的证明中，步骤 1 对集合$n \, T(V)$的闭包在$Y$中应用 Baire 定理，其中$V$是位于$0$处的一个凸平衡基本集。步骤 2 只用到$X$的完备性。对于第二部分，这些集合
$$ F_n = \{ x \in X : q_l(T_j x) \le n \text{ for all } j \} $$
是闭集，并且覆盖$X$。由 Baire 定理，其中有一个包含某个基本集，这就给出所需的界，如@thm:baire-uniform-boundedness中那样。

G1 指出，N7 使$C(K)$成为巴拿赫空间的一个基本例子，其主要定理背后是 Baire 定理。@thm:lcvx-frechet-baire表明，同一个定理也支撑着弗雷歇版本，即$C(\mathbb{R})$、$C^\infty[0, 1]$以及下一节中的空间。

::: check chk:lcvx-frechet
1. 在$\mathbb{R}^{\mathbb{N}}$中，取度量@eq:lcvx-metric，对$x = (1, 1, 1, \ldots)$和$x = (0, 5, 0, 0, \ldots)$分别计算$d(0, x)$。
2. 序列$x_j = (j, 0, 0, \ldots)$在$\mathbb{R}^{\mathbb{N}}$中是否有收敛的子列？它在度量下有界吗？
3. 在$C(\mathbb{R})$中，$g_j(x) = x/j$是否收敛？求其极限。
:::
