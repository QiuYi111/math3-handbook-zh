---
title: 计算
---

公式 $\hat{\boldsymbol{\beta}} = (X^{\mathsf T}X)^{-1}X^{\mathsf T}\mathbf{y}$ 提示了这样一个程序：形成 $X^{\mathsf T}X$，再解正规方程。对某些数据集，这个程序会给出没有一位正确数字的结果，而且不给任何警告。本节说明为什么会这样，并改用 Householder QR 来计算拟合，统计软件也是这样做的。

## 得到同一个估计的两条途径

第一条路径先形成 $X^{\mathsf T}X$ 和 $X^{\mathsf T}\mathbf{y}$，因为 $X^{\mathsf T}X$ 是正定的，再用 Cholesky 方法求解正规方程。第二条路径先对 $X = Q_1R$ 作分解，其中 $Q_1$ 是列向量标准正交的 $n \times p$，$R$ 是上三角矩阵，然后用回代法（@thm:least-squares-qr）求解 $R\hat{\boldsymbol{\beta}} = Q_1^{\mathsf T}\mathbf{y}$。在精确算术下，两种方法给出相同的答案，因为 $R^{\mathsf T}R = X^{\mathsf T}X$。

在浮点运算中，两者结果不同。求解矩阵为 $A$ 的方程组时，在双精度约 16 位数字中，可能损失约 $\log_{10}\kappa(A)$ 位十进制数字，其中 $\kappa$ 是 @def:condition-number 的条件数。 $X^{\mathsf T}X$ 的奇异值是 $X$ 奇异值的平方，所以
$$ \kappa(X^{\mathsf T}X) = \kappa(X)^2 . $$
正规方程在还没开始算之前，就会把丢失的数字位数翻倍。QR 方法直接对 $X$ 作运算，对于残差小的拟合，其误差由 $\kappa(X)$ 控制。

::: example ex:ols-ill-conditioned (短区间上的多项式)
取 30 个点 $x_i = 10 + \frac{i}{29}$，$i = 0, \dots, 29$，列 $1, x, x^2, x^3, x^4$（所有系数均为 1），以及 $\mathbf{y} = X\boldsymbol{\beta}$，且没有噪声。这些列几乎平行，因为在 $[10, 11]$ 上，$x^4$ 很难与低次幂的组合区分开。这里 $\kappa(X) = 3.0 \cdot 10^{10}$ 和 $\kappa(X^{\mathsf T}X) = 3.1 \cdot 10^{19}$，比机器精度的倒数 $4.5 \cdot 10^{15}$ 还大。该包中的测试 `TestIllConditioned` 用两种方法求解这个问题。Householder QR 返回的 $\hat{\boldsymbol{\beta}}$ 相对误差为 $9.6 \cdot 10^{-7}$。正规方程返回一个相对误差为 45 的向量：没有一位数字是对的。对于 5 次的情形，$\kappa(X^{\mathsf T}X) = 4.3 \cdot 10^{21}$；Cholesky 方法会中断，因为计算出的 $X^{\mathsf T}X$ 不是正定的。
:::

条件数随次数迅速增大：$\kappa(X)$ 在 2 到 5 次时分别为 $1.6 \cdot 10^5$、$6.8 \cdot 10^7$、$3.0 \cdot 10^{10}$ 和 $1.3 \cdot 10^{13}$。其中很大一部分是人为造成的。在形成幂之前，把 $x$ 换成 $t = \frac{x - \bar x}{s_x}$，则 4 次的设计有 $\kappa = 14.7$。拟合值不变，因为这些列张成同一个空间。

## 豪斯霍尔德 QR 分解

Householder 反射 $I - 2\frac{\mathbf{v}\mathbf{v}^{\mathsf T}}{\mathbf{v}^{\mathsf T}\mathbf{v}}$ 把一个选定的向量映射为 $\mathbf{e}_1$（@def:householder-reflection）的倍数。把这些反射依次作用于矩阵 $X$ 的各列，就能把 $X$ 化为上三角矩阵。每个反射都是正交的，因此保持长度不变，也不会增大条件数。Alston Householder 在1958年提出了这种三角化方法 [@householder1958]，Gene Golub 在1965年用它在不构造正规方程矩阵的情况下求解最小二乘问题 [@golub1965b]。

::: algorithm alg:ols-qr (用 Householder QR 求最小二乘)
输入：一个 $n \times p$ 矩阵 $X$，其中 $n \ge p$，以及 $\mathbf{y} \in \mathbb{R}^n$。输出：$\hat{\boldsymbol{\beta}}$，或报告各列线性相关。

