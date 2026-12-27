---
title: 特征值还不够。
---

对于矩阵$A$，使$z - A$不可逆的数$z$是特征值。对算子来说，特征值可能漏掉这些数，所以需要一个更大的集合。

## 矩阵

设$A$为一个复$n \times n$矩阵。根据可逆矩阵定理（@thm:invertible-matrix），$z - A$可逆当且仅当$(z - A) x = 0$只有零解$x = 0$，即当$z$不是$A$的特征值时。因此，$z - A$仅在特征值处不可逆，这些特征值构成一个有限集。在这些特征值之外，$(z - A)^{-1}$的各个元素是$z$的有理函数，且在$(z - A)^{-1}$的范数在每个特征值附近趋于无穷大。

@fig:sptr-matrix展示了该矩阵的情况
$$ A = \begin{pmatrix} 0 & 1 & 0 \\ -1 & 0 & 1 \\ 0 & 0 & -1 \end{pmatrix} . $$
它是分块上三角矩阵，因此它的特征值就是分块$\begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$的特征值$\pm i$，再加上最后一个对角元素$-1$。

::: figure fig:sptr-matrix {fig=n7-sptr-matrix width=0.6}
矩阵$A$的特征值$i$、$-i$和$-1$（用点标出），以及范数$\lVert (z - A)^{-1} \rVert$在水平$1$、$2$、$4$和$8$处的等值线。每条曲线都包围范数更大的区域；水平值越大，这些区域就越缩小到特征值处。
:::

图中的范数是$\mathbb{C}^3$上欧几里得范数诱导的算子范数，也就是最大的奇异值。下面的算法在点$z$组成的网格上计算它。

::: algorithm alg:sptr-resolvent (矩阵预解式的范数)
1. 给定一个复$n \times n$矩阵$A$和点$z_1, \dots, z_m$
2. 对$k = 1, \dots, m$：用带部分主元的高斯-约旦消元法求$z_k - A$的逆
3. 若一个主元的模小于 $10^{-14}$，则返回 $r_k = \infty$
4. 否则返回$r_k = \lVert (z_k - A)^{-1} \rVert$，即用幂法在$B^* B$上求得的最大奇异值。其中$B$是$(z_k - A)^{-1}$除以其最大元素的模，最后再乘回这个模。
:::

```go file=examples/N7/spectrum/spectrum.go region=resolvent
r := make([]float64, len(zs))
for k, z := range zs {
    inv, ok := Inverse(shift(a, z))
    if !ok {
        r[k] = math.Inf(1)
        continue
    }
    r[k] = Norm(inv)
}
```

## 没有特征值的算子

第3章的四个算子中，有三个根本没有特征值。不过，对某些$z$，算子$z - T$没有有界逆。

::: example ex:sptr-volterra-no-eigenvalue (Volterra 算子)
设$V f = \lambda f$且$f \in L^2[0, 1]$。若$\lambda = 0$，则$V f = 0$，又因$V$是单射（@prop:bop-volterra-range），所以$f = 0$。若$\lambda \ne 0$，则$f = V f / \lambda$连续，因此$V f$的导数为$f$，$f$的导数为$f/\lambda$。此外$f(0) = V f(0)/\lambda = 0$。所以$(e^{-x/\lambda} f)' = 0$且$f = 0$。因此$V$没有特征值。

但$0 - V = -V$没有有界逆。每个$V f$都连续，且$V f(0) = 0$，而常数$1$不是这种形式。
:::

::: example ex:sptr-shift-no-eigenvalue (右移算子)
设$S x = z x$且$x \in \ell^2$。前几项给出$0 = z x_1$，后几项给出$x_k = z x_{k+1}$，其中$k \ge 1$。若$z = 0$，则$S x = 0$，且由$S$保持范数可得$x = 0$。若$z \ne 0$，则$x_1 = 0$，进而$x_2 = x_1/z = 0$，依此类推，因此$x = 0$。故$S$没有特征值。但$S$不是满射，因为每个$S x$的第一项都是$0$（@prop:bop-shift-isometry）。所以$0 - S$没有逆。
:::

::: example ex:sptr-multiplication-no-eigenvalue (乘以$x$的算子)
设$M f = z f$，则$(x - z) f(x) = 0$对几乎处处的$x$成立。因子$x - z$至多在一个点处为$0$，所以$f = 0$几乎处处成立，因此$M$没有特征值。现设$z \in [0, 1]$。若$(z - M) f = 1$，则$f(x) = 1/(z - x)$对几乎处处的$x$成立。但$\int_0^1 |z - x|^{-2} \, dx = \infty$，所以$f \notin L^2[0, 1]$。因此对每个$z \in [0, 1]$，$z - M$都不是满射。
:::

对于这三个算子，这里找到的数$z$都属于@fig:sptr-opening所代表的集合。第8.3节证明，这些集合恰好是使$z - T$没有有界逆的$z$构成的集合。

## 实数标量还不够

$\mathbb{R}^2$绕直角旋转的矩阵是$\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$。对实数$t$，矩阵$t I$减去它的行列式为$t^2 + 1 > 0$，因此它是可逆的。若只用实数标量，这个旋转的谱中将没有任何数。在$\mathbb{C}$上，它有特征值$\pm i$。第8.4节证明，在$\mathbb{C}$上，有界算子的谱永不为空。因此本章的标量是复数。

## 本章安排

第8.2节构造希尔伯特空间上有界算子的伴随算子$T^*$，以及巴拿赫空间上的对偶映射$T'$。第8.3节定义谱$\sigma(T)$，把它分成三部分，并计算移位算子和$M$的谱。第8.4节证明$\sigma(T)$非空，第8.5节求出其最大模。第8.6节确定自伴算子的谱。第8.7节把移位算子看成全纯函数空间上乘以$z$的乘法算子。

::: check chk:sptr-examples
1. 求对角矩阵$A$在$z = 0$和$z = 2i$处的$\lVert (z - A)^{-1} \rVert$，其元素为$1$和$-1$。
2. 证明对于每一个$z \in \mathbb{C}$，$z - M$是单射的。求$2 - M$的逆及其范数。
3. 找出一个不在$S$的范围内的向量$\ell^2$，并证明它到该范围的距离为$1$。
:::
