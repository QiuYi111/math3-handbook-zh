---
title: 赫尔米特标准形
---

## 行只能移动

Smith 标准形使用对行和列的操作。行操作保持由行张成的子群不变。若 $H = UA$ 以 $U$ 可逆于 $\mathbb{Z}$，则 $H$ 的每一行都是 $A$ 的行的整数线性组合，且 $A = U^{-1}H$ 的每一行都是 $H$ 的行的整数线性组合。仅用行操作一般无法达到对角矩阵，但可以达到阶梯形，再加上一条规则，阶梯形是唯一的。

::: definition def:pidm-hermite-form (赫尔米特标准形)
一个$m \times n$整数矩阵$H$处于**Hermite 标准形**，是指对某个$r \geq 0$，有：

1. 第$1, \dots, r$行非零，第$r + 1, \dots, m$行全为零；
2. 第 $i$ 行的第一个非零项，即它的主元，位于第 $j_i$ 列，对应 $j_1 < j_2 < \dots < j_r$；
3. 每个主元都是正数；
4. 每个主元上方的元素都被化为零：$0 \leq h_{k j_i} < h_{i j_i}$对于$k < i$。
:::

::: lean def:pidm-hermite-form
:::

条件1和条件2构成一个阶梯，因此每个主元下方的元素是$0$。整数$r$是$H$的秩，非零行彼此线性无关。在域$\mathbb{Z}$上，一般情况下无法通过行变换得到主元$1$，条件4将“主元上方的元素是$0$”改为“它们是模主元的余数”。

::: theorem thm:pidm-hermite (赫尔米特标准形) {lean="none: Mathlib has no Hermite normal form"}
设$A$为一个$m \times n$整数矩阵。

1. 存在一个可逆的整数矩阵 $U$，使得 $H = UA$处于赫尔米特标准形。
2. $H$由子群$\Lambda \subseteq \mathbb{Z}^n$决定，该子群由$A$的行生成。因此，两个$m \times n$矩阵$A$和$B$具有相同的赫尔米特标准形，当且仅当$B = VA$成立，其中$V$是可逆整数矩阵。
:::

::: proof
1. 我们从左到右逐列处理，用一个计数$r$记录已找到的主元个数，初始为$r = 0$。在第$j$列，看第$r + 1, \dots, m$行中的元素。如果它们全是$0$，就转到下一列。否则用行变换对它们执行辗转相除法。把非零$|h_{ij}|$最小的一行移到第$r + 1$行，并从每个下面的行中减去第$r + 1$行的某个倍数，倍数由带余除法确定。每一轮要么使第$r + 1$行以下的元素全变为零，要么使最小的非零绝对值变小，所以过程会停止。如果第$r + 1$行的元素为负，就改变这一行的符号。然后，对每个$k \leq r$，从第$k$行中减去第$r + 1$行的$\lfloor h_{kj} / h_{r+1, j} \rfloor$倍，这会把$h_{kj}$放进$[0, h_{r+1, j})$，并把$1$加到$r$上。这些变换只改变第$j$列及之后的列在第【r】行以上的部分，所以之前主元的工作保持有效。每一步都是左乘一个可逆矩阵，而$U$就是这些矩阵的乘积。

2. 设 $H$ 为赫尔米特标准形，其行为 $h_1, \dots, h_m$，主元为 $p_i = h_{i j_i}$；$\Lambda$ 是其行向量的张成空间，也是 $A$ 的行向量的张成空间。每个 $v \in \Lambda$ 都可写成 $v = \sum_{i \leq r} c_i h_i$，其中 $c_i$ 是整数。若 $c_s$ 是第一个非零系数，则由阶梯形可知，$v$ 的第一个非零元素是第 $j_s$ 列中的 $c_s p_s$。因此，主元列 $j_1, \dots, j_r$ 就是 $\Lambda$ 中有某个向量的第一个非零元素所在的列。主元 $p_s$ 是 $\Lambda$ 中从第 $j_s$ 列开始的向量里最小的正的首项。两者都只依赖于 $\Lambda$。

