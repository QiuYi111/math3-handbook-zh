---
title: 块矩阵
---

画出通过矩阵的水平线和竖直线，便可将其分割成更小的矩阵，即矩阵块。实践中许多矩阵具有这样的结构，只有在这种视图下才能显现：一个大的零块、一个单位块，或相同块的重复。本节的规则是：只要切割线匹配，矩阵块便如同数字一样相乘。

## 分块乘法

将$A$的行分成大小为$m_1, \dots, m_r$的若干组，将其列分成大小为$n_1, \dots, n_s$的若干组。这样就得到一个块矩阵
$$ A = \begin{bmatrix} A_{11} & \cdots & A_{1s} \\ \vdots & & \vdots \\ A_{r1} & \cdots & A_{rs} \end{bmatrix}, $$
其中$A_{IK}$是第$I$行组、第$K$列组的$m_I \times n_K$块。$A$的列划分必须与$B$的行划分相配。

::: proposition prop:block-product (块乘法)
将$A$分成块$A_{IK}$，将$B$分成块$B_{KJ}$，使$A$的列组与$B$的行组大小相同。则$AB$是块矩阵，其块为
$$ (AB)_{IJ} = \sum_{K} A_{IK} B_{KJ} . $$
特别地，若横、竖各作两处划分，
$$ \begin{bmatrix} A_{11} & A_{12} \\ A_{21} & A_{22} \end{bmatrix} \begin{bmatrix} B_{11} & B_{12} \\ B_{21} & B_{22} \end{bmatrix} = \begin{bmatrix} A_{11}B_{11} + A_{12}B_{21} & A_{11}B_{12} + A_{12}B_{22} \\ A_{21}B_{11} + A_{22}B_{21} & A_{21}B_{12} + A_{22}B_{22} \end{bmatrix}. $$
:::

::: proof
取$AB$中第$i$行、第$j$列属于第$I$组、第$J$组的项$(i, j)$。由@eq:product-entry知其为$\sum_k a_{ik}b_{kj}$。将$k$的和按$A$的列组$K$拆分。对一组列组$K$的贡献是$A_{IK}$列的和，即$A_{IK}B_{KJ}$在$(i, j)$位置上的项。对$K$求和得到$\sum_K A_{IK}B_{KJ}$的项。
:::

::: lean prop:block-product
:::

@sec:product的四种方法都是特例。将$B$按列划分，而不划分$A$：这得到$AB = [\,A\mathbf{b}_1 \cdots A\mathbf{b}_p\,]$。将$A$按列划分，将$B$按行划分：这得到外积之和。@fig:block-structure展示了划分必须如何匹配。

::: figure fig:block-structure {fig=a1-block-structure width=0.95}
两个$2 \times 2$块矩阵的乘积，尺寸分别为$5 = 2 + 3$和$4 = 3 + 1$。块$A_{11}$和$B_{11}$以及乘积中由它们得到的块着色标出。（a）$A$的列的划分与$B$的行的划分一致。（b）块$(AB)_{11}$是$A_{11}B_{11} + A_{12}B_{21}$，是一个$2 \times 3$矩阵。
:::

## 分块三角方程组

形式为$\begin{bmatrix} A & B \\ 0 & D \end{bmatrix}$的块矩阵，其包含方阵$A$和$D$，称为块上三角矩阵。具有这种矩阵的系统可分解为两部分，如同上三角系统一样：
$$ \begin{bmatrix} A & B \\ 0 & D \end{bmatrix} \begin{bmatrix} \mathbf{x} \\ \mathbf{y} \end{bmatrix} = \begin{bmatrix} \mathbf{f} \\ \mathbf{g} \end{bmatrix} \iff D\mathbf{y} = \mathbf{g} \text{ and } A\mathbf{x} = \mathbf{f} - B\mathbf{y} . $$
先解第二块行，求出$\mathbf{y}$，再解第一块行，求出$\mathbf{x}$。这是块矩阵的回代法。

