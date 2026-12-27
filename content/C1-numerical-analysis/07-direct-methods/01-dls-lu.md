---
title: 消元作为因式分解
---

一个模拟桥梁的程序对每种载荷$b$（风、交通、雪的重量）都用同一个矩阵$A$求解$Ax = b$。消元大约需要$\frac{2}{3} n^{3}$次运算，而用已知的因子求解只需$2n^{2}$。当$n = 1000$时，这是$6.7 \cdot 10^{8}$对$2 \cdot 10^{6}$。因此，我们把消元的计算量保存为因子$L$和$U$，并对每个新的$b$重复使用。

## 因子

高斯消元法的第 $k$ 步将 $l_{ik} = a_{ik}^{(k)} / a_{kk}^{(k)}$ 倍的第 $k$ 行从第 $i$ 行中减去，用于 $i > k$。这里 $A^{(k)}$ 是执行第 $k$ 步前的矩阵，其中包含 $A^{(1)} = A$，$a_{kk}^{(k)}$ 是主元。@fig:dls-elimination-steps 展示了这些步骤产生的零元素。A1 证明了（@thm:lu），如果主元不为零，则有 $A = LU$，其中 $L$ 是单位下三角矩阵，其对角线以下的元素为乘子 $l_{ik}$，$U = A^{(n)}$ 是上三角矩阵。

::: figure fig:dls-elimination-steps {fig=c1-dls-elimination-steps width=0.95}
对$5 \times 5$矩阵作消元。图(a)到(d)显示第1步到第4步之后的矩阵。实心方格表示非零元素，空心方格表示消元产生的零元素，重音符号标记的是该步改变的元素。每一步只改变主元右下方的那一块，图(d)是$U$。
:::

用矩阵形式表示，第$k$步是对右下块的秩一更新：设$l_k = (l_{k+1,k}, \dots, l_{nk})^{\mathsf T}$，并设$u_k^{\mathsf T}$是第$k$行中主元右侧的部分，则该块变为$B - l_k u_k^{\mathsf T}$。这是消元的外积形式。同样的数也可由内积形式得到：它把$U$的第$i$行算作$u_{ij} = a_{ij} - \sum_{k < i} l_{ik} u_{kj}$，$L$的第$j$列也用同样的方法计算。两种形式对每个元素执行相同的运算，顺序也相同；它们只在循环的顺序上不同，而这会影响计算机的存储访问。

令$A = LU$，则方程组$Ax = b$化为两个三角方程组：先解$Ly = b$，再解$Ux = y$。

::: definition def:dls-forward-substitution (前向代入与回代)
设$L$为下三角矩阵且对角线元素非零。**前向代入**从上往下求解$Ly = b$：
$$ y_i = \Bigl( b_i - \sum_{j < i} l_{ij} y_j \Bigr) \Big/ l_{ii} , \qquad i = 1, \dots, n . $$
回代从下往上，用同样的方法解上三角方程组$Ux = y$，其中$U$是上三角矩阵。
:::

::: lean def:dls-forward-substitution
:::

```go file=examples/C1/linsys/linsys.go region=forward-sub
for i := 0; i < n; i++ {
    s := b[i]
    for j := 0; j < i; j++ {
        s -= L[i][j] * b[j]
    }
    if unit {
        b[i] = s
    } else {
        b[i] = s / L[i][i]
    }
}
```

当$L$的对角线元素都是1时（消元得到的因子就是如此），就省去了除法。于是用这些因子求解只需三行。

```go file=examples/C1/linsys/linsys.go region=solve
x := make([]float64, len(b))
for i := range x {
    x[i] = b[f.P[i]] // x = Pb
}
ForwardSub(f.A, x, true) // Ly = Pb
BackSub(f.A, x)          // Ux = y
return x
```

例：对于$L = \begin{pmatrix} 2 & 0 \\ 1 & 3 \end{pmatrix}$和$b = (4, 5)^{\mathsf T}$，前向代入得到$y_1 = 2$和$y_2 = (5 - 2)/3 = 1$。

反例：矩阵$\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$可逆，但没有LU分解，因为它的第一个主元为零。需要交换行，@sec:dls-pivoting加入了行交换。

## 计算成本

我们统计浮点运算次数，即浮点数的加、减、乘、除。

::: proposition prop:dls-flops (消元与求解的计算成本)
一个$n \times n$矩阵的LU分解需要$\frac{2}{3} n^{3} - \frac{1}{2} n^{2} - \frac{1}{6} n$次浮点运算。回代需要$n^{2}$次浮点运算，而带有单位对角线的前向代换需要$n^{2} - n$次。
:::

