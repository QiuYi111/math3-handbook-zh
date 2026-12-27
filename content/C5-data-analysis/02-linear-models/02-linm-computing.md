---
title: 计算拟合
---

A1 给出了计算 $\hat\beta$ 的两种方法。第一种方法构造 $X^{\mathsf T} X$ 和 $X^{\mathsf T} y$，并用 Cholesky 分解求解正规方程。第二种方法将 $X = QR$ 分解，其中 $Q \in \mathbb{R}^{n \times p}$ 的列是标准正交的，$R$ 是上三角矩阵，然后求解三角方程组 $R \hat\beta = Q^{\mathsf T} y$（@thm:least-squares-qr）。在精确算术下两种方法结果一致；在浮点运算下则不然，而设计矩阵的条件数 $\kappa_2(X) = \sigma_1/\sigma_p$ 决定了差异有多大。

## 为什么用 QR 分解

矩阵 $X^{\mathsf T} X$ 的奇异值为 $\sigma_j^2$，因此 $\kappa_2(X^{\mathsf T} X) = \kappa_2(X)^2$（@prop:dls-normal-equations-condition）。用浮点数构造它时，产生的相对误差接近单位舍入误差 $u = 2^{-53}$。对于条件数为 $\kappa^2$ 的矩阵，这个误差可能使解产生接近 $u \kappa^2$ 的相对变化。Householder QR 不会构造 $X^{\mathsf T} X$。C3 证明了：当数据只改变几个舍入单位时，它的解就是精确的最小二乘解（@thm:qrl-ls-backward-stable）。结合问题的敏感性（@thm:qrl-ls-perturbation），其误差最多是
$$ u \Bigl( \frac{\kappa}{\cos\theta} + \kappa^2 \tan\theta \Bigr) , $$ {#eq:linm-qr-error}
其中 $\theta$ 是 $y$ 与 $X$ 的列空间之间的夹角。当拟合很接近时，$\theta$ 很小，QR 约损失 $\log_{10} \kappa$ 位有效数字，只有正规方程的一半。

对于设计矩阵为 $[\mathbf{1} \ \text{weight} \ \text{hp}]$ 的汽车数据，重量以磅为单位，$\kappa_2(X) = 11474$。拟合并不接近：$\sin\theta = \lVert r \rVert / \lVert y \rVert = 0.171$。此时 $u \kappa / \cos\theta = 1.3 \cdot 10^{-12}$ 和 $u \kappa^2 \tan\theta = 2.5 \cdot 10^{-9}$，因此 @eq:linm-qr-error 中的第二项占主导，两种方法的误差上界都在 $u\kappa^2$ 附近。在 Go 程序中，两种拟合结果一致到 $6.6 \cdot 10^{-16}$。

@sec:linm-basis 会遇到 $\kappa > 10^{10}$ 的设计，此时正规方程得不到任何正确数字，因此该程序包用 QR 进行拟合。

::: algorithm alg:linm-qr-fit (用 Householder QR 分解求最小二乘解)
**输入：**秩为 $p$ 的 $X \in \mathbb{R}^{n \times p}$，其中 $n \ge p$，以及 $y \in \mathbb{R}^n$。

1. 用 Householder 反射将 $X = QR$ 进行分解（@alg:qrl-householder-qr），并保留这些反射。
2. 将反射应用到 $y$ 上，得到 $c = Q^{\mathsf T} y$。
3. 用回代法求解 $R \hat\beta = c$，其中只使用 $R$ 和 $c$ 的前 $p$ 行。
4. 返回 $\hat\beta$、残差 $r = y - X\hat\beta$、$\mathrm{RSS} = \lVert r \rVert^2$ 以及帽子值 $h_{ii} = \lVert q_i \rVert^2$，其中 $q_i^{\mathsf T}$ 是 $n \times p$ 因子 $Q$ 的第 $i$ 行。

**输出：**拟合结果。分解的代价约为 $2np^2 - \frac23 p^3$ 次浮点运算，其余部分为 $O(np)$ 次。
:::

帽子值可以直接得到，因为 $H = Q Q^{\mathsf T}$。Go 函数调用 `examples/C3/qr`。

```go file=examples/C5/linmodel/linmodel.go region=qr-fit
h := qr.HouseholderQR(X)
c := h.QTVec(y) // Qᵀy; its last n - p entries are the residual in the rotated basis
p := X.Cols
beta := make([]float64, p)
for i := p - 1; i >= 0; i-- { // back substitution with R
    s := c[i]
    for j := i + 1; j < p; j++ {
        s -= h.R.At(i, j) * beta[j]
    }
    beta[i] = s / h.R.At(i, i)
}
```

## 中心化

条件数 11474 来自数据的单位和数据的位置。重量在 1613 到 5140 磅之间，远离 0，因此它的列几乎是全 1 列的倍数。

::: theorem thm:linm-centring (中心化与条件数)
设 $x \in \mathbb{R}^n$ 不是常数，其均值 $m = \frac1n \sum_i x_i$，且 $v = \frac1n \sum_i (x_i - m)^2$，并设 $X = [\mathbf{1} \ x]$。则
$$ \kappa_2(X) + \frac{1}{\kappa_2(X)} = \frac{1 + v + m^2}{\sqrt{v}} . $$ {#eq:linm-centring}
在平移后的列 $x - c \mathbf{1}$ 中，当 $c = m$ 时条件数最小，此时 $\kappa_2(X) = \max(\sqrt{v}, 1/\sqrt{v})$。如果再将列缩放，使 $v = 1$，则 $\kappa_2(X) = 1$。
:::

::: proof
矩阵$X^{\mathsf T} X$的元素为$n$、$\sum_i x_i = nm$和$\sum_i x_i^2 = n(v + m^2)$，所以
$$ X^{\mathsf T} X = n \begin{bmatrix} 1 & m \\ m & v + m^2 \end{bmatrix} . $$
它的迹为 $T = n(1 + v + m^2)$，行列式为 $D = n^2 (v + m^2 - m^2) = n^2 v > 0$。它的特征值 $\lambda_1 \ge \lambda_2 > 0$ 为 $\sigma_1^2$ 和 $\sigma_2^2$，所以 $\kappa^2 = \lambda_1/\lambda_2$，其中 $\kappa = \kappa_2(X)$。于是
$$ \Bigl( \kappa + \frac1\kappa \Bigr)^2 = \frac{\lambda_1}{\lambda_2} + 2 + \frac{\lambda_2}{\lambda_1} = \frac{(\lambda_1 + \lambda_2)^2}{\lambda_1 \lambda_2} = \frac{T^2}{D} = \frac{(1 + v + m^2)^2}{v} . $$
@eq:linm-centring 的两边都为正数，因此 @eq:linm-centring 成立。

平移 $x - c\mathbf{1}$ 保持 $v$ 不变，并把 $m$ 变为 $m - c$，因此右边在 $c = m$ 处最小。由于 $t \mapsto t + 1/t$ 在 $[1, \infty)$ 和 $\kappa \ge 1$ 上递增，$\kappa$ 也在那里最小。当 $m = 0$ 时，方程 $\kappa + 1/\kappa = \sqrt{v} + 1/\sqrt{v}$ 给出 $\kappa = \max(\sqrt{v}, 1/\sqrt{v})$。
:::

::: lean thm:linm-centring
:::

对于以磅为单位的重量，$m = 2977.6$ 且 $\sqrt{v} = 848.3$，由 @eq:linm-centring 得 $\kappa_2([\mathbf{1} \ x]) = 11299.6$。中心化后 $\kappa_2 = 848.3$，可见单位仍然重要。以千磅为单位时 $\kappa_2 = 12.40$，中心化后 $\kappa_2 = 1/0.8483 = 1.179$。@exr:linm-centring 给出了第二种证明。

平移 $x$ 只改变截距；中心化后，截距就是平均燃油经济性 23.446。

对于 $[\mathbf{1} \ \text{weight} \ \text{hp}]$，当两列都中心化时，$\kappa_2$ 从 11474 降到 849.0；当再缩放到方差为 1 时，降到 3.71。剩余部分并没有消失。对于两个标准化列，若相关系数为 $\rho$，矩阵 $X^{\mathsf T} X$ 是 $n$ 倍的分块对角矩阵，两个对角块分别为 $1$ 和 $\begin{bmatrix} 1 & \rho \\ \rho & 1 \end{bmatrix}$。其特征值为 $n$、$n(1 + \rho)$ 和 $n(1 - \rho)$，所以
$$ \kappa_2(X) = \sqrt{\frac{1 + \rho}{1 - \rho}} = \sqrt{\frac{1.8645}{0.1355}} = 3.71 $$
对于 $\rho = 0.8645$，即重量与马力的相关系数。无论怎样改变单位或原点，它都不会消失；第 4 章会讨论这类设计。

::: check chk:linm-computing
1. 为什么矩阵$X^{\mathsf T} X$的条件数是$\kappa_2(X)^2$？
2. 用 @eq:linm-centring 求 $x = (0, 2)$ 时的 $\kappa_2([\mathbf{1} \ x])$。
3. 中心化重量时，$\hat\beta_0$、$\hat\beta_1$ 和残差中哪一个会改变？
:::
