---
title: 线性映射的矩阵
---

每一矩阵都对应一个线性映射。本节则反过来：一旦在每个空间中选定一组基，任意有限维空间之间的线性映射都可以由一个矩阵表示。有了矩阵，关于这个映射的问题就转化为一个计算问题，而消元法可以解答它。

## $\mathbb{R}^n$到$\mathbb{R}^m$的映射

@rem:every-linear-map求得了一个从$\mathbb{R}^n$到$\mathbb{R}^m$的线性映射的矩阵。我们再次将这一事实表述为一个定理，并说明其唯一性。

::: theorem thm:matrix-of-map (每个从$\mathbb{R}^n$出发的线性映射都对应一个矩阵)
设$T \colon \mathbb{R}^n \to \mathbb{R}^m$为线性映射，设$A$为$m \times n$矩阵，其各列为$T\mathbf{e}_1, \dots, T\mathbf{e}_n$。则对每个$\mathbf{x}$∈$\mathbb{R}^n$，均有$T\mathbf{x} = A\mathbf{x}$，且$A$是唯一具有此性质的矩阵。
:::

::: proof
每个$\mathbf{x}$都等于$x_1\mathbf{e}_1 + \dots + x_n\mathbf{e}_n$，所以由@eq:linear-combination-map得$T\mathbf{x} = x_1\,T\mathbf{e}_1 + \dots + x_n\,T\mathbf{e}_n$。这是$A$各列的线性组合，组合系数为$x_j$，结果是$A\mathbf{x}$。如果对每个$\mathbf{x}$也成立$T\mathbf{x} = B\mathbf{x}$，那么$B$的第$j$列是$B\mathbf{e}_j = T\mathbf{e}_j$，它正是$A$的第$j$列。因此$B = A$。
:::

我们把$A$称为$T$的标准矩阵。如@fig:matrix-columns所示，它的列就是标准基向量的像。要求它，只需把$T$作用于$\mathbf{e}_1, \dots, \mathbf{e}_n$，再把结果写成矩阵的列。

::: figure fig:matrix-columns {fig=a1-matrix-columns width=0.95}
映射$T(x, y, z) = (x + 2y,\ -x + 3z)$从$\mathbb{R}^3$到$\mathbb{R}^2$的矩阵。(a) 定义域的标准基$\mathbf{e}_1$、$\mathbf{e}_2$、$\mathbf{e}_3$。(b) 它们在平面中的像$T\mathbf{e}_1 = (1, -1)$、$T\mathbf{e}_2 = (2, 0)$和$T\mathbf{e}_3 = (0, 3)$。(c) 这些像就是矩阵的各列。
:::

::: example ex:standard-matrix (标准矩阵)
1. 投影$(x, y, z) \mapsto (x, y, 0)$把$\mathbb{R}^3$映到平面$z = 0$上，它把$\mathbf{e}_1$、$\mathbf{e}_2$、$\mathbf{e}_3$分别映为$\mathbf{e}_1$、$\mathbf{e}_2$、$\mathbf{0}$，所以它的矩阵的各列是$(1, 0, 0)$、$(0, 1, 0)$、$(0, 0, 0)$。
2. 从$\mathbb{R}^n$到$\mathbb{R}$的映射$\mathbf{x} \mapsto \mathbf{a} \cdot \mathbf{x}$把$\mathbf{e}_j$映为$a_j$。它的矩阵是$1 \times n$矩阵$\begin{bmatrix} a_1 & \cdots & a_n \end{bmatrix}$，即行向量$\mathbf{a}^{\mathsf T}$。
3. 根据叉乘的运算规则，$\mathbb{R}^3$上的映射$\mathbf{x} \mapsto \mathbf{a} \times \mathbf{x}$是线性的。它把$\mathbf{e}_1$映到$(0, a_3, -a_2)$，把$\mathbf{e}_2$映到$(-a_3, 0, a_1)$，把$\mathbf{e}_3$映到$(a_2, -a_1, 0)$。所以它的矩阵是
$$ \begin{bmatrix} 0 & -a_3 & a_2 \\ a_3 & 0 & -a_1 \\ -a_2 & a_1 & 0 \end{bmatrix} . $$
:::

## 任意两个空间之间的映射

从$\mathcal{P}_3$到$\mathcal{P}_2$的线性映射不作用于数列。但@def:coordinates把每个向量变成一列数（它的坐标），从而也把每个线性映射变成矩阵。设$\mathcal{B} = (\mathbf{v}_1, \dots, \mathbf{v}_n)$是$V$的基，$\mathcal{C} = (\mathbf{w}_1, \dots, \mathbf{w}_m)$是$W$的基。

