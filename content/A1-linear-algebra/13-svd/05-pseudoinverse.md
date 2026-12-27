---
title: 伪逆
---

非方阵，或奇异方阵，没有逆。但只要只对正的奇异值取倒数，公式@eq:svd-inverse仍然有意义。所得结果是最好的逆的替代，能解各种最小二乘问题。

::: definition def:pseudoinverse (伪逆)
设$A = U\Sigma V^{\mathsf T}$是秩为$r$的$m \times n$矩阵$A$的奇异值分解。$A$的**伪逆**是$n \times m$矩阵
$$ A^{+} = V\Sigma^{+}U^{\mathsf T} = \frac{1}{\sigma_1}\mathbf{v}_1\mathbf{u}_1^{\mathsf T} + \dots + \frac{1}{\sigma_r}\mathbf{v}_r\mathbf{u}_r^{\mathsf T} , $$ {#eq:pinv}
其中$\Sigma^{+}$是$n \times m$矩阵，对角线上是$1/\sigma_1, \dots, 1/\sigma_r$，其余地方为零。
:::

伪逆在能还原的地方还原$A$。对$i \le r$，它把$\mathbf{u}_i$映回$\mathbf{v}_i/\sigma_i$；它把左零空间映为零。所以对$i \le r$有$A^{+}A\mathbf{v}_i = \mathbf{v}_i$，对$i > r$有$A^{+}A\mathbf{v}_i = \mathbf{0}$。换句话说，$A^{+}A$是到行空间的正交投影；同样，$AA^{+}$是到列空间的正交投影。在行空间和列空间上，$A$和$A^{+}$互为逆。

这个定义似乎依赖于$U$和$V$的选择，而它们并不唯一。其实不依赖：@thm:pseudoinverse不用分解就刻画了$A^{+}\mathbf{b}$，所以所有选择给出同一个矩阵。

::: theorem thm:pseudoinverse (伪逆求解最小二乘问题)
对$\mathbb{R}^m$中的每个$\mathbf{b}$，向量$\mathbf{x}^{+} = A^{+}\mathbf{b}$使$\lVert A\mathbf{x} - \mathbf{b} \rVert$最小。在所有使它最小的向量中，$\mathbf{x}^{+}$是唯一长度最短的，也是$A$的行空间中唯一的一个。
:::

::: proof
令$\mathbf{y} = V^{\mathsf T}\mathbf{x}$，$\mathbf{c} = U^{\mathsf T}\mathbf{b}$。正交矩阵保持长度，所以
$$ \lVert A\mathbf{x} - \mathbf{b} \rVert^2 = \lVert U^{\mathsf T}(U\Sigma V^{\mathsf T}\mathbf{x} - \mathbf{b}) \rVert^2 = \lVert \Sigma\mathbf{y} - \mathbf{c} \rVert^2 = \sum_{i=1}^{r} (\sigma_iy_i - c_i)^2 + \sum_{i=r+1}^{m} c_i^2 . $$
最后一个和与$\mathbf{y}$无关。当$y_i = c_i/\sigma_i$对$i \le r$成立、$y_{r+1}, \dots, y_n$任取时，第一个和恰好为零。所以极小化向量是$\mathbf{x} = V\mathbf{y}$，其中这些$y_1, \dots, y_r$取上述值，其余分量任意。由于$\lVert \mathbf{x} \rVert = \lVert \mathbf{y} \rVert$，最短的那个有$y_{r+1} = \dots = y_n = 0$。这个向量是$\mathbf{x} = \sum_{i \le r} (c_i/\sigma_i)\mathbf{v}_i = \sum_{i \le r} \mathbf{v}_i(\mathbf{u}_i^{\mathsf T}\mathbf{b})/\sigma_i = A^{+}\mathbf{b}$。它是由$\mathbf{v}_1, \dots, \mathbf{v}_r$张成的空间中唯一的极小化向量；由@thm:svd-rank，这个空间就是行空间。
:::

::: lean thm:pseudoinverse
:::

@fig:pseudoinverse-geometry展示奇异$2 \times 2$矩阵的定理。在$\mathbb{R}^m$中，向量$\mathbf{b}$不在列空间内，我们能达到的最好结果是它的投影$\mathbf{p}$。在$\mathbb{R}^n$中，$A\mathbf{x} = \mathbf{p}$的所有解构成一条与零空间平行的直线。伪逆取这条直线上离原点最近的点，也就是直线与行空间的交点。

::: figure fig:pseudoinverse-geometry {fig=a1-pseudoinverse-geometry width=0.9}
$A = \begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$和$\mathbf{b} = (3, 1)$的伪逆。右图，$\mathbb{R}^m$中：列空间是过$(1, 2)$的直线，$\mathbf{p} = (1, 2)$是$\mathbf{b}$的投影。左图，$\mathbb{R}^n$中：$A\mathbf{x} = \mathbf{p}$的解构成一条与零空间平行的直线。它在行空间中的点是$\mathbf{x}^{+} = A^{+}\mathbf{b} = (0.2, 0.4)$，即最短解。
:::

::: example ex:pinv-rank-one
对于$A = \begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix} = \mathbf{w}\mathbf{w}^{\mathsf T}$，其$\mathbf{w} = (1, 2)$，约化SVD只有一项：$\sigma_1 = 5$，$\mathbf{u}_1 = \mathbf{v}_1 = (1, 2)/\sqrt5$。所以
$$ A^{+} = \frac{1}{5}\mathbf{v}_1\mathbf{u}_1^{\mathsf T} = \frac{1}{25}\begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix} = \frac{A}{25} . $$
对于$\mathbf{b} = (3, 1)$，这给出$\mathbf{x}^{+} = (3 + 2, 6 + 4)/25 = (0.2, 0.4)$，以及$A\mathbf{x}^{+} = (1, 2) = \mathbf{p}$，如图所示。
:::

