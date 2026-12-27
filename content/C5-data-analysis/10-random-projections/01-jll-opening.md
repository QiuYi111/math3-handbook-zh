---
title: 一千个像素压缩到更少
---

第一章使用了64个计数，每个对应4×4像素块。本章使用位图本身：1797行，每行1024个像素，每个像素为0或1。对于两个位图$x$和$y$，平方距离$\lVert x - y \rVert^2$是它们在像素上不同的数量。在全部1613706对位图中，该值介于20到492之间。

第7章的k-means、第9章的相似性图以及第5章的最近邻分类都需要这些距离。每种方法都需要1024次乘法运算。若有一个保持距离的映射到$k$坐标，则每种方法的成本将变为$k$。

## 随机映射

::: definition def:jll-random-projection (随机投影)
设$k$和$d$为正整数，设$G$是一个$k \times d$矩阵，其$kd$个元素是相互独立的标准正态随机变量。线性映射$f : \mathbb{R}^d \to \mathbb{R}^k$（$f(x) = Gx/\sqrt{k}$）称为高斯**随机投影**。当$G$的元素是相互独立的符号，各以概率$\frac12$取$+1$或$-1$时，$f$称为符号投影。
:::

::: lean def:jll-random-projection
:::

这个名字沿用已久，但并不准确：$f$并不是 A1 意义下的投影。

@sec:jll-norm表明$Gx$的每个元素都服从均值为 0、方差为$\lVert x \rVert^2$的正态分布。所以$\operatorname{E} \lVert f(x) \rVert^2 = \lVert x \rVert^2$。由于$f(x) - f(y) = f(x - y)$，$f$平均而言保持每个平方距离不变。问题是一个比值、以及众多比值中最坏的那个，能偏离均值多远。

::: algorithm alg:jll-gaussian (高斯随机投影)
1. 画一个$k \times d$矩阵$G$，其元素为独立的标准正态分布随机变量。
2. 对于$i = 1, \dots, n$：$z_i \leftarrow G x_i / \sqrt{k}$
3. 返回 $z_1, \dots, z_n$
:::

第 2 行需要$nkd$次乘法，之后所有平方距离的总开销约为$n^2 k / 2$，而非$n^2 d / 2$。函数`Gaussian`用第 7 章的随机数生成器抽取$G$。函数`Project`省略了因子$1/\sqrt{k}$。

```go file=examples/C5/sketch/sketch.go region=jll-gaussian
// Gaussian returns a k by d matrix of independent standard normal numbers, drawn row by row.
func Gaussian(r *cluster.Rng, k, d int) [][]float64 {
    G := make([][]float64, k)
    for i := range G {
        G[i] = make([]float64, d)
        for j := range G[i] {
            G[i][j] = r.Normal()
        }
    }
    return G
}

// Project returns the rows of X G^T, the images G x of the points x without the factor 1/sqrt(k).
func Project(X, G [][]float64) [][]float64 {
    Z := make([][]float64, len(X))
    for i, x := range X {
        Z[i] = make([]float64, len(G))
        for r, g := range G {
            s := 0.0
            for j, v := range x {
                s += g[j] * v
            }
            Z[i][r] = s
        }
    }
    return Z
}
```

## 距离偏移了多少

对于点$x_1, \dots, x_n$和一个映射$f$，当$x_i \ne x_j$时，令$r_{ij}$为$\lVert f(x_i) - f(x_j) \rVert^2$与$\lVert x_i - x_j \rVert^2$之比。$f$的失真度是各数值$\lvert r_{ij} - 1 \rvert$中的最大值。失真度至多为$\varepsilon$意味着
$$ (1 - \varepsilon) \lVert x_i - x_j \rVert^2 \le \lVert f(x_i) - f(x_j) \rVert^2 \le (1 + \varepsilon) \lVert x_i - x_j \rVert^2 \quad \text{for all } i, j . $$ {#eq:jll-keep}

在@fig:jll-opening中，取$k = 10$，2000 个比值从 0.071 变化到 3.201。@fig:jll-distortion使用了全部 1613706 个点对和$k$的 40 个取值。

::: figure fig:jll-distortion {fig=c5-jll-distortion width=1}
全部 1613706 个位图对的失真度随$k$的变化，纵轴为对数刻度。各条线使用一个高斯矩阵（实线，种子 10）和一个符号矩阵（虚线和点线，种子 11）的前$k$行。虚线曲线是@thm:jll-lemma的$\varepsilon$，此时取$k$行。点线标出失真度 0.5，竖线标出$k = 360$。
:::

当$k = 10$时，高斯抽样失真度为 2.729。当$k = 360$时，所有比值都在 0.677 到 1.388 之间，所以失真度为 0.388，而符号矩阵给出 0.360。@sec:jll-lemma表明，360 行以正概率使失真度不超过 0.5。两次抽样都低于引理中的虚线曲线。

高斯抽样从$k = 310$起，符号抽样从$k = 230$起，使每个比值都保持在 0.5 到 1.5 之间。

## 主成分与随机映射

第 3 章给出另一种到$\mathbb{R}^k$的映射：即在前$k$个主方向上的得分（@def:eym-scores，@alg:eym-pca）。它先减去均值，再做正交投影，所以每个比值至多为 1。@fig:jll-pca-vs-random比较了这两种映射。

::: figure fig:jll-pca-vs-random {fig=c5-jll-pca-vs-random width=1}
全部位图对上的最小比值和最大比值随$k$的变化。实线使用前$k$个主方向上的得分，虚线使用@fig:jll-distortion的高斯矩阵的前$k$行。
:::

在$k = 40$处，主分量得分的比值介于0.112与0.888之间，前40个方向承载了0.748的方差。高斯映射的比值介于0.295与2.425之间。在$k = 360$处，主分量得分的比值介于0.673与0.982之间，而高斯映射的比值为0.677至1.388。因此，主成分更好地保持了位图的距离。

随机映射在数据到来之前就已抽取，因此新点使用同一个$G$。它在@sec:jll-lemma中的保证对任意维度中任意$n$个点的集合都成立。位图接近一个低维子空间；主成分能找到该子空间，而随机映射没有利用它。

::: check chk:jll-opening
1. 为什么$\lVert x - y \rVert^2$是位图$x$和$y$不同像素的个数？
2. 一个线性映射平均而言保持每个向量的平方长度。为什么它也平均而言保持每个平方距离？
3. 为什么每个主成分得分的比值至多为 1？为什么减去均值不会改变这些比值？
:::
