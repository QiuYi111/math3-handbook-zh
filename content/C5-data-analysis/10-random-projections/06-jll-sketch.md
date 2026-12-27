---
title: 画图并求解
---

行数远多于列数的最小二乘问题，可以换成一个更小的问题：把矩阵和响应向量同时乘以一个行数较少的随机矩阵。子空间嵌入保证得到的解接近最优。

## 方法及其保证

::: definition def:jll-sketch (画图并求解)
设$X$为一个秩为$p$的$n \times p$矩阵，设$y \in \mathbb{R}^n$，且设$\hat b$最小化$\lVert Xb - y \rVert$（@thm:normal-equations）。设$S$为一个具有$p \le m \le n$的随机$m \times n$矩阵。方法**sketch-and-solve**返回一个最小化$\tilde b$的解。
$$ \lVert S(Xb - y) \rVert = \lVert (SX) b - Sy \rVert , $$
一个有$m$行的最小二乘问题。矩阵$SX$和向量$Sy$就是这个问题的简图。
:::

::: lean def:jll-sketch
:::

::: theorem thm:jll-sketch (萨尔洛斯)
设$S$是$[X \ y]$列空间的$\varepsilon$-子空间嵌入。则$SX$的秩为$p$，所以$\tilde b$唯一，且
$$ \lVert X \tilde b - y \rVert^2 \le \frac{1 + \varepsilon}{1 - \varepsilon} \, \lVert X \hat b - y \rVert^2 . $$ {#eq:jll-sketch}
:::

::: proof
设$V$为$[X \ y]$的列空间，对每个$b$，残差$Xb - y = [X \ y] \begin{bmatrix} b \\ -1 \end{bmatrix}$属于$V$，对每个$c$，$Xc$亦然；若$SXc = 0$，则由@eq:jll-embedding可得$(1 - \varepsilon) \lVert Xc \rVert^2 \le \lVert SXc \rVert^2 = 0$，因此$Xc = 0$且$c = 0$，因为$X$的秩为$p$，所以$SX$的秩为$p$；现在
$$ (1 - \varepsilon) \lVert X \tilde b - y \rVert^2 \le \lVert S(X \tilde b - y) \rVert^2 \le \lVert S(X \hat b - y) \rVert^2 \le (1 + \varepsilon) \lVert X \hat b - y \rVert^2 . $$
第一步和最后一步用的是@eq:jll-embedding，中间一步成立是因为$\tilde b$使简化后的残差最小。
:::

::: lean thm:jll-sketch
:::

兰兰证明了这类界限 [@sarlos2006]。由 @thm:jll-subspace与 $d = p + 1$，可得一个高斯投影的方案
$$ m \ge \frac{24}{\varepsilon^2} \Big( (p + 1) \ln 9 + \ln \frac{2}{\delta} \Big) $$
行以至少$1 - \delta$的概率给出@eq:jll-sketch，无论$n$取何值。按范数计算，$\tilde b$的残差至多为最小残差的$\sqrt{(1 + \varepsilon)/(1 - \varepsilon)}$倍。

::: algorithm alg:jll-sketch-ls (草图最小二乘法)
1. 画一个$m \times n$的矩阵$S$，其元素为相互独立的随机符号
2. 计算 $SX$ 和 $Sy$
3. 用 QR 分解（@thm:least-squares-qr）求方程$(SX) b \approx Sy$的最小二乘解，$\tilde b \leftarrow$
4. 返回 $\tilde b$
:::

`SketchRatios`函数对`examples/C5/sketch/ls.go`绘制一个符号矩阵，使用其前$m$行作为列表中每个$m$的输入，并返回残差范数的比值。它省略了因子$1/\sqrt{m}$，该因子不会影响$\tilde b$。

## 两个问题

第一个问题是模拟的：$n = 5000$行、$p = 10$列的相互独立的服从标准正态分布的数。每行的响应是该行各元素之和，再加上标准正态噪声（种子为 13）。第二个问题是@sec:jll-subspace中的葡萄酒数据，矩阵为$[\mathbf{1} \ X]$，$p = 12$列，最小残差为$\lVert X \hat b - y \rVert = 25.815$。@fig:jll-sketch展示了每类各 20 个符号草图。

::: figure fig:jll-sketch {fig=c5-jll-sketch width=1}
用符号矩阵做草图最小二乘。每个点表示 20 个草图中某一个的比值$\lVert X \tilde b - y \rVert / \lVert X \hat b - y \rVert$，横轴为$m$（对数刻度）。折线连接中位数，即 20 个比值中的第 11 个。左图：模拟问题（种子为 14 的草图）。右图：葡萄酒数据（种子为 16 的草图）。
:::

在$m = 100$处，模拟问题的中位比值为 1.052，葡萄酒数据为 1.059，并且所有 20 个模拟比值都不超过 1.088。这些比值比定理所承诺的更接近 1，因为定理要求草图保留$V$中的每一个向量。

## 计算代价与预条件子

稠密符号草图需要$mnp$次加法，当$m > 2p$时，这比 QR 分解的$2np^2$次运算还多。所以，只有在能找到快速或稀疏的草图 [@ailon2009]，或者输入各行是流式到达时，草图才有优势。

设$S$是$X$的列空间的$\varepsilon$-子空间嵌入，并设$SX = QR$。那么$\lVert c \rVert^2 = \lVert SXR^{-1}c \rVert^2$落在$\lVert XR^{-1}c \rVert^2$的因子$1 \pm \varepsilon$之内。所以$R^{\mathsf T} R$是$X^{\mathsf T} X$的一个预条件子（@def:itm-preconditioner），并且$XR^{-1}$的条件数（@def:condition-number）至多为$\sqrt{(1 + \varepsilon)/(1 - \varepsilon)}$。于是共轭梯度法只需取决于$\varepsilon$和精度的步数就能达到精确的$\hat b$。

::: check chk:jll-sketch
1. 为什么每个残差$Xb - y$都落在$[X \ y]$的列空间中？
2. 为什么草图的因子$1/\sqrt{m}$不改变$\tilde b$？
3. 当$\varepsilon = 0.5$时，@eq:jll-sketch对残差范数之比给出了什么上界？
:::