::: example ex:pinv-tall
对于@ex:svd-tall中的高矩阵$B$，已知$\sigma_1 = \sqrt3$，$\sigma_2 = 1$，
$$ B^{+} = \frac{1}{\sqrt3}\,\frac{1}{\sqrt2}\begin{bmatrix} 1 \\ 1 \end{bmatrix}\frac{1}{\sqrt6}\begin{bmatrix} 2 & 1 & 1 \end{bmatrix} + \frac{1}{\sqrt2}\begin{bmatrix} -1 \\ 1 \end{bmatrix}\frac{1}{\sqrt2}\begin{bmatrix} 0 & 1 & -1 \end{bmatrix} = \frac{1}{3}\begin{bmatrix} 1 & -1 & 2 \\ 1 & 2 & -1 \end{bmatrix} . $$
验证：$B^{+}B = I$是2阶的，因为$B$的列向量线性无关。
:::

有两个特殊情形把伪逆与前几章联系起来。如果$A$是方阵且可逆，那么$r = m = n$，$\Sigma^{+} = \Sigma^{-1}$，并且$A^{+} = A^{-1}$。如果$A$的列向量线性无关，那么由@prop:orth-gram-invertible，$A^{\mathsf T}A$可逆，并且
$$ A^{+} = (A^{\mathsf T}A)^{-1}A^{\mathsf T} , $$ {#eq:pinv-full-column-rank}
因为$(A^{\mathsf T}A)^{-1}A^{\mathsf T} = V(\Sigma^{\mathsf T}\Sigma)^{-1}V^{\mathsf T}V\Sigma^{\mathsf T}U^{\mathsf T} = V(\Sigma^{\mathsf T}\Sigma)^{-1}\Sigma^{\mathsf T}U^{\mathsf T}$，$(\Sigma^{\mathsf T}\Sigma)^{-1}\Sigma^{\mathsf T} = \Sigma^{+}$。这是正规方程的矩阵@eq:orth-normal-equations。当列向量线性相关时，正规方程有许多解，伪逆选出最短的那个，如@ex:lsq-normal-dependent。

::: algorithm alg:pinv (用SVD计算伪逆)
1. 计算$A = U\Sigma V^{\mathsf T}$
2. 选定一个容差，把每个满足$\sigma_i \le \text{tol} \cdot \sigma_1$的项都当作零
3. 返回$\mathbf{v}_i\mathbf{u}_i^{\mathsf T}/\sigma_i$对其余$\sigma_i$的和
:::

用 Go 语言：

```go file=examples/A1/svd/pinv.go region=pinv
u, sigma, v, _ := SVD(a)
m, n := len(a), len(a[0])
x := zeros(n, m)
for k, s := range sigma {
    if s <= tol*sigma[0] {
        break // the values are sorted, so the rest count as zero too
    }
    for i := 0; i < n; i++ { // add v_k u_k^T / σ_k
        for j := 0; j < m; j++ {
            x[i][j] += v[i][k] * u[j][k] / s
        }
    }
}
return x
```

容差很重要。在浮点运算中，一个秩为1的矩阵，例如$\begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$，可能算出$\sigma_2 = 10^{-16}$而不是0，而$1/\sigma_2 = 10^{16}$会破坏结果。伪逆不是$A$的连续函数：矩阵$\operatorname{diag}(1, \varepsilon)$的伪逆是$\operatorname{diag}(1, 1/\varepsilon)$，当$\varepsilon \to 0$时，它们并不趋于$\operatorname{diag}(1, 0)^{+} = \operatorname{diag}(1, 0)$。像$10^{-12}$这样的容差要做选择：低于它的奇异值被当作噪声。程序包的测试用下一条备注中的四个条件检验结果。

::: remark rem:penrose
彭罗斯于1955年证明了$X = A^{+}$是唯一具有
$$ AXA = A , \qquad XAX = X , \qquad (AX)^{\mathsf T} = AX , \qquad (XA)^{\mathsf T} = XA $$
@penrose1955。这四个等式不用做任何分解就能确定$A^{+}$。@exr:svd-penrose请你检验$A^{+}$是否满足这些等式。
:::

::: check chk:svd-pinv
1. 大小为$m \times n$的零矩阵的伪逆是什么？
2. 求 $A^{+}$ 对 $A = \operatorname{diag}(2, 0, -5)$ 的导数。
3. 对于$B$中的@ex:svd-tall，用$\mathbf{b} = (2, 1, 1)$计算$B^{+}\mathbf{b}$，并验证$B\mathbf{x}^{+} = \mathbf{b}$。
:::
