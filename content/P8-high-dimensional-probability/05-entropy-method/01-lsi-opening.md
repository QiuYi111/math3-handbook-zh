---
title: 每次变动一个坐标
---

设 $f$ 是乘积空间 $S_1 \times \cdots \times S_n$ 上的可测实函数。固定 $X$ 中除 $X_i$ 以外的所有坐标。在 $X_i$ 内、仅对 $f(X)$ 取均值和方差，分别记作 $\mathbb{E}^{(i)} f(X)$ 和 $\operatorname{Var}^{(i)} f(X)$。它们是其余坐标的函数。设 $X^{(i)}$ 为向量 $X$，其中 $X_i$ 换成了一个独立的副本。

在 @fig:lsi-opening 中，函数是 $\lvert \varepsilon_1 + \varepsilon_2 + \varepsilon_3 \rvert$，定义在立方体 $\{-1, 1\}^3$ 上。沿某一方向的均值，等于棱两端函数值的平均。

::: figure fig:lsi-opening {fig=p8-lsi-opening width=0.95 panels=2}
立方体上的函数 $\lvert \varepsilon_1 + \varepsilon_2 + \varepsilon_3 \rvert$。左图：函数在各顶点处的取值。右图：沿每个坐标方向取平均，得到各棱中点处的值。在粗棱上，两端值不同，该坐标方向的方差为 $1$。在细棱上，方差为 $0$。
:::

::: theorem thm:lsi-efron-stein (Efron-Stein 不等式) {lean="none: planned for two variables; the general form is not in Mathlib"}
设 $Z = f(X)$ 平方可积。则
$$ \operatorname{Var} Z \le \sum_{i=1}^n \mathbb{E} \operatorname{Var}^{(i)} Z = \frac12 \sum_{i=1}^n \mathbb{E} \big( f(X) - f(X^{(i)}) \big)^2 . $$ {#eq:lsi-efron-stein}
若 $Z_i$ 是坐标 $X_j$ 的平方可积函数，且 $j \ne i$，则同样有
$$ \operatorname{Var} Z \le \sum_{i=1}^n \mathbb{E} ( Z - Z_i )^2 . $$ {#eq:lsi-leave-out}
:::

这个 **Efron-Stein 不等式**的证明，是逐个揭示坐标来进行的。

::: proof
设 $\mathbb{E}_k$ 表示在 $X_1, \ldots, X_k$ 固定时对 $X_{k+1}, \ldots, X_n$ 取平均。于是 $\mathbb{E}_n Z = Z$，且 $\mathbb{E}_0 Z = \mathbb{E}Z$。令 $D_k = \mathbb{E}_k Z - \mathbb{E}_{k-1} Z$。则 $Z - \mathbb{E}Z = D_1 + \cdots + D_n$。$D_k$ 对 $X_k$ 的均值为 $0$；若 $j < k$，则 $D_j$ 不含 $X_k$。所以对 $j < k$ 有 $\mathbb{E} D_j D_k = 0$，并且 $\operatorname{Var} Z = \sum \mathbb{E} D_k^2$。

由富比尼定理 $\mathbb{E}_{k-1} Z = \mathbb{E}_k \mathbb{E}^{(k)} Z$，得 $D_k = \mathbb{E}_k ( Z - \mathbb{E}^{(k)} Z )$。均值的平方不超过平方的均值。因此
$$ \mathbb{E} D_k^2 \le \mathbb{E} \big( Z - \mathbb{E}^{(k)} Z \big)^2 = \mathbb{E} \operatorname{Var}^{(k)} Z , $$
这正是 @eq:lsi-efron-stein 中的不等式。对同分布且独立的 $U$ 和 $U'$，有 $\operatorname{Var} U = \frac12 \mathbb{E} (U - U')^2$。对固定的 $X_j$ 以及 $j \ne i$，应用此式。最后，对每个数 $z$ 都有 $\operatorname{Var}^{(i)} Z \le \mathbb{E}^{(i)} (Z - z)^2$。取 $z = Z_i$，便得到 @eq:lsi-leave-out。
:::

在 @fig:lsi-opening 中，方差为 $\frac34$，相应的和为 $\frac32$。对于和 $u_1(X_1) + \cdots + u_n(X_n)$，两边相等（@exr:lsi-sum）。

::: example ex:lsi-eigenvalue (最大的特征值)
设 $R$ 是随机对称矩阵。当 $i \le j$ 时，其元素 $r_{ij}$ 相互独立，取值于 $[-K, K]$。设 $Z = \lambda_1(R)$ 为最大特征值，即 $v^{\mathsf T} R v$ 在单位向量 $v$ 上的最大值（@thm:spectral-real）。把 $r_{ij}$ 换成一个独立副本 $r_{ij}'$，得到新矩阵 $R'$，令 $Z' = \lambda_1(R')$。若 $v$ 是 $\lambda_1(R)$ 对应的单位特征向量，则
$$ \lambda_1(R) - \lambda_1(R') \le v^{\mathsf T} (R - R') v = \begin{cases} 2 (r_{ij} - r_{ij}') v_i v_j & (i < j) , \\ (r_{ii} - r_{ii}') v_i^2 & (i = j) . \end{cases} $$
由对称性得 $\frac12 \mathbb{E} (Z - Z')^2 = \mathbb{E} \big( (Z - Z')^+ \big)^2$，其中 $a^+ = \max(a, 0)$。由于 $\lvert r_{ij} - r_{ij}' \rvert \le 2K$，对每个 $R$，数 $\big( (Z - Z')^+ \big)^2$ 在 $i \le j$ 上的和至多为
$$ \sum_{i < j} 16 K^2 v_i^2 v_j^2 + \sum_i 4K^2 v_i^4 \le 8K^2 \Big( \sum_i v_i^2 \Big)^2 = 8K^2 . $$
取平均值。由@eq:lsi-efron-stein，$\operatorname{Var} \lambda_1(R) \le 8K^2$对任意尺寸的矩阵成立。
:::

现在在单位正方形中取 $n$ 个独立均匀点。递增链是这些点的一个子集，其中任意两点，必有一个点的两个坐标都更大。设 $L_n$ 为递增链的最大长度，设 $Z_i$ 为去掉点 $i$ 后递增链的最大长度。则 $L_n - Z_i$ 等于 $0$ 或 $1$，且要等于 $1$，必须有点 $i$ 位于某条固定的最长链中。所以
$$ \sum_{i=1}^n (L_n - Z_i) \le L_n , \qquad \operatorname{Var} L_n \le \sum_{i=1}^n \mathbb{E} (L_n - Z_i)^2 \le \mathbb{E} L_n . $$ {#eq:lsi-chain}
当 $n = 10^4$ 时，在 $2{,}000$ 个样本中得到的总和为 $192$。因此标准差至多约为 $14$，样本中实际为 $4.0$。

方差的上界只能给出 $\mathbb{P}(\lvert Z - \mathbb{E}Z \rvert \ge t) \le t^{-2} \operatorname{Var} Z$。要得到指数尾，需要 $\mathbb{E} e^{\lambda Z}$ 的上界。是否存在一个像方差那样可加、又能控制 $\mathbb{E} e^{\lambda Z}$ 的量？

::: check chk:lsi-opening
1. 设 $f(X) = X_1 X_2$，其中 $X_1$、$X_2$ 相互独立，且各以等概率取正负号。计算 @eq:lsi-efron-stein 的两边。
2. 为什么点 $i$ 可以在最长链中，尽管 $L_n - Z_i = 0$？
:::
