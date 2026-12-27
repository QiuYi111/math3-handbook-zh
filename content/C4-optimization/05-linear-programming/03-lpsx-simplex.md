---
title: 单纯形法
---

从饮食区域的顶点$(6, 0)$出发，此时成本为$18$。从该点出发有两条边：一条沿轴$x_2 = 0$，另一条沿直线$x_1 + 3x_2 = 6$。沿轴移动时成本上升；沿直线移动时成本下降，并一直下降到该边的另一端——顶点$(\frac32, \frac32)$。本节把这种移动过程写成代数形式，适用于任意维数的问题。

## 检验数

固定一个可行基$B$，其基本可行解为$x$。$Ax' = b$的每个解$x'$都由其非基分量决定，因为$A_B x'_B = b - \sum_{j \in N} x'_j A_j$。于是，$x'$的成本也是非基分量的函数，其系数就是检验数。

::: definition def:lpsx-reduced-cost (检验数)
设$B$是一个基，$y \in \mathbb{R}^m$满足$A_B^{\mathsf T} y = c_B$。列$j$的**检验数**为
$$ \bar c_j = c_j - \langle y, A_j \rangle = c_j - \langle c_B, A_B^{-1} A_j \rangle . $$ {#eq:lpsx-reduced-cost}
$y_i$是$B$的单纯形乘子。
:::

::: lean def:lpsx-reduced-cost
:::

基列的检验数为$0$，因为$\langle y, A_{B(i)} \rangle = (A_B^{\mathsf T} y)_i = c_{B(i)}$。

::: proposition prop:lpsx-cost-identity (用非基变量表示成本)
设$x$是$B$的基本解。对每个满足$Ax' = b$的$x'$，
$$ \langle c, x' \rangle = \langle c, x \rangle + \sum_{j \in N} \bar c_j x'_j . $$ {#eq:lpsx-cost-identity}
:::

::: proof
由于$\bar c = c - A^{\mathsf T} y$和$\bar c_B = 0$，我们得到$\langle c, x' \rangle - \langle y, Ax' \rangle = \langle \bar c, x' \rangle = \sum_{j \in N} \bar c_j x'_j$。另外$\langle y, Ax' \rangle = \langle y, b \rangle = \langle y, A_B x_B \rangle = \langle A_B^{\mathsf T} y, x_B \rangle = \langle c_B, x_B \rangle = \langle c, x \rangle$。
:::

::: lean prop:lpsx-cost-identity
:::

::: proposition prop:lpsx-optimality-test (最优性检验)
如果$x$是$B$的基本可行解，且对所有$j$都有$\bar c_j \ge 0$，那么$x$是最优的。
:::

::: proof
对$x' \in P$，有$x'_j \ge 0$，所以@eq:lpsx-cost-identity中求和式的每一项都是$\ge 0$，且$\langle c, x' \rangle \ge \langle c, x \rangle$。
:::

::: lean prop:lpsx-optimality-test
:::

若某个$\bar c_s < 0$，则由@eq:lpsx-cost-identity，当$x_s$从$0$增大，而其他非基变量保持为$0$时，成本下降。令$d = A_B^{-1} A_s$。满足$x'_s = \theta$且其余$j \in N$满足$x'_j = 0$的点是
$$ x'_B = x_B - \theta d , \qquad x'_s = \theta , \qquad \langle c, x' \rangle = \langle c, x \rangle + \theta \, \bar c_s . $$ {#eq:lpsx-edge}
他们停留在$P$中，直到$x_B - \theta d \ge 0$为止。几何上，具有$\theta \ge 0$的点构成一条从$x$出发的射线，沿该射线所有约束$x_j = 0$、$j \in N$、$j \ne s$均保持活跃。这些是$n - m - 1$个独立的约束，因此当$x$是一个恰好有$n - m$个零项的顶点时，该射线沿着$P$的一条边延伸。

::: proposition prop:lpsx-ratio-test (比值判别法) {lean="none: the proof that the new list is a feasible basis needs long matrix algebra that Mathlib does not have"}
设$B$是一个可行基，设$\bar c_s < 0$，且$d = A_B^{-1} A_s$有一个正分量。设
$$ \theta^* = \min \Big\{ \frac{x_{B(i)}}{d_i} : d_i > 0 \Big\} , $$ {#eq:lpsx-ratio}
并设$r$是取得最小值的下标。那么在$B(r)$的位置换成$s$后得到的列表$B'$是一个可行基。它的基本解是点@eq:lpsx-edge，其中$\theta = \theta^*$，其成本为$\langle c, x \rangle + \theta^* \bar c_s$；当$\theta^* > 0$时，它低于$\langle c, x \rangle$。
:::

::: proof
$A_B$的列是$\mathbb{R}^m$的一组基，且$A_s = A_B d = \sum_i d_i A_{B(i)}$，其中$d_r \ne 0$。因此$A_{B(r)}$是$A_s$与$B$的其他列的线性组合，而$B'$的列也张成$\mathbb{R}^m$。所以$A_{B'}$可逆。设$x'$为@eq:lpsx-edge所给的点，其中$\theta = \theta^*$。当$d_i \le 0$时，$x'_{B(i)} = x_{B(i)} - \theta^* d_i \ge 0$。当$d_i > 0$时，由$\theta^* \le x_{B(i)} / d_i$得$x'_{B(i)} \ge 0$，且仅当$i = r$时取等号。所以$x' \ge 0$，$Ax' = b$，且$x'$与$B'$相差$0$。由@eq:lpsx-basic可知它是$B'$的基本解。
:::

规则@eq:lpsx-ratio是**比值检验法**。它选出在$x_s$增大时最先达到$0$的基本变量$x_{B(r)}$，这个变量离开基。变量$x_s$进入基。如果$d$中没有正分量，行走就不会停止。

::: proposition prop:lpsx-unbounded (无界性)
设$B$是一个可行基，设$\bar c_s < 0$，且设$d = A_B^{-1} A_s \le 0$。那么对所有$\theta \ge 0$，点@eq:lpsx-edge都在$P$中，并且$p^* = -\infty$。
:::

::: proof
对于$d \le 0$，且$\theta \ge 0$，有$x_B - \theta d \ge x_B \ge 0$，并且成本$\langle c, x \rangle + \theta \bar c_s$趋于$-\infty$。
:::

::: lean prop:lpsx-unbounded
:::

证明中的射线是无界性的证书：它是一个方向$z$，满足$Az = 0$，$z \ge 0$和$\langle c, z \rangle < 0$。

## 表格

**单纯形法**重复同一步：检验缩减成本，选一个满足$\bar c_s < 0$的进基列$s$，用比值检验求出离基行$r$，然后做交换。这一步需要的所有数都能放进一张表里。

::: definition def:lpsx-tableau (单纯形表)
**单纯形表**是可行基$B$的$(m + 1) \times (n + 1)$数组
$$ \begin{array}{c|c} A_B^{-1} A & A_B^{-1} b \\ \hline \bar c^{\mathsf T} & -\langle c_B, x_B \rangle \end{array} $$
上半部分的行$i$属于基本变量$x_{B(i)}$，它最后一个元素是$x_{B(i)}$的值。最下面一行是缩减成本，最后一个位置是$x$的成本的相反数。
:::

::: lean def:lpsx-tableau
:::

上半部分的第$j$列是$A_B^{-1} A_j$，所以第$s$列就是比值检验用的向量$d$，基本变量对应的列构成单位矩阵。以元素$(r, s)$为主元做一次枢轴运算，就是高斯-约旦消元的一步。它把第$r$行除以$d_r$，再从其他行（包括最下面一行）减去它的倍数，使第$s$列的其他元素都变为零。

::: proposition prop:lpsx-pivot (枢轴运算后得到下一张单纯形表) {lean="none: the proof that the pivot gives the new tableau needs long row operation algebra"}
设$B'$是@prop:lpsx-ratio-test给出的基。以元素$(r, s)$为主元做枢轴运算，就把$B$的表变成$B'$的表。
:::

::: proof
行运算从左边给上半部分乘上一个可逆矩阵$E$，因此新的上半部分是$M [A \mid b]$，其中$M = E A_B^{-1}$可逆。在它里面，$B'$的列是单位向量，并按$B'$的顺序排列，所以$M A_{B'} = I$且$M = A_{B'}^{-1}$。最下面一行开始时是$[c^{\mathsf T} - y^{\mathsf T} A \mid -\langle y, b \rangle]$，而枢轴运算从它减去$[A \mid b]$的各行的线性组合。所以它仍具有$[c^{\mathsf T} - y'^{\mathsf T} A \mid -\langle y', b \rangle]$的形式，其中$y'$为某个向量。它在$B'$的各列上的元素是$0$，所以$A_{B'}^{\mathsf T} y' = c_{B'}$。因此$y'$就是$B'$的单纯形乘子向量，且$\langle y', b \rangle = \langle c_{B'}, x'_{B'} \rangle$，这与@prop:lpsx-cost-identity的证明相同。
:::

选择$s$的规则称为枢轴规则。丹齐格规则选缩减成本最负的列。它是按每单位$x_s$计最陡下降的规则。布兰德的@sec:lpsx-degeneracy规则选第一个缩减成本为负的列。

::: algorithm alg:lpsx-tableau (表格形式的单纯形法) {lean="none: Mathlib has no simplex method, and a Lean version with a proof of correctness would be long"}
输入：一个可行基$B$的单纯形表，以及一个枢轴规则。
1. 如果对所有$j$都有$\bar c_j \ge 0$：停止，$x$是最优的
2. 按枢轴规则选一个满足$\bar c_s < 0$的$s$
3. 如果列$s$在上半部分没有正分量：停止，$p^* = -\infty$
4. 用比值检验@eq:lpsx-ratio选出$r$；若并列，取基本变量下标最小的那一行
5. 以$(r, s)$为主元做枢轴运算，令$B(r) \leftarrow s$，然后回到第1步
:::

程序包`simplex`用精确有理数运算存储单纯形表，使用Go语言的类型`big.Rat`，以便测试可以检查每一个元素。第5步的枢轴运算如下：

```go file=examples/C4/simplex/simplex.go region=pivot
p := new(big.Rat).Inv(t.T[r][s])
for j := range t.T[r] {
    t.T[r][j].Mul(t.T[r][j], p) // row r divided by the pivot
}
clear := func(row []*big.Rat) { // row − row[s] · (row r)
    f := new(big.Rat).Set(row[s])
    if f.Sign() == 0 {
        return
    }
    for j := range row {
        row[j].Sub(row[j], new(big.Rat).Mul(f, t.T[r][j]))
    }
}
for i := range t.T {
    if i != r {
        clear(t.T[i])
    }
}
clear(t.R)
t.Basis[r] = s
t.Pivots++
```

在两种规则下选择进基列以及比率检验：

```go file=examples/C4/simplex/simplex.go region=entering
s := -1
for j := 0; j < len(t.R)-1; j++ {
    if t.R[j].Sign() >= 0 {
        continue
    }
    if rule == Bland {
        return j // the first negative reduced cost
    }
    if s < 0 || t.R[j].Cmp(t.R[s]) < 0 {
        s = j // the most negative reduced cost
    }
}
return s
```

```go file=examples/C4/simplex/simplex.go region=ratio-test
n := len(t.R) - 1
r := -1
var best *big.Rat
for i := range t.T {
    if t.T[i][s].Sign() <= 0 {
        continue
    }
    ratio := new(big.Rat).Quo(t.T[i][n], t.T[i][s]) // how far x_s can rise before x_Basis[i] reaches 0
    if r < 0 || ratio.Cmp(best) < 0 || (ratio.Cmp(best) == 0 && t.Basis[i] < t.Basis[r]) {
        r, best = i, ratio
    }
}
return r
```

## 表格法解饮食问题

从角点$(6, 0)$处的基$x_1, s_1, s_2$出发。它的单纯形表（各列为$x_1, x_2, s_1, s_2, s_3$）是
$$ \begin{array}{c|ccccc|c} & x_1 & x_2 & s_1 & s_2 & s_3 & \\ \hline x_1 & 1 & 3 & 0 & 0 & -1 & 6 \\ s_1 & 0 & 5 & 1 & 0 & -2 & 8 \\ s_2 & 0 & 2 & 0 & 1 & -1 & 3 \\ \hline & 0 & -7 & 0 & 0 & 3 & -18 \end{array} $$
$x_2$的缩减成本是$-7$：第二种食物每增加一个单位，成本就降低$7$，同时$x_1$、$s_1$和$s_2$相应调整，使各方程仍然成立，而$s_3$保持为$0$。因此$x_2$进基。它所在列的比值是$6/3 = 2$、$8/5$和$3/2$。最小的是$\frac32$，位于$s_2$所在的行，所以$s_2$离基，第二个需求成为等式。枢轴运算得到角点$(\frac32, \frac32)$，其成本为$18 - 7 \cdot \frac32 = \frac{15}2$。在新表中，只有$s_3$的缩减成本为负，即$-\frac12$。它的比值是$3$和$1$，所以$s_1$离基，行走在点$(1, 2)$结束，成本为$7$。最下面一行最后一行为$(0, 0, 1, 1, 0 \mid -7)$，其中没有负元素。@fig:lpsx-tableau展示了这三张表。

::: figure fig:lpsx-tableau {fig=c4-lpsx-tableau width=0.95}
饮食问题的三张单纯形表：从成本为$18$的角点$(6, 0)$出发，经过成本为$\frac{15}2$的点$(\frac32, \frac32)$，到成本为$7$的点$(1, 2)$。每张表中，每个基本变量占一行，最下面一行是缩减成本。枢轴元素用方框标出：$2$在$x_2$的列中，$\frac12$在$s_3$的列中。最后一张表的最下面一行没有负元素，所以最后的基是最优的。
:::

这次行走用了两次枢轴运算，而枚举@sec:lpsx-geometry要解十个方程组。@fig:lpsx-vertices展示了在立方体$[0, 1]^3$被$x + y + z \le \frac52$截出的空间中做的一次行走，用来求$x + 2y + 3z$的最大值；这里的截平面是来自@fig:cvxs-polytope的。

::: figure fig:lpsx-vertices {fig=c4-lpsx-vertices width=0.95}
截立方体上的单纯形法：从原点出发，到达$x + 2y + 3z$的最大值点$(\frac12, 1, 1)$，最大值为$\frac{11}2$。每一步都沿一条棱走。（a）丹齐格规则先增大系数最大的变量$z$，共进行$3$次枢轴运算。（b）布兰德规则先增大$x$，共进行$4$次枢轴运算。
:::

## 终止

每个主元伴随$\theta^* > 0$使成本降低。若$\theta^* = 0$，则基发生变化但点保持不变。这种情况仅当某个基本变量为$0$时发生。

::: theorem thm:lpsx-simplex-finite (单纯形法结束) {lean="none: the claim is about runs of the simplex method, which has no Lean version in Mathlib"}
假设@eq:lpsx-standard的每个基本可行解都满足$x_B > 0$。那么无论采用哪个枢轴规则，@alg:lpsx-tableau都会在有限次枢轴运算后停止，结果要么是一个最优基本可行解，要么是一列能证明$p^* = -\infty$的列。
:::

::: proof
每次枢轴运算中，$x_{B(r)} > 0$且$d_r > 0$，所以$\theta^* > 0$，由@prop:lpsx-ratio-test可知成本严格下降。一个基决定它的点和成本，所以不会有两个相同的基。基至多有$\binom{n}{m}$个，因此该方法最多经过$\binom{n}{m}$次枢轴运算就停止。它在第1步停止时@prop:lpsx-optimality-test成立，或在第3步停止时@prop:lpsx-unbounded成立。
:::

这个界$\binom{n}{m}$远高于实际中的情况。在饮食问题上，该方法做了$2$次枢轴运算，访问了$10$个基中的$3$个，而@sec:lpsx-applications统计了更大问题上的枢轴运算次数。

::: check chk:lpsx-simplex
在第一个饮食单纯形表中，假设第二种食物的价格是$5$，而不是$2$。计算角点$(6, 0)$处$x_2$的缩减成本。现在哪个变量进基？
:::