现在设 $H'$ 是另一个赫尔米特标准形矩阵，其行 $h'_i$ 张成 $\Lambda$。它有相同的主元列和主元。假设对某个 $i \leq r$ 有 $h_i \neq h'_i$。差 $d = h_i - h'_i$ 属于 $\Lambda$，并且前 $j_i$ 列均为 $0$，因为两行在这一部分都以 $p_i$ 开头。写成 $d = \sum c_k h_k$。由上一段，第一个非零系数是某个 $c_s$，满足 $s > i$，且 $d$ 在第 $j_s$ 列的元素是 $c_s p_s \neq 0$。但由条件4，$h_{i j_s}$ 和 $h'_{i j_s}$ 都属于 $[0, p_s)$，所以它们的差的绝对值小于 $p_s$。矛盾，故 $H = H'$。

若 $B = VA$，则 $A$ 的行与 $B$ 的行张成同一个 $\Lambda$，因此二者的赫尔米特标准形相同。反之，若 $UA = H = U'B$，则 $B = U'^{-1}UA$。
:::

该定理给出了$\mathbb{Z}^n$的子群的正规形式，因为每个子群都由有限个向量张成（@thm:fab-subgroup-free）。Smith 正规形无法实现这一点：它描述的是商群$\mathbb{Z}^n / \Lambda$的同构类，而许多不同的子群具有同构的商群。

::: example ex:pidm-hermite-circulant (循环矩阵)
取 @ex:pidm-circulant 的循环矩阵的行。第 $1$ 列中最小的元素是第 $2$ 行的 $2$。交换 $R_1$ 与 $R_2$，再交换 $R_2 - 2R_1$ 与 $R_3 - 3R_1$：
$$ \begin{pmatrix} 4 & 6 & 2 \\ 2 & 4 & 6 \\ 6 & 2 & 4 \end{pmatrix} \to \begin{pmatrix} 2 & 4 & 6 \\ 0 & -2 & -10 \\ 0 & -10 & -14 \end{pmatrix} \to \begin{pmatrix} 2 & 4 & 6 \\ 0 & -2 & -10 \\ 0 & 0 & 36 \end{pmatrix} \to \begin{pmatrix} 2 & 0 & -14 \\ 0 & 2 & 10 \\ 0 & 0 & 36 \end{pmatrix} \to \begin{pmatrix} 2 & 0 & 22 \\ 0 & 2 & 10 \\ 0 & 0 & 36 \end{pmatrix} . $$
第二步是 $R_3 - 5R_2$。第三步改变 $R_2$ 的符号，并用 $R_1 - 2R_2$ 把 $4$ 约化到新主元 $2$ 上方。最后约化 $36$ 上方的元素：$-14 = (-1) \cdot 36 + 22$，所以 $R_1 + R_3$，而 $10$ 已在 $[0, 36)$ 中。主元之积为 $2 \cdot 2 \cdot 36 = 144 = \det A$。
:::

## 算法

::: algorithm alg:pidm-hermite (赫尔米特标准形) {lean="none: the proof that the method is correct rests on the Hermite normal form, which is not in Lean yet"}
输入：一个 $m \times n$ 整数矩阵 $A$。输出：处于赫尔米特标准形的 $H$，一个满足 $H = UA$ 的可逆矩阵 $U$，以及秩 $r$。

1. $H \gets A$, $U \gets I_m$, $r \gets 0$
2. 对 $j = 1, 2, \dots, n$，当 $r < m$ 时：
3. | 重复：在满足 $h_{ij} \neq 0$ 的行 $i > r$ 中，把 $|h_{ij}|$ 最小的一行移到第 $r + 1$ 行，并从每一行 $i > r + 1$ 中减去 $\operatorname{quo}(h_{ij}, h_{r+1, j})$ 倍的 $r + 1$ 行，直到对所有 $i > r + 1$ 都有 $h_{ij} = 0$
4. | 若$h_{r+1, j} = 0$，则转至下一个$j$
5. | 若 $h_{r+1, j} < 0$，则把第 $r + 1$ 行变号
6. | 对 $k = 1, \dots, r$：从第 $k$ 行中减去 $\lfloor h_{kj} / h_{r+1, j} \rfloor$ 倍的 $r + 1$ 行
7. | $r \gets r + 1$
8. 返回 $H$，$U$，$r$

对 $H$ 的每一步操作，同时也对 $U$ 做同样的操作。算法写下的每个数，都是若干可逆整数矩阵（满足 $A$）之积的一个元素，但对大矩阵这些元素会增长得很快。
:::

`examples/A6/pidwork`中的第5到第7步，保持$U$位于$H$旁边：

