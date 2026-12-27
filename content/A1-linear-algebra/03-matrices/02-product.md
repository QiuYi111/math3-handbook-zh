---
title: 乘积
---

先做一个平面的映射，再做另一个。结果仍然是一个保持和与倍数的映射，因此由@rem:every-linear-map可知它有一个矩阵。本节求这个矩阵。我们称它为这两个矩阵的乘积，乘积的全部规则都来自这个想法。

## 乘积作为复合函数

设$B$为一个$n \times p$矩阵，$A$为一个$m \times n$矩阵。$B$的映射把$\mathbb{R}^p$送到$\mathbb{R}^n$，$A$的映射把$\mathbb{R}^n$送到$\mathbb{R}^m$。所以可以先做$B$，再做$A$：$\mathbf{x} \mapsto A(B\mathbf{x})$。由@eq:columns-images可知，这个映射的矩阵的第$j$列是$\mathbf{e}_j$的像，即$A(B\mathbf{e}_j) = A\mathbf{b}_j$。

::: definition def:matrix-product (矩阵乘积)
设$A$为一个$m \times n$矩阵，$B$为一个$n \times p$矩阵，各列为$\mathbf{b}_1, \dots, \mathbf{b}_p$。**矩阵乘积**$AB$是以$A\mathbf{b}_1, \dots, A\mathbf{b}_p$为各列的$m \times p$矩阵：
$$ AB = \begin{bmatrix} A\mathbf{b}_1 & A\mathbf{b}_2 & \cdots & A\mathbf{b}_p \end{bmatrix}. $$
当$A$的列数等于$B$的行数时，乘积才有定义。
:::

::: theorem thm:product-composition (乘积就是复合映射。)
设$A$为一个$m \times n$矩阵，$B$为一个$n \times p$矩阵。对$\mathbb{R}^p$中的每个$\mathbf{x}$，
$$ (AB)\mathbf{x} = A(B\mathbf{x}). $$
所以$AB$的映射是$B$的映射后再接$A$的映射。
:::

::: proof
写$\mathbf{x} = x_1\mathbf{e}_1 + \dots + x_p\mathbf{e}_p$。则$B\mathbf{x} = x_1\mathbf{b}_1 + \dots + x_p\mathbf{b}_p$。由@prop:mulvec-linear可知，$A$的映射保持和与倍数，所以
$$ A(B\mathbf{x}) = x_1 A\mathbf{b}_1 + \dots + x_p A\mathbf{b}_p . $$
右边是$AB$的列向量以权重$x_1, \dots, x_p$进行线性组合，结果为$(AB)\mathbf{x}$。
:::

::: lean thm:product-composition
:::

从右至左读$AB$：$B$先行动。这种顺序与$f(g(x))$相同，其中$g$先行动。

## 计算乘积的四种方法

定义按列计算乘积。还有三种其他方法，源于相同数字的不同顺序，每种都有其用途。设$A$为$m \times n$，且$B$为$n \times p$。

1. *按元素。* $AB$中第$i$行、第$j$列的元素是$A$的第$i$行与$B$的第$j$列的乘积：
$$ (AB)_{ij} = a_{i1}b_{1j} + a_{i2}b_{2j} + \dots + a_{in}b_{nj} = \sum_{k=1}^{n} a_{ik} b_{kj} . $$ {#eq:product-entry}
这是$B$的第$j$列与$A$的第$i$行的点积。
2. *按列。* $AB$的第$j$列是$A\mathbf{b}_j$，即以$\mathbf{b}_j$的元素为权重对$A$的各列作组合。这正是定义。
3. *按行。* $AB$的第$i$行是$A$的第$i$行乘以$B$，即以$A$第$i$行的元素为权重对$B$的各行作组合。
4. *列与行的乘积之和。* $AB$是关于$k$的求和，每一项是$A$的第$k$列与$B$的第$k$行的乘积。每一项都是一个$m \times p$矩阵，其元素为$a_{ik}b_{kj}$，称为[外积]{.idx}。

四种方法在第$(i, j)$个位置都得到同一个和$\sum_k a_{ik}b_{kj}$，所以它们一致。用元素公式来看，第$A\mathbf{b}_j$列的第$i$个元素等于$a_{i1}b_{1j} + \dots + a_{in}b_{nj}$，即@eq:product-entry。

::: example ex:product-four-ways (一个乘积，四种算法)
设
$$ A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}, \qquad B = \begin{bmatrix} 2 & 0 \\ 1 & 3 \end{bmatrix}. $$
按元素计算，$(AB)_{11} = 1 \cdot 2 + 2 \cdot 1 = 4$、$(AB)_{12} = 1 \cdot 0 + 2 \cdot 3 = 6$、$(AB)_{21} = 3 \cdot 2 + 4 \cdot 1 = 10$和$(AB)_{22} = 3 \cdot 0 + 4 \cdot 3 = 12$。按列来看，第一列是$2(1, 3) + 1(2, 4) = (4, 10)$。按行来看，第一行是$1 \cdot (2, 0) + 2 \cdot (1, 3) = (4, 6)$。按外积来看，
$$ AB = \begin{bmatrix} 1 \\ 3 \end{bmatrix} \begin{bmatrix} 2 & 0 \end{bmatrix} + \begin{bmatrix} 2 \\ 4 \end{bmatrix} \begin{bmatrix} 1 & 3 \end{bmatrix} = \begin{bmatrix} 2 & 0 \\ 6 & 0 \end{bmatrix} + \begin{bmatrix} 2 & 6 \\ 4 & 12 \end{bmatrix} = \begin{bmatrix} 4 & 6 \\ 10 & 12 \end{bmatrix}. $$
:::

