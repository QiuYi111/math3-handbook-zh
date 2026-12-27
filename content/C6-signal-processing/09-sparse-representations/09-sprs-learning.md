---
title: 从数据中学习字典
---

如果我们有许多同一种类的信号，例如小块的图片，我们可以寻求一个适合它们的字典。

设$y_1, \dots, y_n \in \mathbb{R}^m$为数据，$Y$为包含这些列的$m \times n$矩阵。我们寻找一个$m \times N$矩阵$D$，其列单位化，以及一个$N \times n$矩阵$X$，其列具有$k$稀疏性，使得$DX$接近$Y$。这是**字典学习**：
$$ \text{minimize } \lVert Y - DX \rVert_F \quad \text{subject to} \quad \lVert d_j \rVert = 1 , \ \lVert x_i \rVert_0 \le k . $$ {#eq:sprs-learning}
这里$\lVert \cdot \rVert_F$是弗罗贝尼乌斯范数，即所有元素平方和的平方根。$X$的第$x_i$列是$y_i$的*编码*。$D$的列在此处不必张成$\mathbb{R}^m$。因此，当残差与所有列正交时，搜索也会停止。

对于固定的$D$，每个码都是一个向量$y_i$的稀疏近似。对于固定的$X$，最优的$D$解一个最小二乘问题。学习方法在两者之间交替进行。

1. 稀疏编码。在每个$y_i$上，对$k$步进行正交匹配追踪。仅当新码的误差小于旧码的误差时，才采用新码。
2. *字典更新。* 用使$\lVert Y - DX \rVert_F$在编码$X$下最小的矩阵替换$D$。如果$XX^{\mathsf T}$可逆，则它是
$$ D = Y X^{\mathsf T} (X X^{\mathsf T})^{-1} . $$ {#eq:sprs-update}
3. *缩放。* 将每一列$d_j \ne 0$除以它的范数，并把$X$的第$j$行乘以同一个数。如果$d_j = 0$，就把原来的列放回原处，并把$X$的第$j$行设为$0$。

第2步的公式来自正规方程。$Y - DX$的第$i$行只包含$D$的第$i$行，因此该问题分解为$m$个最小二乘问题，矩阵为$X^{\mathsf T}$。如果$XX^{\mathsf T}$不可逆，$D$的某些列就无法确定，例如没有被任何编码使用的列。程序保留这些列的旧值，并求解其余的列。

::: proposition prop:sprs-dictionary-learning (误差永远不会增大) {lean="none: the method of dictionary learning is an algorithm with sparse coding and a least squares update in each round, which the Lean files do not model"}
令$E_t = \lVert Y - DX \rVert_F$在方法的第$t$轮之后。则$E_1 \ge E_2 \ge \dots \ge 0$，因此序列$E_t$收敛。
:::

::: proof
误差的平方是$\sum_i \lVert y_i - D x_i \rVert^2$。第1步中，每一项保持不变或变小，因为除非新码更好，就保留旧码。第2步中，旧的$D$是候选之一，所以最小值不超过之前的误差。第3步中，乘积$DX = \sum_j d_j x^{(j)}$保持不变，其中$x^{(j)}$是$X$的第$j$行。所有步骤中，码都保持为$k$-稀疏。非负数的递减序列收敛。
:::

该命题并未说明极限是什么。误差可能停在最小值以上，结果取决于初值。此外，$D$从不唯一：交换列的顺序或改变符号，同时对$X$的行做相同变换，得到相同的乘积（@exr:sprs-symmetry）。

::: algorithm alg:sprs-dictionary-learning (字典学习)
码是`x[i]`中的条目，而`errs`在每轮之后收集错误。函数`leastSquares`解决第二步的正规方程。

```go file=examples/C6/sparse/learning.go region=learn
x = make([][]complex128, len(y))
for i := range x {
    x[i] = make([]complex128, len(d))
}
for range rounds {
    for i := range y { // sparse coding: a new code must be better than the old
        if z := Pursuit(d, y[i], k, 1e-9); Misfit(d, [][]complex128{z}, y[i:i+1]) < Misfit(d, x[i:i+1], y[i:i+1]) {
            x[i] = z
        }
    }
    for j, col := range leastSquares(x, y, d) { // the columns for fixed codes
        n := complex(Norm(col), 0) // unit columns, with the same product DX
        for i := range x {
            x[i][j] *= n
        }
        if real(n) > 1e-9 {
            for l := range col {
                d[j][l] = col[l] / n
            }
        }
    }
    errs = append(errs, Misfit(d, x, y))
}
return x, errs
```
:::

::: example ex:sprs-bars (学习条形图)
数据是$200$张$4 \times 4$点的图片，因此$m = 16$。每张图片是$2$个$8$条带之和，即$4$行和$4$列，各条带带有随机符号和介于$1$与$2$之间的权重。该方法得到图片$N = 8$和$k = 2$，但得不到条带。

它从第一组$8$张图片开始，缩放到范数$1$。第一轮后，误差是$Y$的范数的$0.512$倍。经过$4$轮后为$0.044$，经过$9$轮后低于$0.001$。学到的$8$列就是那$8$个条带，只在顺序和符号上可能不同。

从另一个起点出发，图片$17$到$24$，误差停在$0.271$。六列接近条带，另外两列是条带的混合（@fig:sprs-learning）。
:::

::: figure fig:sprs-learning {fig=c6-sprs-learning width=0.95}
左图：来自第一次起点（上）和第二次起点（下）的$8$个学到的列，看作$4 \times 4$点的图片。右图：每轮后的误差$\lVert Y - DX \rVert_F$除以$\lVert Y \rVert_F$，第一次起点用实线，第二次起点用虚线。
:::

实际上，人们会保留多次起点中的最好结果。采用更新@eq:sprs-update的方法称为最优方向法[@engan1999]。K-SVD方法通过奇异值分解[@aharonelad2006]每次更新一列，并同时更新它对应的一行系数。这种更新也不会增大误差。

这里误差可以达到$0$，因为条带的相干性是$\frac14$。由于$2 < \frac12(1 + 4)$，一旦$D$包含这些条带，编码步骤就能找到精确的码。这是@thm:sprs-pursuit应用于条带张成的空间。

::: check chk:sprs-learning
1. 为什么在@eq:sprs-learning中要求各列是单位向量？
2. 如果$N = n$和$k = 1$，最好的$D$和$X$是什么？
3. 如果总是采用新代码，方法中的哪一步可能会增加误差？
:::
