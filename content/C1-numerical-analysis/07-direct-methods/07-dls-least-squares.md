---
title: 最小二乘问题
---

在$[0, 1]$上的 50 个等距点处，用取自$p(t) = 1 + t + \dots + t^{9}$的值拟合一个 9 次多项式，使精确系数全为 1，且拟合精确成立。用正规方程配合 Cholesky 分解求解时，计算出的系数误差为$1.5 \cdot 10^{-4}$。用 Householder QR 求解时，误差为$1.8 \cdot 10^{-10}$。两种方法对其所求解的系统都是向后稳定的，因此六位数的差异必然来自系统本身。本节解释这一差异，并说明它在何时重要。

## 解题的两种方法

设$A$为$m \times n$，$m \ge n$，秩为$n$。最小二乘解使$\lVert Ax - b \rVert_2$最小。由@thm:normal-equations可知，它满足正规方程$A^{\mathsf T} A x = A^{\mathsf T} b$。矩阵$A^{\mathsf T} A$对称正定，因此可用 Cholesky 分解：利用其对称性，用$mn^{2}$次浮点运算构造$A^{\mathsf T} A$，再用$\frac{1}{3} n^{3}$次浮点运算对它作分解。

另一种方法使用 Householder 反射得到的 QR 分解$A = QR$（@alg:householder-qr）。因为$Q$是正交的，所以$\lVert Ax - b \rVert_2 = \lVert Rx - Q^{\mathsf T} b \rVert_2$；最小值在三角系统$R_1 x = c_1$的解处取得，其中$R_1$是$R$左上角的$n \times n$块，$c_1$是$Q^{\mathsf T} b$的前$n$个分量。Go 函数`LeastSquares`把反射作用到增广矩阵$[A \; b]$上，因此从不构造出$Q$：

```go file=examples/C1/linsys/linsys.go region=householder-ls
for k := 0; k < n; k++ {
    norm := 0.0
    for i := k; i < m; i++ {
        norm = math.Hypot(norm, a[i][k])
    }
    if a[k][k] > 0 { // map column k to -sign(a_kk)||x|| e_k: no cancellation in v_k
        norm = -norm
    }
    vv := 0.0
    for i := k; i < m; i++ {
        v[i] = a[i][k]
        vv += v[i] * v[i]
    }
    vv += -2*v[k]*norm + norm*norm
    v[k] -= norm
    for j := k; j <= n; j++ { // apply I - 2vv^T/(v^Tv) to column j of [A b]
        s := 0.0
        for i := k; i < m; i++ {
            s += v[i] * a[i][j]
        }
        s *= 2 / vv
        for i := k; i < m; i++ {
            a[i][j] -= s * v[i]
        }
    }
}
x := make([]float64, n)
for i := range x {
    x[i] = a[i][n] // the first n entries of Q^T b
}
BackSub(a[:n], x) // Rx = (Q^T b)_{1..n}
```

成本为$2mn^{2} - \frac{2}{3} n^{3}$次浮点运算；当$m \gg n$时，约为正规方程法的两倍。由@prop:nla-householder-stable可知，计算出的$\hat{x}$是某个矩阵$A + \Delta A$的精确最小二乘解，该矩阵的每一列满足$\lVert \Delta a_j \rVert_2 \le c_{mn} u \lVert a_j \rVert_2$；它也是某个略有改动的$b$的精确最小二乘解 [@higham2002, 第 20 章]。

## 条件数被平方

对于满秩矩阵，我们使用$\kappa_2(A) = \sigma_1 / \sigma_n$，即最大奇异值与最小奇异值的比值。对于方阵，这即是2-范数下的条件数。

::: proposition prop:dls-normal-equations-condition (正规方程的条件数) {lean="none: Mathlib has no singular values of a rectangular matrix, so no condition number kappa_2"}
若$A$为$m \times n$且秩为$n$，则$\kappa_2(A^{\mathsf T} A) = \kappa_2(A)^{2}$。
:::

::: proof
写出奇异值分解 $A = U \Sigma V^{\mathsf T}$，其中 $\Sigma$是 $m \times n$矩阵，对角线上为 $\sigma_1 \ge \dots \ge \sigma_n > 0$。然后 $A^{\mathsf T} A = V (\Sigma^{\mathsf T} \Sigma) V^{\mathsf T}$，且 $\Sigma^{\mathsf T} \Sigma = \operatorname{diag}(\sigma_1^{2}, \dots, \sigma_n^{2})$。这是对称矩阵 $A^{\mathsf T} A$的正交对角化，因此其奇异值为 $\sigma_i^{2}$，和 $\kappa_2(A^{\mathsf T} A) = \sigma_1^{2} / \sigma_n^{2}$。
:::