@fig:product-four-ways给四种方法各自用到的数字上了色。

::: figure fig:product-four-ways {fig=a1-product-four-ways width=1.0}
@ex:product-four-ways的乘积的四种看法。$A$和$B$中上色的格子，就是构成$AB$中上色格子的数字。(a) 一个元素等于一行乘一列。(b) 一列等于$A$乘$B$的一列。(c) 一行等于$A$的一行乘$B$。(d) 乘积是两个外积之和。
:::

## 顺序重要

在同一个例子中，
$$ BA = \begin{bmatrix} 2 & 0 \\ 1 & 3 \end{bmatrix} \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix} = \begin{bmatrix} 2 & 4 \\ 10 & 14 \end{bmatrix} \neq AB . $$
所以矩阵乘积不满足交换律。图示说明了原因。先旋转再剪切，房子到达的位置与先剪切再旋转到达的位置不同。

::: example ex:composition-order (旋转与剪切)
设$S = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$为剪切，$R = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$为旋转$90^\circ$的矩阵。先旋转再剪切是
$$ SR = \begin{bmatrix} 1 & -1 \\ 1 & 0 \end{bmatrix}, \qquad \text{and} \qquad RS = \begin{bmatrix} 0 & -1 \\ 1 & 1 \end{bmatrix} $$
是先剪切再旋转。跟着$\mathbf{e}_1$走：旋转把它变成$\mathbf{e}_2$，剪切把$\mathbf{e}_2$移到$(1, 1)$。按另一种顺序，剪切保持$\mathbf{e}_1$不变，旋转把它变成$(0, 1)$。
:::

@fig:composition在一所房子的图片上画出了两种顺序。

::: figure fig:composition {fig=a1-composition width=1.0}
用相同的两个映射按两种顺序作用在一座房子上。第一行：(a) 房子，(b) 旋转$R$之后，(c) 再经过剪切$S$，得到$SR$。第二行：(d) 房子，(e) 作用$S$之后，(f) 再作用$R$，得到$RS$。最终的图不同，因此$SR \neq RS$。
:::

有些矩阵可交换。每个矩阵都与自身、零矩阵以及下面的单位矩阵可交换。平面上的两个旋转可交换，因为无论先后，合起来都是转过两角之和。@exr:commuting问的是：哪些矩阵与给定的矩阵可交换。

## 单位矩阵与乘法的运算律

::: definition def:identity-matrix (单位矩阵)
$n \times n$的**单位矩阵**$I$，记作$I_n$，对角线上是 1，其余位置都是 0。它的各列是$\mathbf{e}_1, \dots, \mathbf{e}_n$，所以对$\mathbb{R}^n$中的每个$\mathbf{x}$，都有$I\mathbf{x} = \mathbf{x}$。
:::

::: proposition prop:product-rules (乘法的运算律)
设$A$、$B$、$C$是矩阵，$c$是一个数。当两边的尺寸都允许相乘时，

1. $(AB)C = A(BC)$;
2. $A(B + C) = AB + AC$ 和 $(A + B)C = AC + BC$；
3. $c(AB) = (cA)B = A(cB)$;
4. 对$m \times n$矩阵$A$，有$I_m A = A = A I_n$。
:::