```go file=examples/A6/pidwork/pidwork.go region=hermite
if h[r][j].Sign() < 0 { // make the pivot positive
    for k := range h[r] {
        h[r][k].Neg(h[r][k])
    }
    for k := range u[r] {
        u[r][k].Neg(u[r][k])
    }
}
for i := 0; i < r; i++ {
    q := new(big.Int).Div(h[i][j], h[r][j]) // floor, as h[r][j] > 0
    subRow(h, i, r, q)
    subRow(u, i, r, q)
}
r++
```

函数`Div`的`math/big`在除数为正时向$-\infty$取整，这即是第6步的向下取整。

## 平面的子格

有限指数 $n$ 的子群 $\Lambda \subseteq \mathbb{Z}^2$ 的秩为 $2$。它的赫尔米特标准形有两个非零行，由阶梯形可知它是
$$ \begin{pmatrix} a & b \\ 0 & d \end{pmatrix}, \qquad a, d > 0, \quad 0 \leq b < d , $$
其中 $ad = n$，因为指数是行列式的绝对值（@prop:fab-index-det）。由 @thm:pidm-hermite，每个 $\Lambda$ 恰有这样一个基。这就是 @prop:snf-sublattice-count 的列表，所以 A4 早已在平面中写出了赫尔米特标准形，其计数 $\sigma(n) = \sum_{d \mid n} d$ 就是这些矩阵的个数。@fig:pidm-hermite 展示了一个子群的两个基，@fig:pidm-sublattices 展示了 @ex:snf-index-four 中指数为 $4$ 的七个格。

::: figure fig:pidm-hermite {fig=a6-pidm-hermite width=0.9}
子群 $\Lambda \subseteq \mathbb{Z}^2$ 的指数为 $8$，由 $(3, 1)$ 和 $(1, 3)$ 张成。左：这个基的基本区域。右：它的赫尔米特基 $(1, 3)$、$(0, 8)$ 的基本区域，这是唯一形如 $(a, b)$、$(0, d)$ 且满足 $0 \leq b < d$ 的基。两个基本区域的面积都是 $8$，且 $\Lambda$ 是满足 $y \equiv 3x \pmod 8$ 的 $(x, y)$ 的集合。
:::

::: figure fig:pidm-sublattices {fig=a6-pidm-sublattices width=0.95}
$\mathbb{Z}^2$ 中指数为 $4$ 的七个子群，各有其赫尔米特基 $(a, b)$、$(0, d)$ 和商群。其中六个商群是 $\mathbb{Z}/4$；中间的子群 $2\mathbb{Z}^2$ 的商群是 $\mathbb{Z}/2 \oplus \mathbb{Z}/2$。
:::

在$\mathbb{Z}^3$中，相同的计数方法适用于上三角矩阵。@exr:pidm-hermite-count计算指数为$p$的子群数量。

## 整数域上的线性方程组

Smith 标准形可用来求解整数线性方程组。设 $R$ 为主理想整环，$A$ 为 $R$ 上的 $m \times n$ 矩阵，且 $b \in R^m$。我们求所有满足 $Ax = b$ 的 $x \in R^n$。

::: theorem thm:pidm-integer-systems (主理想整环上的线性系统) {lean="none: this library has not stated the divisibility test and the form of the solutions yet"}
设$D = PAQ$为$A$的Smith标准形，其非零对角元为$d_1, \dots, d_r$，且设$c = Pb$。

