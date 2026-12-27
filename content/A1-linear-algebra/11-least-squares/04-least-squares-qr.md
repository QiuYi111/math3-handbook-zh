---
title: 用 QR 分解求最小二乘解
---

取矩阵和右边部分
$$ A = \begin{bmatrix} 1 & 1 \\ \varepsilon & 0 \\ 0 & \varepsilon \end{bmatrix}, \qquad \mathbf{b} = \begin{bmatrix} 2 \\ \varepsilon \\ \varepsilon \end{bmatrix}, \qquad \varepsilon = 10^{-8} . $$
各列线性无关，$A\mathbf{x} = \mathbf{b}$有精确解$\mathbf{x} = (1, 1)$。正规方程组的矩阵为
$$ A^{\mathsf T}A = \begin{bmatrix} 1 + \varepsilon^2 & 1 \\ 1 & 1 + \varepsilon^2 \end{bmatrix} , $$
并且$\varepsilon^2 = 10^{-16}$。用双精度计算时，$1 + 10^{-16}$舍入为$1$，因为与$1$相邻的数是$1 \pm 2^{-53}$，或者离得更远，并且$2^{-53} \approx 1.1 \cdot 10^{-16}$。因此计算机存储的$A^{\mathsf T}A$是一个矩阵，它的四个元素都是$1$，是一个奇异矩阵。正规方程法失效，尽管$A$本身并不是难题。这个矩阵由彼得·劳赫利（Peter Läuchli）提出。本节讲述不借助$A^{\mathsf T}A$的最小二乘求解方法。

## 三角方程组

