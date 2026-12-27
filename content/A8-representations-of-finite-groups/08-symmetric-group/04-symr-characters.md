---
title: 不可约特征
---

记$\varepsilon = \operatorname{sgn}$为$S_n$的符号特征。对划分$\mu$，在$\psi = 1$和$\varphi = \varepsilon$的情形下，乘积公式@prop:indr-push-pull给出
$$ \varepsilon\xi^\mu = \varepsilon \cdot \operatorname{Ind}_{S_\mu}^{S_n} 1 = \operatorname{Ind}_{S_\mu}^{S_n}(\operatorname{Res}_{S_\mu}\varepsilon) . $$
所以$\varepsilon\xi^\mu$是由$S_\mu$的符号特征诱导得到的。本节用Mackey公式比较$\xi^\lambda$与$\varepsilon\xi^{\mu'}$，所得结果给出了$S_n$的全部不可约特征。

## Young子群的双陪集

设$\lambda$的块为$R_1, \dots, R_k$，设$\nu$的块为$B_1, \dots, B_l$，如@sec:symr-young-modules所示。对于$s \in S_n$，设$A(s)$为$k \times l$矩阵，其元素为
$$ A(s)_{ij} = |s(R_i) \cap B_j| . $$
第$i$行$A(s)$的和是$|s(R_i)| = \lambda_i$，第$j$列的和是$|B_j| = \nu_j$。

::: lemma lem:symr-double-cosets (Young子群的双陪集) {lean="none: the statement is a combinatorial fact about partitions and fillings, whose proof is long and left to a later pass"}
设$\lambda$和$\nu$是$n$的划分。

1. 规则$S_\nu s S_\lambda \mapsto A(s)$是从$S_\nu \backslash S_n / S_\lambda$到行和为$\lambda_1, \dots, \lambda_k$、列和为$\nu_1, \dots, \nu_l$的非负整数矩阵集合的一个双射。
2. 群$S_\nu \cap sS_\lambda s^{-1}$由把所有集合$s(R_i) \cap B_j$都映到自身的置换组成。它的阶是$\prod_{i, j} A(s)_{ij}!$。
:::

::: proof
1. 设$x \in S_\nu$和$h \in S_\lambda$。则$(xsh)(R_i) = x(s(R_i))$，且$x$把$B_j$映到自身，所以$|xs(R_i) \cap B_j| = |s(R_i) \cap B_j|$。因此该规则良定义。设$A(s) = A(t)$。对每个$j$，集合$s(R_i) \cap B_j$和集合$t(R_i) \cap B_j$（对每个$i = 1, \dots, k$）把$B_j$切成大小相同的若干块。所以存在$x \in S_\nu$，使它对所有$i$和$j$，都把$s(R_i) \cap B_j$映到$t(R_i) \cap B_j$。于是对所有$i$有$xs(R_i) = t(R_i)$，所以$h = t^{-1}xs$属于$S_\lambda$，且$t = xsh^{-1}$属于$S_\nu sS_\lambda$。因此该规则是单射。对满足给定行和、列和的矩阵$A$，把每个$B_j$分成若干块$P_{ij}$，使$|P_{ij}| = A_{ij}$，并令$Q_i = \bigcup_j P_{ij}$。则$|Q_i| = \lambda_i$，所以存在$s$，使$s(R_i) = Q_i$，且$A(s) = A$。
2. 群$sS_\lambda s^{-1}$是所有集合$s(R_i)$的稳定子。一个置换把每个$s(R_i)$和每个$B_j$都作为集合固定，当且仅当它把它们的每个交集都作为集合固定。各交集上的置换可以随意选取，由此得到群的阶。
:::

## 共同不可约成分

::: theorem thm:symr-unique-common (一个共同不可约成分) {lean="none: the proof needs the inner products of the Young permutation characters and the construction of the characters chi^lambda, which is long and left to a later pass"}
设$\lambda$和$\mu$是$n$的划分。

1. $\langle \xi^\lambda, \varepsilon\xi^{\mu'} \rangle$是元素为$0$和$1$的矩阵个数，行和为$\lambda_1, \lambda_2, \dots$，列和为$\mu'_1, \mu'_2, \dots$。
2. 如果 $\langle \xi^\lambda, \varepsilon\xi^{\mu'} \rangle \ne 0$，那么 $\mu \trianglerighteq \lambda$。
3. $\langle \xi^\lambda, \varepsilon\xi^{\lambda'} \rangle = 1$. 所以 $\xi^\lambda$ 和 $\varepsilon\xi^{\lambda'}$ 恰好有一个不可约构成成分是共同的，且在每个表示中都恰好出现一次。
:::

::: proof
1. 令$H = S_\lambda$，令$K = S_{\mu'}$，并设$S$是$K \backslash S_n / H$的代表元集合。由@cor:mck-intertwining取$\psi = 1$和$\varphi = \operatorname{Res}_K\varepsilon$可得，
$$ \langle \xi^\lambda, \varepsilon\xi^{\mu'} \rangle = \sum_{s \in S}\langle 1, \varepsilon \rangle_{K_s}, \qquad K_s = K \cap sHs^{-1} . $$
由@lem:symr-double-cosets取$\nu = \mu'$，$K_s$以各种方式置换每个集合$s(R_i) \cap B_j$。若其中某个集合有两个元素，则$K_s$含有一个对换，所以$\varepsilon$在$K_s$上不是平凡的，由@thm:chor-orthogonality得$\langle 1, \varepsilon \rangle_{K_s} = 0$。否则$K_s = 1$，该项为$1$。所以这个和计数的是使$A(s)$成为元素为$0$和$1$的矩阵的双陪集。由引理第一部分，这就是这种矩阵的个数。
2. 由第一部分可知，存在一个由 $0$ 和 $1$ 构成的矩阵 $A$，其行和列和满足要求。取 $s$ 与 $A(s) = A$。令 $t$ 为 $\lambda$ 中按行 $i$ 填入 $s(R_i)$ 的数值的填充矩阵。$\mu$ 的第 $j$ 列有 $\mu'_j = |B_j|$ 个格子，因此存在一个 $\mu$ 的填充矩阵 $u$，其按列 $j$ 填入 $B_j$ 的数值。由于 $A$ 的元素为 $0$ 和 $1$，$t$ 的同一行中的两个数永远不会出现在 $u$ 的同一列中。由 @lem:symr-row-column、$\mu \trianglerighteq \lambda$。
3. 设 $\mu = \lambda$。图示给出一个这样的矩阵：当 $j \le \lambda_i$ 时，该位置为 $A_{ij} = 1$，否则为 $0$。反过来，对于任意这样的矩阵，@lem:symr-row-column 的第 2 部分适用于上方的填充 $t$ 和 $u$。因此，$t$ 的第 $i$ 行恰好与 $u$ 的第 $1, \dots, \lambda_i$ 列对应，而 $A$ 就是该图示。所以这个数是 $1$。现在定义 $\xi^\lambda = \sum_\chi m_\chi\chi$ 和 $\varepsilon\xi^{\lambda'} = \sum_\chi n_\chi\chi$，其中的和式对 $\operatorname{Irr}(S_n)$ 求和。则 $\sum_\chi m_\chi n_\chi = 1$，且所有 $m_\chi, n_\chi \ge 0$ 都是非负整数。因此恰有一个特征标 $\chi$ 满足 $m_\chi n_\chi \ne 0$，并且对它而言 $m_\chi = n_\chi = 1$。
:::

我们把 $\xi^\lambda$ 和 $\varepsilon\xi^{\lambda'}$ 的公共组成因子记作 $\chi^\lambda$。对于 $\lambda = (2, 2)$，由 @sec:symr-young-modules 得到 $\lambda' = (2, 2)$，以及 $\xi^{(2, 2)} = 1 + \chi_3 + \chi_2$。符号扭转是 $\operatorname{sgn} + \chi_3' + \chi_2$，所以 $\chi^{(2, 2)} = \chi_2$。

::: theorem thm:symr-irreducibles ($S_n$ 的不可约特征标) {lean="none: the proof needs the inner products of the Young permutation characters and the construction of the characters chi^lambda, which is long and left to a later pass"}
对于 $n$ 的划分 $\lambda$，特征标 $\chi^\lambda$ 互不相同，并且它们恰好是 $S_n$ 的全部不可约特征标。
:::

::: proof
设 $\chi^\lambda = \chi^\mu$。这个特征标是 $\xi^\lambda$ 和 $\varepsilon\xi^{\mu'}$ 的组成因子，所以 $\langle \xi^\lambda, \varepsilon\xi^{\mu'} \rangle \ge 1$。由 @thm:symr-unique-common 得 $\mu \trianglerighteq \lambda$。同理 $\lambda \trianglerighteq \mu$，所以 $\lambda = \mu$。因此我们有 $p(n)$ 个不同的不可约特征标。由 @prop:symr-class-count 可知没有别的了。
:::

## 共轭划分

划分的共轭对应于特征标的符号扭转（@fig:symr-conjugate）。

::: proposition prop:symr-conjugate (平凡特征、符号特征和标准特征，以及共轭) {lean="none: the proof needs the inner products of the Young permutation characters and the construction of the characters chi^lambda, which is long and left to a later pass"}
设 $n \ge 2$，设 $\pi$为 $S_n$在 $\{1, \dots, n\}$上的置换特征。

1. $\chi^{(n)} = 1$ 和 $\chi^{(1^n)} = \varepsilon$。
2. $\chi^{(n - 1, 1)} = \pi - 1$，这是标准表示的特征标（@prop:rgal-sign-standard）。
3. 对 $n$ 的每个划分 $\lambda$，都有 $\chi^{\lambda'} = \varepsilon\chi^\lambda$。
:::

::: figure fig:symr-conjugate {fig=a8-symr-conjugate width=0.95}
$\lambda = (4, 2, 1)$ 的图和它关于对角线的反射，即 $\lambda' = (3, 2, 1, 1)$ 的图。反射交换行与列，作用在特征标上时乘以符号：$\chi^{\lambda'} = \varepsilon\chi^\lambda$。对角线上的方格保持不动。
:::

::: proof
1. 由于 $S_{(n)} = S_n$，所以 $\xi^{(n)} = 1$，而它唯一的组成因子是 $1$。特征标 $\chi^{(1^n)}$ 是 $\varepsilon\xi^{(1^n)'} = \varepsilon\xi^{(n)} = \varepsilon$ 的组成因子，所以它是 $\varepsilon$。
2. 由@sec:symr-young-modules，得$\xi^{(n - 1, 1)} = \pi$。$S_n$在$n$个点上的作用是双重传递的，因此$\pi = 1 + (\pi - 1)$在$\pi - 1$上不可约（@thm:indr-doubly-transitive）。$\chi^{(n - 1, 1)}$是$\pi$的一个构成因子，它与$\chi^{(n)} = 1$相差@thm:symr-irreducibles，所以它是$\pi - 1$。
3. 由于 $\varepsilon^2 = 1$ 和 $|\varepsilon| = 1$，乘以 $\varepsilon$ 保持内积不变。它把不可约特征标映成不可约特征标。特征标 $\chi^{\lambda'}$ 是 $\xi^{\lambda'}$ 和 $\varepsilon\xi^{\lambda''} = \varepsilon\xi^\lambda$ 的公共组成因子。所以 $\varepsilon\chi^{\lambda'}$ 是 $\varepsilon\xi^{\lambda'}$ 和 $\xi^\lambda$ 的公共组成因子。由 @thm:symr-unique-common 可知它就是 $\chi^\lambda$，因此 $\chi^{\lambda'} = \varepsilon\chi^\lambda$。
:::

这证明了@sec:symr-opening的名称。对于$S_4$、$\chi^{(3, 1)} = \pi - 1 = \chi_3$和$\chi^{(2, 1, 1)} = \varepsilon\chi_3 = \chi_3'$，以及$\chi^{(2, 2)} = \chi_2$留待以后处理。对于$S_3$，$\chi^{(2, 1)} = \pi - 1 = 2, 0, -1$。当$\lambda = \lambda'$时，第3部分说明$\varepsilon\chi^\lambda = \chi^\lambda$，因此$\chi^\lambda$在奇置换下消失。特征$\chi_2 = \chi^{(2, 2)}$表明这一点。

::: check chk:symr-characters
1. 利用 @thm:symr-unique-common 计算 $S_4$ 的 $\langle \xi^{(3, 1)}, \varepsilon\xi^{(2, 1, 1)} \rangle$ 和 $\langle \xi^{(2, 2)}, \varepsilon\xi^{(3, 1)} \rangle$。
2. $S_5$ 的哪些特征标 $\chi^\lambda$ 在所有奇置换处取值为零？
3. 证明 $\chi^{(2, 1^{n - 2})} = \varepsilon(\pi - 1)$。
:::