::: proof
对于规则1，两边都是对应于映射$\mathbf{x} \mapsto A(B(C\mathbf{x}))$的矩阵，这是由@thm:product-composition应用两次得到的。矩阵由它的映射决定，因为它的各列是$\mathbf{e}_1, \dots, \mathbf{e}_n$的像。所以两边相等。规则2和3由@eq:product-entry推出，因为$\sum_k a_{ik}(b_{kj} + c_{kj}) = \sum_k a_{ik}b_{kj} + \sum_k a_{ik}c_{kj}$，其余规则同理。对于规则4，$IA$的第$j$列是$I\mathbf{a}_j = \mathbf{a}_j$，$AI$的第$j$列是$A\mathbf{e}_j = \mathbf{a}_j$。
:::

规则1让我们可以把$ABC$不加括号地写出来，并可以定义方阵的幂：$A^2 = AA$、$A^3 = AAA$、$A^0 = I$。旋转$R$角为$90^\circ$时，有$R^2 = -I$，即半圈；还有$R^4 = I$，即一整圈。

::: pitfall pit:cancel
由$AB = AC$不能推出$B = C$，由$AB = 0$也不能推出$A = 0$或$B = 0$。例如，$A = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$满足$A^2 = 0$，但$A \neq 0$。$A$对应的映射把$\mathbf{e}_2$送到$\mathbf{e}_1$，把$\mathbf{e}_1$送到$\mathbf{0}$，所以走两步，一切都被送到$\mathbf{0}$。只有当$A$有逆矩阵时才能消去，这是@sec:inverses的内容。
:::

::: pitfall pit:entrywise
乘积并不是对应元素逐个相乘。元素为$a_{ij}b_{ij}$的矩阵有专门的名称，叫哈达玛积，它不是复合的矩阵。
:::

## 计算乘积

元素公式@eq:product-entry是带有三个下标$i$、$j$、$k$的教科书式循环。乘积的$mp$个元素，每个需要$n$次乘法和$n - 1$次加法，所以乘积大约需要$2mnp$次运算；两个$n \times n$矩阵相乘需要$2n^3$次。

::: algorithm alg:matrix-product (矩阵乘积)
1. 把$C$设为$m \times p$零矩阵
2. 对于$i = 1, 2, \dots, m$
3. | 对$k = 1, 2, \dots, n$
4. | | 把$B$的第$k$行的$a_{ik}$倍加到$C$的第$i$行
5. 返回 $C$
:::

算法中的循环把$k$放在中间。内层循环沿$B$的一行和$C$的一行走，这两行在内存中相邻。这是乘积的按行计算方式，在计算机上比元素公式的顺序$i$、$j$、$k$更快。这段程序是本书的 Go 代码。

```go file=examples/A1/mat/mul.go region=ijk
// Mul returns the product ab of an m by n matrix a and an n by p
// matrix b. The loop order i, k, j reads b and c row by row.
func Mul(a, b Matrix) (Matrix, error) {
    m, n, p := len(a), len(b), cols(b)
    if cols(a) != n {
        return nil, ErrShape
    }
    c := Zero(m, p)
    for i := 0; i < m; i++ {
        ci := c[i]
        for k := 0; k < n; k++ {
            aik := a[i][k]
            bk := b[k]
            for j := 0; j < p; j++ {
                ci[j] += aik * bk[j]
            }
        }
    }
    return c, nil
}
```

对于大型矩阵，其成本不仅体现在运算上。处理器附近有一小块内存，称为缓存。当$B$无法放入缓存时，每次遍历$B$都需要从主存中重新获取。@sec:blocks将矩阵划分为适合缓存的块，并测量其带来的收益。

::: check chk:product
1. 计算$AB$和$BA$，其中$A = \begin{bmatrix} 1 & 1 \\ 0 & 2 \end{bmatrix}$，$B = \begin{bmatrix} 3 & 0 \\ 1 & 1 \end{bmatrix}$。
2. 如果$A$是$2 \times 3$矩阵，$B$是$3 \times 4$矩阵，$AB$和$BA$中哪个有定义？它是什么尺寸？
3. 证明，对@sec:matrices-as-maps中的旋转矩阵，有$R_\alpha R_\beta = R_{\alpha + \beta}$。
:::