::: theorem thm:least-squares-qr (用 QR 分解求最小二乘解)
设$A$是列线性无关的$m \times n$矩阵，并设$A = QR$，其中$Q$是$m \times n$的矩阵，列向量标准正交，$R$是可逆的上三角矩阵。$A\mathbf{x} = \mathbf{b}$的最小二乘解是三角方程组的解
$$ R\,\hat{\mathbf{x}} = Q^{\mathsf T}\mathbf{b} . $$ {#eq:lsq-qr}
:::

::: proof
由于$Q^{\mathsf T}Q = I$，法方程@eq:lsq-normal-equations可写为$R^{\mathsf T}Q^{\mathsf T}QR\hat{\mathbf{x}} = R^{\mathsf T}Q^{\mathsf T}\mathbf{b}$，即$R^{\mathsf T}R\hat{\mathbf{x}} = R^{\mathsf T}Q^{\mathsf T}\mathbf{b}$。矩阵$R^{\mathsf T}$可逆，因此当且仅当$R\hat{\mathbf{x}} = Q^{\mathsf T}\mathbf{b}$成立。
:::

::: lean thm:least-squares-qr
:::

@sec:householder中的Householder方法给出了更多内容：一个$m \times m$正交矩阵$Q$，和一个$m \times n$矩阵，它的左上角$n \times n$块$R_1$是上三角矩阵，其余各行都是零。这给出了第二种证明，并且显示了残差的大小。正交矩阵保持长度（@prop:orthogonal-matrix），所以对每个$\mathbf{x}$
$$ \lVert \mathbf{b} - A\mathbf{x} \rVert^2 = \lVert Q^{\mathsf T}\mathbf{b} - Q^{\mathsf T}A\mathbf{x} \rVert^2 = \left\lVert \begin{bmatrix} \mathbf{c}_1 \\ \mathbf{c}_2 \end{bmatrix} - \begin{bmatrix} R_1\mathbf{x} \\ \mathbf{0} \end{bmatrix} \right\rVert^2 = \lVert \mathbf{c}_1 - R_1\mathbf{x} \rVert^2 + \lVert \mathbf{c}_2 \rVert^2 , $$ {#eq:lsq-qr-split}
其中$\mathbf{c}_1$是$Q^{\mathsf T}\mathbf{b}$的前$n$项，$\mathbf{c}_2$是其余的$m - n$项。第二项与$\mathbf{x}$无关。第一项在$R_1\mathbf{x} = \mathbf{c}_1$的解处为0，对每个其他$\mathbf{x}$都为正。所以最小二乘解满足$R_1\hat{\mathbf{x}} = \mathbf{c}_1$，最小二乘误差是$\lVert \mathbf{c}_2 \rVert^2$，无须计算残差。

::: example ex:lsq-qr-line (弹簧问题用QR求解)
对于@eq:lsq-four-points中的四个点，对列向量$\mathbf{1} = (1, 1, 1, 1)$和$\mathbf{t} = (0, 1, 2, 3)$做Gram-Schmidt正交化，得到以下结果。

1. $r_{11} = \lVert \mathbf{1} \rVert = 2$ 和 $\mathbf{q}_1 = \tfrac12(1, 1, 1, 1)$。
2. $r_{12} = \mathbf{q}_1 \cdot \mathbf{t} = 3$ 和 $\mathbf{v}_2 = \mathbf{t} - 3\mathbf{q}_1 = (-1.5, -0.5, 0.5, 1.5)$。
3. $r_{22} = \lVert \mathbf{v}_2 \rVert = \sqrt5$ 和 $\mathbf{q}_2 = \mathbf{v}_2/\sqrt5$。
4. 对于$\mathbf{b} = (1, 2, 2, 4)$，$Q^{\mathsf T}\mathbf{b} = (\mathbf{q}_1 \cdot \mathbf{b}, \mathbf{q}_2 \cdot \mathbf{b}) = (4.5, 4.5/\sqrt5)$。
5. 方程组$R\hat{\mathbf{x}} = Q^{\mathsf T}\mathbf{b}$为$2c + 3d = 4.5$和$\sqrt5\,d = 4.5/\sqrt5$。回代得到$d = 0.9$和$c = (4.5 - 2.7)/2 = 0.9$。

这就是@ex:lsq-regression中的直线。向量$\mathbf{q}_2$等于$\mathbf{t} - \bar t\,\mathbf{1}$除以它的长度，所以公式@eq:lsq-regression-line换一种写法就是QR。
:::

## 两种算法

::: algorithm alg:lsq-normal (用正规方程求解最小二乘问题)
1. $G \leftarrow A^{\mathsf T}A$和$\mathbf{c} \leftarrow A^{\mathsf T}\mathbf{b}$，
2. 用消元法解$G\hat{\mathbf{x}} = \mathbf{c}$（或用第12章的Cholesky分解）
3. 返回$\hat{\mathbf{x}}$
:::

::: algorithm alg:lsq-qr (用QR求解最小二乘问题)
1. 用Householder反射分解$A = QR$（@alg:householder-qr）
2. 对$i = 1, \dots, n$：
3. | $c_i \leftarrow \mathbf{q}_i \cdot \mathbf{b}$
4. 用回代法解$R\hat{\mathbf{x}} = \mathbf{c}$
5. 返回$\hat{\mathbf{x}}$
:::

包`lsq`中的Go函数`Normal`和`QR`按这两个算法实现。它们使用第10章包`qr`中的矩阵和函数`Householder`。函数`Solve`进行带行交换的消元，当某一列没有非零主元时报告`ErrSingular`。

```go file=examples/A1/lsq/lsq.go region=normal
at := qr.Transpose(a)
g := qr.Mul(at, a) // the n by n matrix A^T A
c := make([]float64, len(at))
for i := range at {
    c[i] = qr.Dot(at[i], b) // entry i of A^T b
}
return Solve(g, c)
```

```go file=examples/A1/lsq/lsq.go region=qr
c := make([]float64, n)
for i := 0; i < n; i++ {
    c[i] = qr.Dot(qr.Column(q, i), b) // entry i of Q^T b
}
return BackSubstitute(r, c) // R x = c, with the top n rows of R
```

在精确算术中，两者的结果相同，都是$\hat{\mathbf{x}}$。它们的运算量相近。形成$A^{\mathsf T}A$约需$mn^2$次运算，因为它是矩阵对称的；再解$n \times n$方程组约需$\tfrac13 n^3$次运算。Householder QR约需$2mn^2 - \tfrac23 n^3$次运算。对于高矩阵，正规方程法的运算量约为一半。

它们的精度却相差很大。测试在Läuchli矩阵上进行，两种方法都运行了。函数`Normal`返回`ErrSingular`，原因在本节开头已说明。函数`QR`返回$(1, 1)$，误差低于$10^{-7}$。它的第一次反射除舍入误差外，把第一列$(1, 10^{-8}, 0)$映到$(-1, 0, 0)$，而小数$\varepsilon$保留在$R$和$Q^{\mathsf T}\mathbf{b}$中，由它们决定结果。另一项测试在$[0, 1]$上的21个点处，用来自一个已知多项式的数据拟合一个10次多项式。QR求出的系数相对误差约为$10^{-11}$，正规方程法的误差约为$10^{-3}$。

原因是$A^{\mathsf T}A$中的平方。$A$的元素带有大小为$\varepsilon$的信息，在$A^{\mathsf T}A$中这些信息的大小是$\varepsilon^2$。浮点数只保留相对于最大元素固定位数的数字，所以计算机丢失这些信息的阈值提前了一半。第@sec:conditioning节论述条件数时，会说明这如何用条件数来衡量。因式分解直接在$A$上进行，所用的正交矩阵不会使误差增长。

::: pitfall pit:lsq-qqt
设$m \times n$矩阵$Q$的列向量标准正交，且$m > n$，则$Q^{\mathsf T}Q = I_n$，但$QQ^{\mathsf T} \neq I_m$。所以不能在$R\hat{\mathbf{x}} = Q^{\mathsf T}\mathbf{b}$左边乘上$Q$，就得出$A\hat{\mathbf{x}} = \mathbf{b}$。得到的是$A\hat{\mathbf{x}} = QQ^{\mathsf T}\mathbf{b}$，而$QQ^{\mathsf T}$是到$C(A)$上的投影矩阵。这才是对的：拟合结果是$\mathbf{b}$的投影，不是$\mathbf{b}$的投影。
:::

::: pitfall pit:lsq-form-q
软件不需要把$Q$作为一个矩阵存起来。它可以在分解$A$的过程中把反射依次作用于$\mathbf{b}$，就好像$\mathbf{b}$是又添加的一列，最后就得到$Q^{\mathsf T}\mathbf{b}$。我们的Go代码显式地构造$Q$，因为这样写比较短。对于大规模问题，构造$Q$白白耗费时间和存储空间。
:::

::: check chk:least-squares-qr
1. 若$A = QR$，其中$Q = \tfrac12\begin{bmatrix} 1 & 1 \\ 1 & -1 \\ 1 & 1 \\ 1 & -1 \end{bmatrix}$和$R = \begin{bmatrix} 2 & 1 \\ 0 & 1 \end{bmatrix}$，求$\mathbf{b} = (1, 0, 1, 2)$的最小二乘解。
2. 在@eq:lsq-qr-split中，当$\mathbf{b}$处于$C(A)$时，$\lVert \mathbf{c}_2 \rVert$是多少？
3. 为什么计算机把$1 + 10^{-16}$存为$1$，却把$1 + 10^{-8}$存为与$1$不同的数？
:::
