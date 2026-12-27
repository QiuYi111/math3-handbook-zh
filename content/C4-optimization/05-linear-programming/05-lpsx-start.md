---
title: 开始该方法
---

单纯形法开始时需要一个可行基。对于饮食问题，我们通过看图找到了一个。对于形如$Ax \le b$且$b \ge 0$的问题，松弛变量就给出一个可行基，因为$x = 0$是可行点。一般情况下，可行点是未知的，问题也可能没有可行点。本节通过求解另一个线性规划来找到第一个基，这个新问题有一个明显的起点。

## 第一阶段

把$Ax = b$中满足$b_i < 0$的每一行乘以$-1$。这既不改变问题，也不改变其可行集，现在有$b \ge 0$。在每一行中加入一个人工变量$a_i \ge 0$，并最小化它们之和：
$$ \text{minimize } \ \sum_{i=1}^m a_i \quad \text{subject to} \quad Ax + a = b , \quad x \ge 0 , \quad a \ge 0 . $$ {#eq:lpsx-phase-one}
$a$的各列构成单位矩阵，所以人工变量构成一个基，基本可行解为$x = 0$、$a = b$。问题@eq:lpsx-phase-one就是第一阶段问题。

::: proposition prop:lpsx-phase-one (第一阶段) {lean="none: the claim is about runs of the simplex method, which has no Lean version in Mathlib"}
设$b \ge 0$，从人工变量构成的基出发，用@alg:lpsx-tableau结合 Bland 规则求解@eq:lpsx-phase-one。该方法以最优基停止，其值为$w^* \ge 0$，并得到乘子$y$。

1. 若$w^* = 0$，则最终点的$x$部分属于$P = \{ x : Ax = b , \ x \ge 0 \}$。
2. 如果$w^* > 0$，则$P$为空，且$u = -y$满足$A^{\mathsf T} u \ge 0$和$\langle b, u \rangle = -w^* < 0$。
:::

::: proof
@eq:lpsx-phase-one的成本至少为$0$，所以@alg:lpsx-tableau的第 3 步永远不会使该方法停止，由@thm:lpsx-bland可知，它会在第 1 步以最优基停止。若$x \in P$，则$(x, 0)$对@eq:lpsx-phase-one是可行的，成本为$0$，所以$w^* = 0$。反之，若$w^* = 0$，则最终的$a$为$0$，且$Ax = b$，$x \ge 0$。这证明了第 1 部分，也说明当$w^* > 0$时$P$是空集。

第2部分中，@eq:lpsx-phase-one的成本向量在$x$的列上为$0$，在$a$的列上为$1$，该矩阵为$[A \mid I]$。最终的检验数为$\ge 0$。在列$x_j$上，这表示$0 - (A^{\mathsf T} y)_j \ge 0$，因此$A^{\mathsf T} u \ge 0$。最终成本为$w^* = \langle y, b \rangle$，如@prop:lpsx-cost-identity的证明所示，因此$\langle b, u \rangle = -w^* < 0$。
:::

第2部分是Farkas引理的第二个系统（@thm:cvxs-farkas）。因此，第一阶段给出了引理其中一半的计算证明；当数据为有理数时，还给出一个有理证书。如果开始时某些行乘以了$-1$，那么$u$在这些行中的元素符号也会随之改变。

第一部分结束时，某些人工变量仍可能是基变量，其值为$0$。取表中第$r$行中这样的一个$a_i$。如果该行在$A$的某列$j$中有非零项，就以它为主元换基。不需要比率检验，因为$a_i = 0$且换基不改变任何内容；该元素可以是负数。如果该行在$A$的所有列中都是$0$，则对非零向量$w = A_B^{-\mathsf T} e_r$有$w^{\mathsf T} A = 0$，因此$A$的各行线性相关。表中第$r$行就只表示$a_i = 0$，不再有更多内容，我们把它删去。第一阶段就是这样找出运输问题中的冗余行的。

## 两阶段法

::: algorithm alg:lpsx-two-phase (两阶段法) {lean="none: Mathlib has no simplex method, and a Lean version with a proof of correctness would be long"}
输入：$A$、$b$，以及@eq:lpsx-standard的$c$，并给定一条换基规则。
1. 将满足$b_i < 0$的每一行乘以$-1$
2. 第一阶段：以人工变量为初始基，用@alg:lpsx-tableau求解@eq:lpsx-phase-one
3. 若$w^* > 0$：停止，问题不可行，由@prop:lpsx-phase-one的$u$给出证书
4. 对于每一个仍为基本变量的人工变量：
    1. 如果该行在$A$的某列中有非零项：以该项为主元换基
    否则：删除该行
5. 删除人工变量的列，并针对当前基，根据$c$计算底行
6. 第二阶段：从这个基出发，用@alg:lpsx-tableau求解该问题
:::

**两阶段法**就是这个算法。程序先构造第一阶段的问题；当第一阶段以正值结束时，读取其中的证书：

```go file=examples/C4/simplex/simplex.go region=phase-one
aux := make([][]*big.Rat, m) // [A | I] with every b_i ≥ 0
rhs := make([]*big.Rat, m)
sign := make([]int, m)
for i := range A {
    sign[i] = 1
    if b[i].Sign() < 0 {
        sign[i] = -1
    }
    aux[i] = make([]*big.Rat, n+m)
    for j := 0; j < n; j++ {
        aux[i][j] = new(big.Rat).Mul(A[i][j], big.NewRat(int64(sign[i]), 1))
    }
    for k := 0; k < m; k++ {
        aux[i][n+k] = new(big.Rat)
    }
    aux[i][n+i].SetInt64(1)
    rhs[i] = new(big.Rat).Abs(b[i])
}
cost := make([]*big.Rat, n+m) // the sum of the artificial variables
basis := make([]int, m)
for j := range cost {
    cost[j] = new(big.Rat)
    if j >= n {
        cost[j].SetInt64(1)
        basis[j-n] = j
    }
}
t, _ := NewTableau(aux, rhs, cost, basis) // the artificial basis is feasible
t.Solve(rule, limit)
if t.Value().Sign() > 0 { // no x ≥ 0 has Ax = b
    y, _ := Prices(aux, cost, t.Basis)
    for i := range y {
        y[i].Mul(y[i], big.NewRat(int64(-sign[i]), 1))
    }
    return Infeasible, t, t.Pivots, y
}
```

在饮食问题@eq:lpsx-diet-standard中，第一阶段从$x = 0$开始，此时人工变量为$4$、$3$和$6$，和为$13$。Dantzig规则引入$x_2$，比率检验在$x_2 = 2$处使它停下，此时遇到第三行。再经过两次换基，这个和变为$\frac15$，然后变为$0$，到达顶点$(\frac32, \frac32)$。第二阶段从这里开始，使用@fig:lpsx-tableau中的第二个表，一次换基就得到$(1, 2)$。@fig:lpsx-phase-one显示了这条路径。测试`TestDietTwoPhase`检验换基次数，即$3$和$1$。

::: figure fig:lpsx-phase-one {fig=c4-lpsx-phase-one width=0.75}
饮食问题上的两阶段法。第一阶段从原点出发，依次到达$(0, 2)$、$(\frac65, \frac85)$和$(\frac32, \frac32)$，人工变量之和从$13$降到$3$，再到$\frac15$，最后到$0$。前三个点在可行域之外。第二阶段一次换基就到达最优顶点$(1, 2)$。
:::

现在将第一章的预算加入饮食问题，作为第四行$3x_1 + 2x_2 + s_4 = 6$。第一阶段在三次换基后结束，得到$w^* = 1$，其乘子给出
$$ u = (-1, -1, 0, 1) , \qquad A^{\mathsf T} u = (0, 0, 1, 1, 0, 1) \ge 0 , \qquad \langle b, u \rangle = -4 - 3 + 6 = -1 . $$
这些是证书@sec:cvxs-farkas中的乘子，行的符号除外。它们再次说明前两个条件迫使$3x_1 + 2x_2 \ge 7$成立，而预算最多允许$6$。测试`TestBudgetInfeasible`检验证书。

::: corollary cor:lpsx-three-outcomes (每个线性规划问题都可判定) {lean="none: the claim is about runs of the simplex method, which has no Lean version in Mathlib"}
结合Bland规则的两阶段法，在每个问题@eq:lpsx-standard上都经过有限次换基后停止。它恰好以三种方式之一结束：给出$P$为空的证书；给出$P$中一条使成本趋于$-\infty$的射线；或给出一个最优基本可行解。
:::

::: proof
第一阶段由@prop:lpsx-phase-one停止。若$w^* > 0$，则问题不可行。否则，第4步给出删去冗余行后该问题的一个可行基；删去冗余行不改变可行集。第二阶段然后由@thm:lpsx-bland停止：或在第3步给出@prop:lpsx-unbounded的射线，或在第1步给出最优基。
:::

该推论用算法再次证明了@thm:lpsx-fundamental的两部分：若$P$非空，第一阶段找到一个基本可行解；若$p^*$有限，则最小值在某个基本可行解处取得。

另一种起步方法是大M法。它求解一个问题，其中对很大的数$M$，成本为$\langle c, x \rangle + M \sum_i a_i$。如果$M$足够大，那么只要$P$非空且$p^*$有限，最优解中的人工变量就为$0$。但没有人预先知道$M$必须多大；而且在浮点运算中，很大的$M$会淹没真实成本，破坏检验数。两阶段法不需要这样的数，所以程序采用两阶段法或其变体。

::: check chk:lpsx-start
某个问题的第一阶段以$w^* = 0$结束，但人工变量$a_2$仍是基变量，它所在的行在$A$的每一列中的元素都是$0$。这说明$A$的各行怎样？该算法应如何处理这一行？
:::
