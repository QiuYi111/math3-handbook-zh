---
title: 链接：一次主元的代价
---

@sec:lpsx-simplex的表式适合小问题和证明。大型问题的程序从不存储它。本节把一次主元运算看作对基矩阵的几次求解，利用C1的LU分解和C3的稀疏消元来完成。后面的章节不依赖它。

## 修正单纯形法 {#sec:lpsx-link-revised link=C3,C1}

@alg:lpsx-tableau的一步只用到表式的一小部分：既约成本行、进基变量的列$d$，以及最后一列$x_B$。它们各自是基矩阵$A_B$的方程组的解：
$$ A_B x_B = b , \qquad A_B^{\mathsf T} y = c_B , \qquad \bar c_j = c_j - \langle y, A_j \rangle , \qquad A_B d = A_s . $$ {#eq:lpsx-revised}
修订单纯形法保持基矩阵$B$和其因式分解$A_B$，并在需要时计算这些向量。它从不形成$A_B^{-1} A$。

::: algorithm alg:lpsx-revised (修正单纯形法) {lean="none: the routine works with floating point factors and a tolerance, and Mathlib has no specification for its output"}
输入：$A$，$b$，$c$，一个可行基$B$，一个主元规则和一个容差$\tau > 0$。
1. 用部分主元法分解$A_B = LU$
2. 用因子求解$A_B x_B = b$和$A_B^{\mathsf T} y = c_B$
3. 对列$j \notin B$计算$\bar c_j = c_j - \langle y, A_j \rangle$
4. 若对所有$j$都有$\bar c_j \ge -\tau$：停止，$x$最优，$y$是对偶最优解
5. 按主元规则选一个满足$\bar c_s < -\tau$的$s$，并求解$A_B d = A_s$
6. 若$d_i \le \tau$对所有$i$成立：停止，$p^* = -\infty$
7. 在满足$d_i > \tau$的行中做比值检验来选$r$，令$B(r) \leftarrow s$，转步骤1
:::

该程序构建$A_B$，并用C1包中`linsys`的LU分解对其分解，该分解按行选取主元。该包只能用$A_B$求解，因此程序也对$A_B^{\mathsf T}$分解。代码复用一个分解，因为$A_B^{\mathsf T} y = c_B$就是$U^{\mathsf T} L^{\mathsf T} y = c_B$的行置换。由分解选择$s$的步骤：

```go file=examples/C4/simplex/simplex.go region=revised-step
AB := make([][]float64, m)  // the basis matrix
ABt := make([][]float64, m) // and its transpose
cB := make([]float64, m)
for i := range AB {
    AB[i], ABt[i] = make([]float64, m), make([]float64, m)
}
for k, j := range basis {
    for i := 0; i < m; i++ {
        AB[i][k], ABt[k][i] = A[i][j], A[i][j]
    }
    cB[k] = c[j]
}
lu, e1 := linsys.Factor(AB, true)
lut, e2 := linsys.Factor(ABt, true)
if e1 != nil || e2 != nil {
    return nil, nil, Limit, pivots, ErrBasis
}
xB, y := lu.Solve(b), lut.Solve(cB)
s, best := -1, -tol
for j := 0; j < n; j++ { // price the columns: c_j − ⟨y, A_j⟩
    d := c[j]
    for i := 0; i < m; i++ {
        d -= y[i] * A[i][j]
    }
    if d < best {
        s, best = j, d
        if rule == Bland {
            break
        }
    }
}
```

测试`TestDualityAndRevised`用两种方法各解100个随机问题：一种用精确算术下的表式法，另一种用取$\tau = 10^{-11}$的浮点修正单纯形法。两种方法的最优值相对误差为$10^{-9}$。同一测试还在精确算术下验证对偶定理：$\langle b, y \rangle = \langle c, x \rangle$，$A^{\mathsf T} y \le c$，以及互补松弛性。

比较代价。表式上的一次主元要更新全部$(m + 1)(n + 1)$个元素。按@alg:lpsx-revised所述，一步要重新分解$A_B$，代价约$\frac23 m^3$次运算；第3步的定价要对每一列做一次内积。对稠密的$A$，当$n$接近$m$时，这样做更差。但它带来表式无法利用的两项节省。

### 更新因子

一次主元前后的基$B$和$B'$只差一列，并且
$$ A_{B'} = A_B E , \qquad E = I + (d - e_r) e_r^{\mathsf T} , $$ {#eq:lpsx-eta}
因为$A_B E e_r = A_B d = A_s$，而$E$的其他列是单位向量。矩阵$E$是把单位矩阵的第$r$列换成$d$得到的，称为η矩阵。它的逆仍是η矩阵$E^{-1} = I - (d - e_r) e_r^{\mathsf T} / d_r$，分母为$d_r \ne 0$，即表式中的主元。经过$k$次主元后，
$$ A_{B_k}^{-1} = E_k^{-1} \cdots E_2^{-1} E_1^{-1} A_{B_0}^{-1} , $$
因此，用$A_{B_k}$求解就是先用最初的因子求解，再做$k$个廉价的步骤，每个步骤只对一列的非零元花$O(m)$次运算。这种逆的乘积形式由Dantzig和W. Orchard-Hays提出，也是最早一批程序所用的方法[@dantzig1963]。

当$d_r$很小时，η因子会变大，求解会失去精度。R. Bartels和G. Golub直接更新因子$L$和$U$[@bartels1969]。他们把离基变量的列从$U$中删除，把新列$L^{-1} A_s$放到末尾，矩阵变为上Hessenberg矩阵。再消去对角线以下的元素，需要时交换行，恢复三角形式。这就是把A1的部分主元法用到更新上，它使求解保持稳定。后来的变体能更好地保持稀疏性。所有程序还每隔固定次数的更新（如$50$或$100$次）就重新分解$A_B$，以消除误差和因子的增长。

### 稀疏性

实际问题都是稀疏的。运输问题的每一列只有$2$个非零元，与工厂和市场的数目无关；有数千行的问题，其列通常不到$10$个非零元。于是矩阵$A$按稀疏矩阵存储，例如用@def:spm-csr的压缩格式。第3步的定价时，对$A$的每个非零元花一次运算。

表式会破坏这一点。它的列$A_B^{-1} A_j$一般是稠密的，即使$A$和$A_B$是稀疏的，因为稀疏矩阵的逆通常是稠密的。有$10^4$行$10^5$列的表式有$10^9$个元素，而$A$可能只有$5 \cdot 10^5$个。这就是程序从不存储表式的原因。

如果消元顺序选得好，$A_B$的因子$L$和$U$可以保持稀疏。消元会产生填充（fill-in），顺序决定填充的多少。对单纯形法中的非对称矩阵，经典的选择是H. Markowitz的规则[@markowitz1957]，见@sec:spm-min-degree。它每一步选取使$(r_i - 1)(c_j - 1)$最小的主元，其中$r_i$和$c_j$分别是主线所在行和列中非零元的个数。这限定了该步的填充量。Markowitz正是为线性规划的基矩阵提出这一规则的。只有当主元比其所在列的最大元小得不多时才接受它，例如不小于其$0.1$倍。这就是阈值主元法，是在稀疏性和稳定性之间的折中。

有些问题完全不需要排序。对运输问题，一个基对应工厂与市场网络的一棵生成树，其矩阵可以置换为三角形式。于是LU分解没有填充，每次求解就是沿树走一遍。这就是教科书里运输表的方法。

::: check chk:lpsx-link-c3
对@sec:lpsx-simplex的饮食表式，取$B = (x_1, s_1, s_2)$和$s = x_2$。写出主元对应的η矩阵$E$，其中$d = (3, 5, 2)$，$r = 3$，并检验$A_B E$的列依次是$x_1$、$s_1$和$x_2$的什么。
:::