::: definition def:matrix-of-map (线性映射的矩阵)
设$T \colon V \to W$为线性映射。线性映射$T$在基$\mathcal{B}$和基$\mathcal{C}$下的**矩阵**是$m \times n$矩阵$[T]_{\mathcal{C}\mathcal{B}}$，它的第$j$列是$\mathbf{v}_j$的像的坐标向量$[T\mathbf{v}_j]_{\mathcal{C}}$。
:::

所以$[T]_{\mathcal{C}\mathcal{B}}$的$(i, j)$元是$T\mathbf{v}_j = a_{1j}\mathbf{w}_1 + \dots + a_{mj}\mathbf{w}_m$中$a_{ij}$的系数。目标空间的基写在前，定义域的基写在后，因此下一个公式中两个字母$\mathcal{B}$并排出现。对于$V$上的算子，基使用两次，$[T]_{\mathcal{B}}$记作$[T]_{\mathcal{B}\mathcal{B}}$。对于标准基下从$\mathbb{R}^n$到$\mathbb{R}^m$的映射，向量的坐标就是它的各个分量，而$[T]_{\mathcal{C}\mathcal{B}}$是@thm:matrix-of-map的标准矩阵。

::: proposition prop:matrix-coordinates (矩阵作用于坐标)
对于$V$中的每一个$\mathbf{v}$，
$$ [T\mathbf{v}]_{\mathcal{C}} = [T]_{\mathcal{C}\mathcal{B}}\,[\mathbf{v}]_{\mathcal{B}} . $$ {#eq:matrix-coordinates}
:::

::: proof
设$[\mathbf{v}]_{\mathcal{B}} = (c_1, \dots, c_n)$，因此$\mathbf{v} = \sum c_j\mathbf{v}_j$。由@eq:linear-combination-map得$T\mathbf{v} = \sum c_j\,T\mathbf{v}_j$。由@prop:coordinates-linear，坐标保持和与数乘，所以$[T\mathbf{v}]_{\mathcal{C}} = \sum c_j\,[T\mathbf{v}_j]_{\mathcal{C}}$。这是矩阵$[T]_{\mathcal{C}\mathcal{B}}$各列以系数$c_j$的线性组合，结果等于$[T]_{\mathcal{C}\mathcal{B}}\,[\mathbf{v}]_{\mathcal{B}}$。
:::

应用$T$时，现在可以先取坐标，再乘以矩阵，然后在基$\mathcal{C}$下读出结果。矩阵用$mn$个数就存储了整个映射。

::: example ex:derivative-matrix (导数的矩阵)
取$D \colon \mathcal{P}_3 \to \mathcal{P}_3$在基$\mathcal{B} = (1, x, x^2, x^3)$下的矩阵。基向量的像是$D1 = 0$、$Dx = 1$、$Dx^2 = 2x$和$Dx^3 = 3x^2$，坐标分别为$(0, 0, 0, 0)$、$(1, 0, 0, 0)$、$(0, 2, 0, 0)$和$(0, 0, 3, 0)$。所以
$$ [D]_{\mathcal{B}} = \begin{bmatrix} 0 & 1 & 0 & 0 \\ 0 & 0 & 2 & 0 \\ 0 & 0 & 0 & 3 \\ 0 & 0 & 0 & 0 \end{bmatrix} . $$
对于$p = 2 - x + 3x^2 + x^3$，乘积$[D]_{\mathcal{B}}(2, -1, 3, 1) = (-1, 6, 3, 0)$得到$p' = -1 + 6x + 3x^2$，如@fig:derivative-matrix所示。
:::

::: figure fig:derivative-matrix {fig=a1-derivative-matrix width=0.95}
导数作为矩阵。(a) 多项式$p = 2 - x + 3x^2 + x^3$及其导数$p' = -1 + 6x + 3x^2$。(b) 在坐标中做同样的步骤：矩阵$[D]_{\mathcal{B}}$把每个系数上移一位，并乘以它的幂次。
:::

矩阵$D$的秩为3，且有一列为零列，由此可看出其核为全体常数。矩阵依赖于基的选择。在@exr:shift-polynomial中，可以求出$D$在另一组基下的矩阵，在@sec:change-of-basis中可以看到矩阵如何变化。

## 合成是乘积

第三章定义矩阵乘积，使得$AB$是映射复合的矩阵。这个结论对任意基下的线性映射同样成立。

::: theorem thm:composition-matrix (矩阵的复合)
设$T \colon V \to W$和$S \colon W \to U$为线性映射，设$\mathcal{B}$、$\mathcal{C}$、$\mathcal{D}$分别为$V$、$W$、$U$的基。则
$$ [S \circ T]_{\mathcal{D}\mathcal{B}} = [S]_{\mathcal{D}\mathcal{C}}\,[T]_{\mathcal{C}\mathcal{B}} . $$ {#eq:composition-matrix}
:::

::: proof
左端的第$j$列是$[S(T\mathbf{v}_j)]_{\mathcal{D}}$。先对$S$、再对$T$应用@eq:matrix-coordinates，得到$[S]_{\mathcal{D}\mathcal{C}}\,[T\mathbf{v}_j]_{\mathcal{C}} = [S]_{\mathcal{D}\mathcal{C}}\,[T]_{\mathcal{C}\mathcal{B}}\,[\mathbf{v}_j]_{\mathcal{B}}$。由于$[\mathbf{v}_j]_{\mathcal{B}} = \mathbf{e}_j$，这就是右端乘积的第$j$列。
:::

中间的基要一致：$\mathcal{C}$既是$T$的目标基，又是$S$的定义域基。在@eq:composition-matrix中，两个字母$\mathcal{C}$在中间相接，正如$m \times n$乘$n \times p$的矩阵乘法中，内部维数$n$要一致。

::: example ex:derivative-integral (导数与积分)
取单项式基下的$J \colon \mathcal{P}_2 \to \mathcal{P}_3$和$D \colon \mathcal{P}_3 \to \mathcal{P}_2$。因为$J1 = x$、$Jx = x^2/2$和$Jx^2 = x^3/3$，
$$ [J] = \begin{bmatrix} 0 & 0 & 0 \\ 1 & 0 & 0 \\ 0 & \tfrac12 & 0 \\ 0 & 0 & \tfrac13 \end{bmatrix}, \qquad [D] = \begin{bmatrix} 0 & 1 & 0 & 0 \\ 0 & 0 & 2 & 0 \\ 0 & 0 & 0 & 3 \end{bmatrix} . $$
乘积$[D][J]$是$3 \times 3$单位矩阵，所以$DJ = I$在$\mathcal{P}_2$上成立。乘积$[J][D]$是$4 \times 4$矩阵，其对角线为$0, 1, 1, 1$，所以$JD$不是单位矩阵：它把$p$映为$p - p(0)$。这两个矩阵互为单侧逆，而@thm:one-sided-inverse表明，只有非方阵才可能有单侧逆。
:::

## 计算矩阵

对于在别的基下从$\mathbb{R}^n$到$\mathbb{R}^m$的映射，其坐标要由线性方程组求得。把基$\mathcal{C}$的各向量作为$m \times m$矩阵$C$的各列。由@eq:coordinates-inverse，坐标向量$\mathbf{y} = [T\mathbf{v}_j]_{\mathcal{C}}$满足方程$C\mathbf{y} = T\mathbf{v}_j$。全部$n$个方程组的系数矩阵都是$C$，所以一次消元就能一起解出它们。

::: algorithm alg:matrix-of-map (线性映射的矩阵)
1. 计算基$\mathcal{B}$的各个像$T\mathbf{v}_1, \dots, T\mathbf{v}_n$
2. 拼成$m \times (m + n)$矩阵$[\,C \mid T\mathbf{v}_1 \cdots T\mathbf{v}_n\,]$
3. 用高斯-若尔当消元法把它化为$[\,I \mid M\,]$
4. 若缺少主元，就停止：$C$的各列不构成一组基
5. 返回 $M = [T]_{\mathcal{C}\mathcal{B}}$
:::

第3步成立，是因为行变换不改变方程组的解。设$\mathbf{m}_j$是$M$的第$j$列。矩阵$[\,I \mid M\,]$的各行说明，$\mathbf{m}_j$是$I\mathbf{y} = \mathbf{m}_j$的解，因此它也是$C\mathbf{y} = T\mathbf{v}_j$的解。这正是@sec:inverses中求$C^{-1}$的方法，只是把$I$换成了各个像，它返回$M = C^{-1}\,[\,T\mathbf{v}_1 \cdots T\mathbf{v}_n\,]$。对于标准基，无需求解。在Go语言中，标准矩阵用对各个单位向量的循环来计算：

```go file=examples/A1/mat/ofmap.go region=standard
// MatrixOf returns the m by n matrix of a linear map t of R^n to R^m.
// Its column j is the image t(e_j) of the standard basis vector e_j.
func MatrixOf(t func(Vec) Vec, n, m int) (Matrix, error) {
    a := Zero(m, n)
    for j := 0; j < n; j++ {
        e := make(Vec, n)
        e[j] = 1
        col := t(e)
        if len(col) != m {
            return nil, ErrSize
        }
        for i := 0; i < m; i++ {
            a[i][j] = col[i]
        }
    }
    return a, nil
}
```

对于其他基，函数`MatrixIn`把基$\mathcal{C}$作为`c`的各列，把各个像作为`images`的各列。它用@sec:lu中的部分主元法执行步骤3中的消元：

```go file=examples/A1/mat/ofmap.go region=bases
// MatrixIn returns the matrix of a linear map in two bases. The columns of
// c are the basis C of the target R^m, and the columns of images are the
// images T b_1, ..., T b_n of the basis B. Column j of the result holds the
// coordinates of T b_j in C: it solves C y = T b_j. The function reduces
// [C | images] to [I | M] and returns M.
func MatrixIn(c, images Matrix) (Matrix, error) {
    m, n := len(c), cols(images)
    if cols(c) != m || len(images) != m {
        return nil, ErrShape
    }
    w := Zero(m, m+n) // the augmented matrix [C | images]
    for i := 0; i < m; i++ {
        copy(w[i], c[i])
        copy(w[i][m:], images[i])
    }
    for k := 0; k < m; k++ {
        p := k // the row with the largest entry in column k
        for i := k + 1; i < m; i++ {
            if math.Abs(w[i][k]) > math.Abs(w[p][k]) {
                p = i
            }
        }
        if math.Abs(w[p][k]) < 1e-12 {
            return nil, ErrBasis // no pivot: the columns of c are dependent
        }
        w[k], w[p] = w[p], w[k]
        pivot := w[k][k]
        for j := k; j < m+n; j++ {
            w[k][j] /= pivot
        }
        for i := 0; i < m; i++ {
            if i != k && w[i][k] != 0 {
                f := w[i][k]
                for j := k; j < m+n; j++ {
                    w[i][j] -= f * w[k][j]
                }
            }
        }
    }
    out := Zero(m, n)
    for i := 0; i < m; i++ {
        copy(out[i], w[i][m:])
    }
    return out, nil
}
```

::: example ex:matrix-in-bases (其他基底中的矩阵)
取映射$T(x, y, z) = (x + 2y,\ -x + 3z)$，$\mathbb{R}^3$的标准基@fig:matrix-columns，以及$\mathbb{R}^2$的基$\mathcal{C} = ((1, 1), (1, -1))$。各像为$(1, -1)$、$(2, 0)$和$(0, 3)$，一次消元就得
$$ \left[\begin{array}{cc|ccc} 1 & 1 & 1 & 2 & 0 \\ 1 & -1 & -1 & 0 & 3 \end{array}\right] \longrightarrow \left[\begin{array}{cc|ccc} 1 & 0 & 0 & 1 & \tfrac32 \\ 0 & 1 & 1 & 1 & -\tfrac32 \end{array}\right] . $$
所以 $[T]_{\mathcal{C}\mathcal{E}} = \begin{bmatrix} 0 & 1 & \tfrac32 \\ 1 & 1 & -\tfrac32 \end{bmatrix}$。作为测试， $T\mathbf{e}_3 = (0, 3) = \tfrac32(1, 1) - \tfrac32(1, -1)$。
:::

每一步3大约需要$m^2(m + n)$次运算，求逆时也是如此。Go代码中用容差$10^{-12}$做检验，把极小的主元当作零处理，这是浮点数运算中常用的做法。

::: pitfall pit:columns-are-coordinates
$[T]_{\mathcal{C}\mathcal{B}}$的各列是$T\mathbf{v}_j$在$\mathcal{C}$中的像的坐标，而不是像本身。只有当$\mathbb{R}^m$取标准基时，两者才相同。在@ex:matrix-in-bases中，像$T\mathbf{e}_1 = (1, -1)$表现为第$(0, 1)$列。
:::

::: pitfall pit:basis-order
基是一个列表，其顺序很重要。如果交换$\mathcal{B}$中的两个向量，矩阵的两列就会互换位置。如果交换$\mathcal{C}$中的两个向量，矩阵的两行就会互换位置。
:::

本书的 Lean 库按列$T\mathbf{e}_j$定义标准矩阵`matrixOf T`，并证明@thm:matrix-of-map。它还证明`matrixOf`与 Mathlib 中的`LinearMap.toMatrix'`一致。在两组基下的矩阵是`matrixIn`，它与 Mathlib 中的`LinearMap.toMatrix`一致。借助这些联系，@prop:matrix-coordinates和@thm:composition-matrix可由 Mathlib 中关于`toMatrix`的定理推出。

::: lean thm:matrix-of-map
:::

::: check chk:matrix-of-a-map
1. 求反射$(x, y) \mapsto (y, x)$及变换$(x, y, z) \mapsto (z, x)$的标准矩阵。
2. 求@ex:map-from-basis的$T(a + bx + cx^2) = (a + b,\ b + 2c)$在基$1, x, x^2$和$\mathbb{R}^2$的标准基下的矩阵。
3. 求矩阵$D \colon \mathcal{P}_2 \to \mathcal{P}_2$在基$1, x, x^2$下的表示，并用它求$D(4 - 2x + 5x^2)$。
:::