同样的思路可以求逆。如果$A$和$D$可逆，则
$$ \begin{bmatrix} A & B \\ 0 & D \end{bmatrix}^{-1} = \begin{bmatrix} A^{-1} & -A^{-1}BD^{-1} \\ 0 & D^{-1} \end{bmatrix}, $$ {#eq:block-triangular-inverse}
你通过@prop:block-product在@exr:block-triangular-inverse中进行验证。对于块对角矩阵，当$B = 0$时，其逆是块对角矩阵，其块为$A^{-1}$和$D^{-1}$。

::: example ex:block-inverse (分块三角矩阵的逆)
设$M = \begin{bmatrix} I & B \\ 0 & I \end{bmatrix}$，其中单位块的尺寸为$k$，且任意$k \times k$块为$B$。由@eq:block-triangular-inverse知，$M^{-1} = \begin{bmatrix} I & -B \\ 0 & I \end{bmatrix}$。这是$E_{12}(c)^{-1} = E_{12}(-c)$在@eq:elementary-inverses中的块形式。
:::

## 分块与速度

计算机不把矩阵看作表格。它把矩阵看作内存中一长串数字，并通过一个又小又快的存储器——[缓存]{.idx}——一小段一小段地读取内存。从缓存读取的耗时约为从主存读取的百分之一。@alg:matrix-product的乘法对$A$的每一行都要把$B$全部读一遍。当$B$大于缓存时，$A$的每一行都要从主存重新取一次$B$。

@prop:block-product给出了解决办法。将每个矩阵切成大小为$t$的方块，使三个方块能一起放进缓存。然后逐块相乘：每个块乘积$A_{IK}B_{KJ}$只用到缓存中的数据。运算还是同样的$2n^3$，只是顺序不同。Go 代码列出的就是这种分块乘法。

```go file=examples/A1/mat/mul.go region=blocked
// MulBlocked returns ab, computed tile by tile. A tile is a t by t
// block; three tiles, one of each matrix, fit in the cache together.
func MulBlocked(a, b Matrix, t int) (Matrix, error) {
    m, n, p := len(a), len(b), cols(b)
    if cols(a) != n || t < 1 {
        return nil, ErrShape
    }
    c := Zero(m, p)
    for i0 := 0; i0 < m; i0 += t {
        for k0 := 0; k0 < n; k0 += t {
            for j0 := 0; j0 < p; j0 += t {
                // C[I, J] += A[I, K] B[K, J] for the tiles I, K, J.
                for i := i0; i < min(i0+t, m); i++ {
                    ci := c[i]
                    for k := k0; k < min(k0+t, n); k++ {
                        aik := a[i][k]
                        bk := b[k]
                        for j := j0; j < min(j0+t, p); j++ {
                            ci[j] += aik * bk[j]
                        }
                    }
                }
            }
        }
    }
    return c, nil
}
```

@fig:blocked-speed比较了循环的测量速度。

::: figure fig:blocked-speed {fig=a1-blocked-speed width=0.8}
三个循环对两个$n \times n$矩阵乘法的测量速度，以每秒十亿次运算为单位，对比$n$。按元素遍历的循环按列读取$B$。它是最慢的，在$n = 1024$时速度仅约为其他循环的五分之一。按行遍历@alg:matrix-product的循环更快，最快可达四倍。带$t = 64$的分块循环从$n = 256$开始是最快的。每个数据点是书中Go基准测试在共享服务器上三次运行中的最佳结果，该服务器有8个核心。
:::

矩阵乘法的库函数，例如BLAS，更进一步。它们使用多种尺寸的分块，对应缓存的每一级，并采用一次作用于多个数值的指令。古尔布和范·洛恩在@golubvanloan2013第1.3节和第1.5节中描述了这些方法。

::: pitfall pit:block-order
块不满足交换律。在$(AB)_{IJ} = \sum_K A_{IK}B_{KJ}$中，$A$的块始终在左边。@eq:inverse-two的公式$\begin{bmatrix} a & b \\ c & d \end{bmatrix}^{-1}$没有写成块的形式、同时让因子的顺序自由变化的可能。
:::

::: check chk:blocks
1. 将$\begin{bmatrix} 1 & 2 & 0 \\ 3 & 4 & 0 \\ 0 & 0 & 5 \end{bmatrix}$分块为块对角矩阵，并利用这些块求其逆。
2. 如果$A$等于$5 \times 4$，$B$等于$4 \times 6$，且$A$的列被切分为$4 = 1 + 3$，那么$B$的行必须如何切割？
3. 按块计算 $\begin{bmatrix} I & B \\ 0 & I \end{bmatrix}^2$。
:::
