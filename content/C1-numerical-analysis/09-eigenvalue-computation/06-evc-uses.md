---
title: 根与求积节点作为特征值
---

前两章各留下了一个问题，本章来解决。第2章把多项式的全部根表示为某个矩阵的特征值，第6章用同样的方法求出高斯求积公式的节点。现在有了QR算法，我们可以明白这两种方法为什么有效，以及它们的精度如何。

## 伴随矩阵

设 $p(x) = x^{n} + c_{n - 1} x^{n - 1} + \dots + c_1 x + c_0$。其伴随矩阵 $C$（@def:rcf-companion）对角线以下为1，最后一列的元素为 $-c_0, \dots, -c_{n - 1}$，其余位置为0。在Go中：

```go file=examples/C1/eigen/eigen.go region=companion
for i := range a {
    a[i] = make([]float64, n)
    if i > 0 {
        a[i][i-1] = 1 // ones below the diagonal
    }
    a[i][n-1] = -c[i] // -c_0, ..., -c_{n-1} in the last column
}
```

::: proposition prop:evc-companion (根作为特征值)
$C$的特征多项式是$p$。对$p$的每个根$r$，行向量$w_r = (1, r, r^{2}, \dots, r^{n - 1})$是左特征向量：$w_r C = r \, w_r$。
:::

::: proof
第一个论断是@thm:rcf-cyclic-companion。对于第二个论断，$C$的第$j < n$列是$e_{j + 1}$，所以$w_r C$的第$j$个分量为$r^{j} = r \cdot r^{j - 1}$。第$n$列是$(-c_0, \dots, -c_{n - 1})^{\mathsf T}$，所以$w_r C$的第$n$个分量为$-(c_0 + c_1 r + \dots + c_{n - 1} r^{n - 1}) = r^{n} - p(r) = r \cdot r^{n - 1}$。
:::

::: lean prop:evc-companion
:::

所以`Roots`调用`Eig`处理$C$。该方法不需要初值，也能求出复根；对于含有$n$个数的题目，它需要$O(n^{3})$次浮点运算和$O(n^{2})$的存储空间。先进行平衡处理（一种对角相似变换，使各行和各列的范数大小接近），可以在系数大小相差悬殊时提高精度。

QR算法对$C$是向后稳定的：计算出的根是$C + E$的精确特征值，其中$\lVert E \rVert$的阶为$u \lVert C \rVert$。一般的$E$会破坏伴随形式，所以这还不是关于$p$的结论。Edelman和Murakami证明了，在一阶近似下，计算出的根是某个附近多项式的精确根[@edelmanmurakami1995]。当$C$经过平衡处理后，该多项式系数的误差为$u$乘以系数大小这一量级。因此，该方法的精度取决于根的条件数允许的程度。对于Wilkinson多项式@eq:flp-wilkinson，这种精度很差，如第1章（@exr:evc-roots-compute）所言。

对于以切比雪夫基表示的多项式，$p = \sum_k a_k T_k$，转换到标准幂次基是病态的。戈德同事矩阵在切比雪夫基中完成相同的工作：它是切比雪夫多项式的雅可比矩阵，其中一行发生秩一变化[@good1961]。其特征值是$p$的根，这也是如何从切比雪夫插值多项式（第四章）求得函数在$[-1, 1]$上的实根的方法[@trefethen2019，第十八章]。

## 高斯节点

Golub-Welsch方法（@prop:qdr-golub-welsch）取满足递推关系@eq:bap-three-term的首一正交多项式，构造对称三对角矩阵$J_n$，其对角元素为$\alpha_0, \dots, \alpha_{n - 1}$，非对角元素为$\sqrt{\beta_1}, \dots, \sqrt{\beta_{n - 1}}$。高斯节点就是它的特征值。每个权重等于$\mu_0 \, v_1^{2}$，其中$v_1$是单位特征向量的第一个分量，$\mu_0$是权函数的积分。对于勒让德多项式，$\alpha_k = 0$，且$\beta_k = k^{2}/(4k^{2} - 1)$：

```go file=examples/C1/eigen/eigen.go region=golub-welsch
for k := 1; k < n; k++ {
    b := float64(k) / math.Sqrt(4*float64(k*k)-1) // sqrt(beta_k) for the Legendre polynomials
    J[k-1][k], J[k][k-1] = b, b
}
lam, V, _ := JacobiEig(J, 1e-15)
for j := range lam {
    x[j] = lam[j]                // the nodes are the eigenvalues
    w[j] = 2 * V[0][j] * V[0][j] // the integral of the weight 1 over [-1, 1] is 2
}
```

$J_n$的斯图姆序列说明了这种联系。通过@eq:evc-sturm与$a_i = \alpha_{i - 1}$及$b_i^{2} = \beta_i$，行列式为$q_i(x) = (-1)^{i} p_i(x)$，这又是递推关系@eq:bap-three-term。因此，$J_n$的主块的特征多项式是正交多项式，且$p_{n - 1}$与$p_n$的零点由@cor:man-interlacing交错。斯图姆计数$\nu(x)$是$p_n$在$x$以下的零点个数。@fig:evc-gauss-nodes展示了由此计算出的节点。

::: figure fig:evc-gauss-nodes {fig=c1-evc-gauss-nodes width=0.8}
$n = 2, \dots, 12$的高斯-勒让德节点，每行对应一个$n$，用雅可比方法把$J_n$的特征值求出来。点的大小随权重增大。相邻两行的节点互相交错，并且向$\pm 1$聚拢。
:::

由于$J_n$是对称的，特征值的条件很好。Golub和Welsch对三对角矩阵$J_n$使用QR算法，用$O(n^{2})$次浮点运算求出所有节点。他们只更新特征向量矩阵的第一行，这样再用$O(n^{2})$次运算就能得到权重[@golub1969]。

::: check chk:evc-uses
1. 写出$x^{2} - 3x + 2$的伴随矩阵，并验证$(1, 2)$是左特征向量。
2. 为什么当$C + E$的$\lVert E \rVert$很小时，$p$的系数不一定立刻只发生很小的变化？
3. 勒让德公式在$n = 2$时的雅可比矩阵是$\begin{pmatrix} 0 & b \\ b & 0 \end{pmatrix}$，其中$b = 1/\sqrt{3}$。求出节点和权重。
:::
