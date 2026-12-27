---
title: 覆盖集合类
---

@eq:vcu-uniform中$N$的对数来自$\Pi(N)$项求和后的并集操作。但这些和中许多都几乎相等。现在我们来度量在尺度$\varepsilon$下有多少个集合彼此不同。

对$S$上的分布$P$，两个可测集在$L^2(P)$中的距离是
$$ d_P(A, A') = \lVert \mathbf{1}_A - \mathbf{1}_{A'} \rVert_{L^2(P)} = \sqrt{P(A \mathbin{\triangle} A')} . $$ {#eq:vcu-distance}
两个仅在概率为$0$的集合上不同的集合，距离为$0$。我们把这样的集合视为同一个点，于是$\mathcal{A}$成为度量空间，并使用@def:rmn-covering的覆盖数$N(\mathcal{A}, d_P, \varepsilon)$和填充数$P(\mathcal{A}, d_P, \varepsilon)$。球是开球，球心在$\mathcal{A}$中。带三项的括号前的字母$P$表示填充数，$d_P$中的下标表示分布。

::: example ex:vcu-half-line-cover (半直线)
设$P$是$\mathbb{R}$上具有密度的分布，$\mathcal{A}$包含半直线$(-\infty, t]$。则$d_P$是分布函数在两个取值处的差的平方根。距离为$\varepsilon$的填充中，$[0, 1]$中的取值两两相差至少为$\varepsilon^2$，因此填充至多有$\varepsilon^{-2} + 1$个元素。对$\varepsilon = \frac1{10}$，这个数等于$101$，尽管半直线有无穷多条。此时填充数随$d = 1$的增长阶为$\varepsilon^{-2d}$。
:::

::: theorem thm:vcu-covering (VC类的覆盖数) {lean="none: Mathlib has covering numbers, but no VC dimension of an infinite class"}
设$\mathcal{A}$是一类可测集，其VC维$d$有限。则对每个分布$P$和$0 < \varepsilon < 1$，
$$ N(\mathcal{A}, d_P, \varepsilon) \le P(\mathcal{A}, d_P, \varepsilon) \le \Big( \frac2\varepsilon \Big)^{7d} . $$ {#eq:vcu-covering}
:::

我们需要一个有限点集，使得许多不同的集合在这些点上保持不同。随机样本可以实现这一点，且在样本上，增长函数限制了集合的数量。

::: proof
第一个不等式是@prop:rmn-packing。第二个不等式：设$A_1, \ldots, A_k \in \mathcal{A}$满足对$i \ne j$，$P(A_i \mathbin{\triangle} A_j) \ge \varepsilon^2$。我们证明$k \le (2/\varepsilon)^{7d}$。当$k = 1$时这显然成立，故设$k \ge 2$。则$d \ge 1$。

*能区分所有集合的样本。* 设$m$是满足$m \ge 2 \varepsilon^{-2} \log k$的最小整数，取$m$个独立且服从分布$P$的点。这些点中没有一个落在$A_i \mathbin{\triangle} A_j$内的概率至多为$(1 - \varepsilon^2)^m \le e^{-\varepsilon^2 m} \le k^{-2}$。点对不到$k^2/2$对。由并集界（@thm:union-bound），所有点对都被区分的概率至少为$\frac12$。因此，在$S$中有$m$个点，使$A_1, \ldots, A_k$在各点处的向量两两不同，且$k \le \Pi(m)$。

*$k$的上界。* 若$m < d$，则$k \le 2^m < 2^d$，结论成立。设$m \ge d$。由@eq:vcu-sauer得$k \le (em/d)^d$。由于$2 \varepsilon^{-2} \log k \ge 2 \log 2 > 1$，有$m \le 4 \varepsilon^{-2} \log k$。令$u = k^{1/d}$，于是$\log k = d \log u$。则
$$ u \le \frac{em}{d} \le \frac{4e}{\varepsilon^2} \log u \le \frac{4e}{\varepsilon^2} \sqrt u , $$
因为$u \ge 1$时$\log u \le \sqrt u$成立。所以$u \le (4e)^2 \varepsilon^{-4} \le 2^7 \varepsilon^{-7}$，其中$16 e^2 = 118.2\ldots < 2^7$。因此$k = u^d \le (2/\varepsilon)^{7d}$。
:::

该上界对样本的经验测度$P_N$也成立。无需上确界规则，因为证明每次只用到有限个集合。

指数$7d$不是最优的。David Haussler求出了关于$n$个点的一致分布律的精确阶，我们不加证明地陈述：在@eq:vcu-distance的距离下，填充数至多为
$$ e(d + 1) \Big( \frac{2e}{\varepsilon^2} \Big)^d $$ {#eq:vcu-haussler}
[@haussler1995]。由@ex:vcu-half-line-cover，幂次$\varepsilon^{-2d}$对$d = 1$是最优的。@exr:vcu-haussler仅用约$4d/\varepsilon^2$个点的样本，就证明了适用于所有分布的上界$2(4e/\varepsilon^2)^d$：选择$m$时不需要$k$的对数。

所以$\log N(\mathcal{A}, d_P, \varepsilon)$至多为$7d \log(2/\varepsilon)$。第10章对所有尺度$1, \frac12, \frac14, \ldots$一起使用网，并从@thm:vcu-uniform中去掉了因子$\log N$。

::: check chk:vcu-covering
1. 设$P$为$[0, 1]$上的均匀分布。求半直线类的$P(\mathcal{A}, d_P, \frac12)$。
2. $\{1, \ldots, n\}$的所有子集构成的类，其VC维为$n$。设$P$是该集合上的均匀分布。当$\varepsilon \le 1/\sqrt n$时，$P(\mathcal{A}, d_P, \varepsilon)$是多少？与@eq:vcu-covering比较。
3. 证明中哪一步用到了$A_i$只有有限多个？
:::