1. 系统$Ax = b$在$R^n$中有解，当且仅当$d_i \mid c_i$对$i \leq r$成立，且$c_i = 0$对$r < i \leq m$成立。
2. 此时解为
$$ x = Q y, \qquad y = (c_1/d_1, \dots, c_r/d_r, t_{r+1}, \dots, t_n), \qquad t_{r+1}, \dots, t_n \in R \text{ arbitrary} , $$ {#eq:pidm-solutions}
所以它们构成$x_0 + Rq_{r+1} + \dots + Rq_n$，其中$x_0 = Q(c_1/d_1, \dots, c_r/d_r, 0, \dots, 0)$和$q_{r+1}, \dots, q_n$是$Q$的最后$n - r$列。
3. 这些列构成模 $\{x \in R^n : Ax = 0\}$ 的基。
:::

::: proof
因为 $Q$ 在 $R$ 上可逆，映射 $y \mapsto Qy$ 是 $R^n$ 到自身的双射。因为 $P$ 可逆，$Ax = b$ 成立当且仅当 $PAx = Pb$。所以 $x = Qy$ 是 $Ax = b$ 的解当且仅当 $Dy = c$。方程 $Dy = c$ 的第 $i$ 行说明：对 $i \leq r$ 有 $d_i y_i = c_i$，对 $i > r$ 有 $0 = c_i$。因为 $R$ 是整环，这些方程有解当且仅当第1部分的条件成立；此时对 $i \leq r$ 有 $y_i = c_i / d_i$，而 $y_{r+1}, \dots, y_n$ 为自由变量。这就得到第2部分。对第3部分，取 $b = 0$，则 $c = 0$：解是满足 $y = (0, \dots, 0, t_{r+1}, \dots, t_n)$ 的 $Qy$，即组合 $\sum t_k q_k$。这些 $q_k$ 线性无关，因为它们是可逆矩阵 $Q$ 的列。
:::

若 $A$ 是方阵且 $\det A \neq 0$，该定理给出 A3 中的 @exr:fab-smith-1861 判别法。

::: example ex:pidm-system (两个方程、三个未知数的方程组)
在整数中求解 $2x_1 + 4x_2 + 6x_3 = b_1$、$4x_1 + 6x_2 + 8x_3 = b_2$。变换 $C_2 - 2C_1$、$C_3 - 3C_1$、$R_2 - 2R_1$、$C_3 - 2C_2$ 和 $-R_2$ 给出
$$ PAQ = \begin{pmatrix} 2 & 0 & 0 \\ 0 & 2 & 0 \end{pmatrix}, \qquad P = \begin{pmatrix} 1 & 0 \\ 2 & -1 \end{pmatrix}, \qquad Q = \begin{pmatrix} 1 & -2 & 1 \\ 0 & 1 & -2 \\ 0 & 0 & 1 \end{pmatrix} . $$
这里 $c = Pb = (b_1, 2b_1 - b_2)$。由第1部分可知，解存在的条件是 $b_1$ 和 $2b_1 - b_2$ 为偶数，即 $b_1$ 和 $b_2$ 均为偶数。对于 $b = (4, 2)$、$c = (4, 6)$ 和 $y = (2, 3, t)$，所以
$$ x = Q y = (-4, 3, 0) + t\,(1, -2, 1), \qquad t \in \mathbb{Z} . $$
在 $\mathbb{Q}$ 上，每个 $b$ 都使方程组有解，因为 $A$ 的秩为 $2$。在 $\mathbb{Z}$ 上，右端 $b = (1, 0)$ 无解，因为 $2x_1 + 4x_2 + 6x_3$ 是偶数。
:::

::: algorithm alg:pidm-solve (线性方程组的整数解) {lean="none: the method needs the Smith form of an integer matrix as a product with invertible matrices, which Mathlib does not have"}
输入：一个$m \times n$整数矩阵$A$和$b \in \mathbb{Z}^m$。输出：“无解”，或$x_0$以及解空间的一个基$q_{r+1}, \dots, q_n$，形式如@eq:pidm-solutions中的$Ax = 0$。

1. 用 @alg:snf-smith 计算 $D = PAQ$，并求其秩 $r$
2. $c \gets Pb$
3. 对于$i = 1, \dots, m$：若$i > r$且$c_i \neq 0$，或$i \leq r$且$d_i \nmid c_i$，则返回“无解”
4. $y \gets (c_1/d_1, \dots, c_r/d_r, 0, \dots, 0)$
5. 返回 $x_0 = Qy$ 和 $Q$ 的 $r + 1, \dots, n$ 列
:::

`examples/A6/pidwork` 中的第3步，使用 `examples/A4/smith` 的 Smith 标准形：

```go file=examples/A6/pidwork/pidwork.go region=solve
for i := range c {
    if i >= s.Rank {
        if c[i].Sign() != 0 {
            return Solution{}, ErrNoSolution // the row 0 = c_i
        }
        continue
    }
    q, r := new(big.Int).QuoRem(c[i], s.D[i][i], new(big.Int))
    if r.Sign() != 0 {
        return Solution{}, ErrNoSolution // d_i does not divide c_i
    }
    y[i] = q
}
```

::: check chk:pidm-hermite
1. 求 $\begin{pmatrix} 4 & 6 \\ 6 & 4 \end{pmatrix}$ 的赫尔米特标准形。
2. $(1, 2), (3, 4)$ 的行和 $(1, 0), (0, 2)$ 的行张成 $\mathbb{Z}^2$ 的同一个子群吗？
3. 求$4x + 6y = 10$的所有整数解。
:::
