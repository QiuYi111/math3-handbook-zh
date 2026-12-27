---
title: 正算子与平方根
---

复数$z$是实数且不小于0，当且仅当存在某个$w$使$z = \overline{w}w$成立，此时它恰有一个非负的平方根。形如$R^*R$的算子就是这类数的类比。A1称它们为正半定矩阵。

## 正算子

::: definition def:spec-positive-operator (正算子)
有限维内积空间上的算子$T$是**正的**，若$T$是自伴的，且对每个向量$v$都有$\langle v, Tv \rangle \ge 0$。若对每个$v \neq 0$还有$\langle v, Tv \rangle > 0$，则称它是[正定]{.idx}的。
:::

::: lean def:spec-positive-operator
:::

在复空间中，条件$T = T^*$是自动满足的：如果每个$\langle v, Tv \rangle$都是实数，则由@thm:cip-self-adjoint-real可知$T$是自伴的。在实空间中这个条件不能少，因为四分之一转对每个$v$都有$\langle v, Rv \rangle = 0$。这里的正算子就是A1所称的正半定矩阵。许多书在这里也说“正半定”，而把“正”只留给正定。

::: definition def:spec-square-root (平方根)
算子$T$的**平方根**是一个算子$R$，满足$R^2 = T$。
:::

::: lean def:spec-square-root
:::

::: theorem thm:spec-square-root (正算子与平方根) {lean="none: this library has only three of the steps, not the existence and uniqueness of the positive square root"}
设$T$是有限维内积空间$V$上的自伴算子。下列条件等价：

1. $T$为正；
2. $T$的每一个特征值至少为0；
3. $T$有一个正平方根；
4. 存在$V$上的某个算子$R$，使$T = R^*R$。

一个正算子有且仅有一个正平方根，记作$\sqrt{T}$。
:::

::: proof
由(1)推出(2)：如果$Tv = \lambda v$且$v \neq 0$，那么$\lambda\lVert v \rVert^2 = \langle v, Tv \rangle \ge 0$。由(2)推出(3)：按@eq:spec-decomposition写成$T = \sum_k \lambda_kP_k$，并令$R = \sum_k \sqrt{\lambda_k}\,P_k$。那么$R$是自伴的，$R^2 = \sum_k \lambda_kP_k = T$，并且$\langle v, Rv \rangle = \sum_k \sqrt{\lambda_k}\,\lVert P_kv \rVert^2 \ge 0$。由(3)推出(4)：满足$R^2 = T$的正$R$有$R^* = R$，所以$T = R^*R$。由(4)推出(1)：$(R^*R)^* = R^*R$和$\langle v, R^*Rv \rangle = \lVert Rv \rVert^2 \ge 0$。

为证明唯一性，设$R$是$T$的任一正平方根，其谱分解为$R = \sum_j \mu_jQ_j$，其中$\mu_j \ge 0$互不相同。则$T = R^2 = \sum_j \mu_j^2Q_j$。数$\mu_j^2$也互不相同，因此这是$T$的谱分解。于是$Q_j$就是$P_k$投影到$T$的特征空间上的投影，且$\mu_j$是对应特征值的平方根。所以$R = \sum_k \sqrt{\lambda_k}\,P_k$，这正是第一部分的算子。
:::

证明给出了方法：求谱分解，再对特征值开平方。正算子$R^*R$是正定的，当且仅当$R$是单射，因为$\langle v, R^*Rv \rangle = \lVert Rv \rVert^2$。

::: example ex:spec-square-root (二阶矩阵的平方根)
设$P = \begin{pmatrix} 5 & 4 \\ 4 & 5 \end{pmatrix}$。它在$(1, 1)$上的特征值为 9，在$(1, -1)$上的特征值为 1，所以$P = 9P_1 + P_2$，其中$P_1 = \frac12\begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}$，$P_2 = \frac12\begin{pmatrix} 1 & -1 \\ -1 & 1 \end{pmatrix}$。因此
$$ \sqrt{P} = 3P_1 + P_2 = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix} . $$
也存在其他平方根。取$\pm3P_1 \pm P_2$可得到四个自伴平方根，其中一个是$3P_1 - P_2 = \begin{pmatrix} 1 & 2 \\ 2 & 1 \end{pmatrix}$，其特征值为$-1$。四个中只有一个是正的。
:::

@fig:spec-square-root画出了$P$和$\sqrt{P}$在单位圆上的作用。

::: figure fig:spec-square-root {fig=a2-spec-square-root width=0.6}
单位圆（灰色）、它在$R = \sqrt{P} = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$作用下的像（彩色），以及它在$P = R^2 = \begin{pmatrix} 5 & 4 \\ 4 & 5 \end{pmatrix}$作用下的像（黑色）。沿$(1, 1)$的特征直线，三条曲线分别到达距离 1、3 和 9。沿另一条特征直线，三条曲线都到达 1。
:::

2 阶矩阵$I$表明，不是正的平方根可能很不唯一。每条过原点的直线的反射$R$都满足$R^2 = I$，所以$I$有无穷多个自伴平方根。它唯一的正平方根是$I$。

## 计算平方根

包`normal`中的 Go 函数`Sqrt`按照证明的思路实现。它用 Jacobi 方法求出特征值和一组标准正交特征向量基，然后累加各项$\sqrt{\lambda_k}\,u_ku_k^*$。

```go file=examples/A2/normal/normal.go region=sqrt
r := cmat.Zero(n, n) // r = V diag(sqrt(lambda_k)) V^*
for k, x := range vals {
    if x < -tol*scale {
        return nil, ErrNotPositive
    }
    s := complex(math.Sqrt(math.Max(x, 0)), 0)
    for i := 0; i < n; i++ {
        for j := 0; j < n; j++ {
            r[i][j] += s * v[i][k] * cmplx.Conj(v[j][k])
        }
    }
}
```

若厄米矩阵有负特征值，函数就会报错。测试检查@ex:spec-square-root，以及一个随机生成且不可逆的正矩阵。

在概率中，随机向量的协方差矩阵$\Sigma$是正的（P1，第 7 章）。如果$Z$的各分量是相互独立的标准正态变量，那么$X = \sqrt{\Sigma}\,Z$的协方差矩阵为$\sqrt{\Sigma}\,I\,\sqrt{\Sigma} = \Sigma$。每个因子$\Sigma = LL^*$都能以同样的方式用$X = LZ$来计算，而 A1 的 Cholesky 因子最容易计算。

::: check chk:spec-positive
下列哪些矩阵是正矩阵？$\begin{pmatrix} 1 & 2 \\ 2 & 1 \end{pmatrix}$，$\begin{pmatrix} 2 & -1 \\ -1 & 2 \end{pmatrix}$，$\begin{pmatrix} 1 & i \\ -i & 1 \end{pmatrix}$，$\begin{pmatrix} 0 & 0 \\ 0 & -1 \end{pmatrix}$。
:::