1. 把 $X$ 复制到 $R$ 中。对 $k = 1, \dots, p$：
2. 设 $\mathbf{a}$ 为 $R$ 第 $k$ 列中第 $k, \dots, n$ 个元素。如果 $\lVert\mathbf{a}\rVert$ 小于一个很小的容差乘以 $X$ 的大小，就停止：第 $k$ 列位于前面各列的线性张成中。
3. 令 $\alpha = -\operatorname{sign}(a_1)\lVert\mathbf{a}\rVert$，$\mathbf{v} = \mathbf{a} - \alpha\mathbf{e}_1$。对 $R$ 的第 $k, \dots, p$ 列中第 $k, \dots, n$ 行，施加由 $\mathbf{v}$ 确定的反射，并保留 $\mathbf{v}$。
4. 把存下的 $p$ 个反射依次作用于 $\mathbf{y}$，令 $\mathbf{c}$ 为结果的前 $p$ 个元素。
5. 用回代法求解三角方程组 $R\hat{\boldsymbol{\beta}} = \mathbf{c}$，其中的 $p \times p$ 块是 $R$ 的上部方块。
:::

$\alpha$ 的符号与 $a_1$ 的符号相反，所以 $a_1 - \alpha$ 是两个同号数之和，不会发生数字相消。程序不会形成 $Q_1$ 来求解问题，而是保存向量 $\mathbf{v}$，并把它们作为反射作用于 $\mathbf{y}$。下面是用 `HouseholderQR` 写出的第 3 步：

```go file=examples/P2/regress/regress.go region=householder
norm := colNorm(R, k, k) // the length of the column below row k
if norm <= 1e-13*scale {
    return nil, ErrRank // column k is in the span of the others
}
alpha := -math.Copysign(norm, R[k][k])
v := make([]float64, n-k)
for i := k; i < n; i++ {
    v[i-k] = R[i][k]
}
v[0] -= alpha // v = a - alpha e_1, with no cancellation
vv := dot(v, v)
for j := k; j < p; j++ { // apply H = I - 2 v v^T / (v^T v)
    s := 0.0
    for i := k; i < n; i++ {
        s += v[i-k] * R[i][j]
    }
    s *= 2 / vv
    for i := k; i < n; i++ {
        R[i][j] -= s * v[i-k]
    }
}
```

变量 `scale` 是 $X$ 最大的列长度；第 2 步的检验能发现秩亏的设计，例如 @pit:ols-dummy-trap 中的虚拟变量陷阱，并报出错误 `ErrRank`。分解大约需要 $2np^2 - \frac23p^3$ 次运算，最多是形成 $X^{\mathsf T}X$ 的两倍。

## 因式分解的诊断信息

分解无需形成 $X^{\mathsf T}X$ 就能给出本章的其他量。由 $X = Q_1R$ 和 $Q_1^{\mathsf T}Q_1 = I$，
$$ H = Q_1R(R^{\mathsf T}R)^{-1}R^{\mathsf T}Q_1^{\mathsf T} = Q_1Q_1^{\mathsf T} , \qquad (X^{\mathsf T}X)^{-1} = R^{-1}R^{-\mathsf T} . $$
所以帽子值 $h_{ii}$ 是 $Q_1$ 第 $i$ 行的长度平方，而标准误只需三角矩阵 $R$ 的逆。`Fit` 就是用这种方法计算系数、残差、帽子值、 $s^2$、标准误和 $t$ 统计量的。拟合模型的方法提供其他诊断量、某个系数的区间，以及新数据行上的标准误。`Ridge` 把矩阵 $\begin{bmatrix} X \\ \sqrt\lambda I \end{bmatrix}$ 与响应 $(\mathbf{y}, \mathbf{0})$ 堆叠起来，再用 QR 求解对应的最小二乘问题，从而求解岭问题。星区的答案是空的，即没产出内容，因此这里没有要列出项。4的答案与原文一致。

::: pitfall pit:ols-raw-powers (原始幂次会使设计变差)
一个远离 0 的变量的幂 $x, x^2, x^3, \dots$ 几乎共线，正如 @ex:ols-ill-conditioned 所示。先把变量中心化和标准化，或者使用正交多项式。模型和拟合值都不变，但条件数可以下降很多个数量级。
:::

::: check chk:ols-computing
1. 一个设计的 $\kappa(X) = 10^6$。正规方程大约会丢失多少位数字？QR 呢？
2. 为什么 $\kappa(X^{\mathsf T}X) = \kappa(X)^2$？用 SVD 说明。
3. 对于$X = Q_1R$，证明从$Q_1^{\mathsf T}Q_1 = I$可得$\sum_i h_{ii} = p$。
:::