::: proof
在步骤$k$中，主元下方有$m = n - k$行。每行需要一次除法来求乘子，并且对右侧的$m$个元素各做一次乘法和一次减法。所以步骤$k$的计算量是$2m^{2} + m$，且
$$ \sum_{m = 1}^{n - 1} (2m^{2} + m) = \frac{(n - 1) n (2n - 1)}{3} + \frac{n(n - 1)}{2} = \frac{2}{3} n^{3} - \frac{1}{2} n^{2} - \frac{1}{6} n . $$
回代的第$i$行需要$n - i$次乘法、$n - i$次减法和一次除法，因此代价是$\sum_{i = 1}^{n} (2(n - i) + 1) = n^{2}$。若主对角线元素为 1，就没有除法，剩下$n^{2} - n$。
:::

::: lean prop:dls-flops
:::

@fig:dls-flops给出了 Go 程序的运行时间与$n$的关系。过这些点的直线斜率接近 3，与浮点运算次数的预测相符。速度为每秒$5 \cdot 10^{8}$到$10^{9}$次浮点运算。当$n$较大时，矩阵放不进处理器的高速内存，速度就变慢。库程序把循环重新分块，在同一台机器上快得多，舍入误差相同。

::: figure fig:dls-flops {fig=c1-dls-flops width=0.85}
带部分主元的 Go 函数`Factor`的运行时间与$n$的关系图，两个坐标轴都是十的幂刻度。矩阵是随机的，$n$从 50 到 1600，每个时间是在同一台机器上运行三次的最佳结果。虚线斜率为 3，即$\frac{2}{3} n^{3}$的增长。
:::

## 三角求解中的舍入

前向代换的每一行先算一个内积，再做一次除法，所以第 1 章的舍入误差分析同样适用。

::: theorem thm:dls-triangular-backward (三角求解的向后误差) {lean="none: the proof is long: an induction on the rows in the standard model of this library"}
设$L$是$n$阶下三角矩阵，且$nu < 1$，用浮点前向代换计算$\hat{y}$。则
$$ (L + \Delta L) \hat{y} = b , \qquad \lvert \Delta l_{ij} \rvert \le \gamma_n \lvert l_{ij} \rvert \ \text{for all } i, j . $$ {#eq:dls-triangular-backward}
对上三角矩阵做回代，结论相同。
:::

::: proof
固定行$i$。程序置$s_0 = b_i$，并对$j < i$置$s_j = \operatorname{fl}(s_{j - 1} - \hat{p}_j)$，其中$\hat{p}_j = \operatorname{fl}(l_{ij} \hat{y}_j) = l_{ij} \hat{y}_j (1 + \epsilon_j)$。由标准模型的第二种形式，$s_j (1 + \eta_j) = s_{j - 1} - \hat{p}_j$满足取$\lvert \eta_j \rvert \le u$。展开，
$$ s_{i - 1} \prod_{k = 1}^{i - 1} (1 + \eta_k) = b_i - \sum_{j < i} l_{ij} \hat{y}_j (1 + \epsilon_j) \prod_{k < j} (1 + \eta_k) . $$
最后一步给出$\hat{y}_i = (s_{i - 1} / l_{ii}) / (1 + \eta_i')$，所以$s_{i - 1} = l_{ii} \hat{y}_i (1 + \eta_i')$。因此
$$ b_i = \sum_{j < i} l_{ij} \hat{y}_j (1 + \epsilon_j) \prod_{k < j} (1 + \eta_k) + l_{ii} \hat{y}_i (1 + \eta_i') \prod_{k = 1}^{i - 1} (1 + \eta_k) . $$
$l_{ij} \hat{y}_j$的每个系数是最多$i \le n$个因子$1 + \delta$的乘积，其中$\lvert \delta \rvert \le u$，所以由@lem:nla-gamma可知，它是$1 + \theta_{ij}$，其中$\lvert \theta_{ij} \rvert \le \gamma_n$。令$\Delta l_{ij} = \theta_{ij} l_{ij}$。回代是同样的计算，只是行的顺序相反。
:::

所以三角求解是向后稳定的，扰动以每个元素的相对意义表示：$L$中的零保持为零。如果$L$是病态的，前向误差仍可能很大，达到$\kappa(L) \gamma_n$的量级。

::: pitfall pit:dls-inverse
不要用计算$A^{-1}$的方法求解$Ax = b$。求逆需要$2n^{3}$次浮点运算，是分解（@exr:dls-inverse-cost）的三倍；而且$x = A^{-1} b$一般精度更低：它的残差$b - A\hat{x}$可能比使用分解因子求解的残差大$\kappa(A)$倍[@higham2002，第14章]。要用$A^{-1}$作用于许多向量，就保留分解因子。
:::

::: check chk:dls-lu
1. 用前向代换解$\begin{pmatrix} 1 & 0 \\ 2 & 1 \end{pmatrix} y = \begin{pmatrix} 3 \\ 4 \end{pmatrix}$。
2. 一个$100 \times 100$矩阵的因式分解需要多少次浮点运算？结果保留两位有效数字。
3. 一个程序对$A$只做一次因式分解，并用$n = 300$对 50 个右端向量求解。哪部分的工作量更大？
:::