在形成$A^{\mathsf T} A$和$A^{\mathsf T} b$以及Cholesky分解的过程中，正常方程的舍入误差相对大小为$u$。因此，由@thm:man-perturbation可知，即使数据完全吻合，计算出的解的相对误差也约为$\kappa_2(A)^{2} u$。Householder QR方法在该情况下产生的误差大小为$\kappa_2(A) u$。在上述例子中，$\kappa_2(A) \approx 3.6 \cdot 10^{6}$对应于9次多项式，所以$\kappa_2(A) u \approx 4 \cdot 10^{-10}$和$\kappa_2(A)^{2} u \approx 1.4 \cdot 10^{-3}$。两种误差均不超过这些数值。

@fig:dls-least-squares展示了所有次数不超过14的两种误差。在以十的幂为尺度的图中，斜线的上升速度大约是黑线的两倍，这与平方条件数的预测相符。在$d = 12$、$\kappa_2(A) \approx 6.8 \cdot 10^{8}$和$\kappa_2(A)^{2} \approx 4.6 \cdot 10^{17}$处，$1/u$约为50倍，因此计算出的$A^{\mathsf T} A$并非正定矩阵，Cholesky方法失效，而QR方法仍能给出7位正确数字。

::: figure fig:dls-least-squares {fig=c1-dls-least-squares width=0.9}
在 $[0, 1]$ 的 50 个等间距点上，以单项式基表示，对 $1 + t + \dots + t^{d}$ 进行最小二乘拟合时，各系数的最大误差随次数 $d$ 的变化情况（以十进制幂为尺度）。黑色：Householder QR 方法。斜体：使用 Cholesky 分解的正规方程；从 $d = 12$ 开始，当 $\kappa_2(A)^{2} u$ 为 50 或更大时，Cholesky 方法出现非正的主元，顶部的空心点标记这些失败情况。
:::

反例：即使$A$在精度方面是良态的，正规方程仍可能失效。以Läuchli矩阵[@lauchli1961]为例。
$$ A = \begin{pmatrix} 1 & 1 \\ \epsilon & 0 \\ 0 & \epsilon \end{pmatrix} , \qquad A^{\mathsf T} A = \begin{pmatrix} 1 + \epsilon^{2} & 1 \\ 1 & 1 + \epsilon^{2} \end{pmatrix} . $$
对于$\epsilon = 10^{-9}$，矩阵$A$的秩为2且$\kappa_2(A) \approx 1.4 \cdot 10^{9}$，因此QR方法能求解该问题，精度约为7位正确数字。但$\epsilon^{2} = 10^{-18}$小于$u$，所以$\operatorname{fl}(1 + \epsilon^{2}) = 1$，计算得到的$A^{\mathsf T} A$是所有元素均为1的奇异矩阵。在形成乘积之前、尚未求解任何方程时，信息$A$已丢失。

## 当残差较大时

平方条件数并非只是正规方程法的缺陷。当拟合效果不好时，最小二乘问题本身也更敏感。对$A$施加相对大小为$\epsilon$的扰动，会使解产生相对大小为以下量级的改变：
$$ \epsilon \left( \kappa_2(A) + \kappa_2(A)^{2} \frac{\lVert r \rVert_2}{\lVert A \rVert_2 \lVert x \rVert_2} \right) , $$
其中$r = b - Ax$是解处的残差［@bjorck1996，第1章］。当残差较小时，第一项占主导，此时QR方法比正规方程法精确$\kappa_2(A)$倍。当残差较大时，任何方法都有$\kappa^{2}$项，正规方程法损失不大。正规方程法还更快；当$\kappa_2(A)$较小时（例如低于$10^{3}$），$\kappa_2(A)^{2} u$仍然很小，因此正规方程法是首选方法。

::: pitfall pit:dls-monomials
单项式$1, t, \dots, t^{d}$在$[0, 1]$上构成病态基：$\kappa_2(A)$在@fig:dls-least-squares中每增加一次，约增长6倍。任何求解器都无法弥补这一点。高次fitting应使用正交多项式或切比雪夫多项式作基（参见@sec:bap-least-squares）。
:::

::: check chk:dls-least-squares
1. 若$\kappa_2(A) = 10^{5}$，在双精度下，对于残差较小的数据，正规方程和Householder QR方法分别能给出多少位正确的数字？
2. 为什么`LeastSquares`将反射作用于$[A \; b]$，而不是形成$Q$？
3. 对于哪些$\epsilon$，Läuchli矩阵的计算$A^{\mathsf T} A$恰好变为奇异？
:::
