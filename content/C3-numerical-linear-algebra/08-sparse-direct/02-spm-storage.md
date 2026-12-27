---
title: 存储格式
---

一个稀疏程序只存储可能非零的项。这些项的位置集合$(i, j)$称为矩阵的**稀疏模式**，而$\operatorname{nnz}(A)$是它们的个数。存储的项仍可能保存值 0。

## 三种格式

坐标格式，或[三元组格式]{.idx}，用三个长度为$\operatorname{nnz}(A)$的数组`Row`、`Col`和`Val`存储，顺序任意。有限元程序把每个贡献作为一个新三元组加入，所以这种格式最容易构建。但它不能快速查找某一行或某一列。

::: definition def:spm-csr (压缩稀疏行格式)
设$A$为一个$n \times n$矩阵，行与列从0开始计数。$A$的**压缩稀疏行格式**由三个数组构成。`Val`按行存储数值，`Col[p]`记录`Val[p]`的列索引。`RowPtr`的长度为$n + 1$，其中`RowPtr[0]`$= 0$，第$i$行的元素是满足$\mathrm{RowPtr}[i] \le p < \mathrm{RowPtr}[i + 1]$的那些项。因此`RowPtr[n]`$= \operatorname{nnz}(A)$。每行中的列索引按递增顺序排列。
:::

简称CSR。@fig:spm-csr展示了一个5阶矩阵的数组。

::: figure fig:spm-csr {fig=c3-spm-csr width=0.95}
一个5阶矩阵，有13个非零元素，以及它的压缩稀疏行格式（下标从0开始）。数组`Col`和`Val`按行列出各元素。从`RowPtr`$= (0, 2, 4, 7, 11, 13)$出发的箭头指向每一行的第一个元素；最后一个指针是元素总数。
:::

例：在@fig:spm-csr中，第3行是$(1, 0, 2, 7, 3)$。它是数组中的第7到第10个元素：列0、2、3、4对应的值分别为1、2、7、3。

**压缩稀疏列格式**简称CSC，用`ColPtr`、`Row`和`Val`按列以同样的方式存储矩阵。它是$A^{\mathsf T}$的CSR形式。先统计每列的元素个数，程序就能在$O(n + \operatorname{nnz}(A))$次运算内实现两种格式的互转（@exr:spm-transpose）。稀疏Cholesky程序按列存储$A$的下三角部分和因子$L$。

## 与向量的乘积

矩阵向量乘积$y = Ax$是稀疏矩阵上最常见的运算。第9到13章的迭代方法对$A$不需要别的操作。

::: algorithm alg:spm-csr-matvec (用压缩稀疏行格式计算乘积 y = Ax)
1. 其中$i = 0, \dots, n - 1$
2. | $s \leftarrow 0$
3. | 其中$p = \mathrm{RowPtr}[i], \dots, \mathrm{RowPtr}[i + 1] - 1$
4. | | $s \leftarrow s + \mathrm{Val}[p] \cdot x[\mathrm{Col}[p]]$
5. | $y[i] \leftarrow s$
:::

```go file=examples/C3/sparse/sparse.go region=csr-matvec
for i := 0; i < A.N; i++ {
    s := 0.0
    for p := A.RowPtr[i]; p < A.RowPtr[i+1]; p++ {
        s += A.Val[p] * x[A.Col[p]]
    }
    y[i] = s
}
```

::: proposition prop:spm-csr-matvec (乘积的计算量)
@alg:spm-csr-matvec计算$y = Ax$。它把每个存储项读一次，需要$2 \operatorname{nnz}(A)$次浮点运算。压缩稀疏行格式需要$\operatorname{nnz}(A)$个数值、$\operatorname{nnz}(A)$个列索引和$n + 1$个指针。
:::

::: proof
的区间$\mathrm{RowPtr}[i] \le p < \mathrm{RowPtr}[i + 1]$把下标$0, \dots, \operatorname{nnz}(A) - 1$分成互不相交的几段，每段对应一行。所以内层循环对每一项只访问一次，在它所属的行上再加上$a_{ij} x_j$。该行其余元素为0，所以$s = (Ax)_i$。每访问一次需要一次乘法和一次加法。
:::

访问$x$需经由`Col`，因此每个浮点运算都需要从内存中获取一个值和一个索引。这使得每个浮点运算的速度远慢于稠密运算。

## 稀疏模式的图示

矩阵的**间谍图**在每个存储项的位置$(i, j)$处有一个点，行号$i$从顶部开始计。@fig:spm-opening是一个例子。它显示矩阵的结构，比如带状、分块或稠密行，但不显示数值。

最简单的结构是带状。若对称矩阵满足：当$\lvert i - j \rvert > \beta$时$a_{ij} = 0$，就称$\beta$为半带宽（@def:dls-band）。Cholesky分解保持带宽（@prop:dls-band-lu），因此因子只需$n(\beta + 1)$个数，约需$n \beta^{2}$次浮点运算。

例：$k \times k$网格中的五点矩阵按自然顺序排列时，有$\beta = k$，因为点$v$下方的邻点是$v + k$（@exr:spm-half-bandwidth）。带状Cholesky分解存储约$k^{3}$个数，约需$k^{4}$次浮点运算。但$A$的每一行中，带内的$2k + 1$个位置只有5个非零元素。本章其余部分讨论：带内哪些元素会被填充？其他排序为什么更好？

::: pitfall pit:spm-insert
不要逐个插入元素来构建稀疏矩阵。每次插入都需要移动所有后续元素，因此$\operatorname{nnz}(A)$次插入可能需要$O(\operatorname{nnz}(A)^{2})$次运算。先收集三元组，最后一次性转换。
:::

::: check chk:spm-storage
1. 写出对角矩阵 $\operatorname{diag}(1, 2, 3)$的CSR数组，从0开始计数。
2. 一个$10^{6}$阶矩阵的每行有7个非零元素。它的CSR格式占多少字节？每个数值和每个索引占8字节。
3. 你会用哪一种格式来找出第5列的所有条目？哪一种用来添加一个新的条目？
:::
