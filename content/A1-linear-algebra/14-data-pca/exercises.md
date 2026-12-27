---
title: 练习
---

::: exercise exr:pca-covariance-small {level=1}
取三个点$(1, 1)$、$(2, 3)$、$(3, 2)$。

1. 求均值、中心化后的数据 $X_c$ 和协方差矩阵 $S$。
2. 求主方向、各方向上的方差以及第一主方向的贡献比例。
3. 求得分 $\mathbf{z}_1$ 和 $\mathbf{z}_2$，并验证 $\mathbf{z}_1 \cdot \mathbf{z}_2 = 0$。
:::

::: exercise exr:pca-centring {level=1}
设 $X = \begin{bmatrix} 2 & 10 \\ 4 & 14 \\ 6 & 12 \\ 8 & 16 \end{bmatrix}$。

1. 求 $\mathbf{m}$ 和 $X_c$，并验证 $X_c$ 的列向量之和为 0。
2. 写出中心化矩阵 $I - \frac14\mathbf{1}\mathbf{1}^{\mathsf T}$，并验证它将 $X$ 映射到 $X_c$，并将 $X_c$ 映射到自身。
3. 求两个特征的方差以及协方差矩阵。
:::

::: exercise exr:pca-two-by-two {level=1}
求每个协方差矩阵的主方向、各方向上的方差以及第一方向的贡献比例。

1. $\begin{bmatrix} 4 & 0 \\ 0 & 9 \end{bmatrix}$
2. $\begin{bmatrix} 5 & 2 \\ 2 & 2 \end{bmatrix}$
3. $\begin{bmatrix} 2 & 0 \\ 0 & 2 \end{bmatrix}$
:::

::: exercise exr:pca-correlation {level=1}
1. 求五点@ex:pca-five-points的关联矩阵。
2. 求点$(1, 2)$、$(2, 4)$、$(3, 6)$之间的相关性，以及点$(1, 3)$、$(2, 2)$、$(3, 1)$之间的相关性。
3. 证明：把两个特征中的一个用毫米而不是厘米来度量时，这两个特征的相关性不变。
:::

::: exercise exr:pca-units {level=1}
把数据矩阵的第$j$个特征乘以数$c_j > 0$，对每个$j$都这样做，使新数据为$XD$，其中$D = \operatorname{diag}(c_1, \dots, c_d)$。

1. 证明新的协方差矩阵为 $DSD$。方差和协方差如何变化？
2. 把五个点的第一个坐标用毫米度量，第二个坐标仍用厘米，得到$D = \operatorname{diag}(10, 1)$。求新的$S$、它的第一主方向，以及该主方向所占的比例。
:::

::: exercise exr:pca-read-shares {level=1}
具有四个特征的数据集的协方差矩阵的特征值为$6$、$3$、$0.6$和$0.4$。

1. 求总方差以及各个方向的贡献比例。
2. 要保留90%的方差，需要保留多少个方向？保留95%呢？
3. 假设最后一个特征值是 0，而不是 $0.4$。这对数据说明了什么？
:::

::: exercise exr:pca-plane-cloud {level=2 compute=true}
取$\mathbb{R}^3$中的四个点$(5, 7, 5)$、$(1, 5, 9)$、$(1, -1, -3)$、$(-3, -3, 1)$。

1. 求平均值和$X_c$，并证明$X_c^{\mathsf T}X_c = \begin{bmatrix} 32 & 40 & 16 \\ 40 & 68 & 56 \\ 16 & 56 & 80 \end{bmatrix}$。
2. 证明$(2, -2, 1)$在$X_c$的零空间中。哪一平面包含这四个点？
3. 验证$(1, 2, 2)$和$(2, 1, -2)$是$X_c^{\mathsf T}X_c$的特征向量。给出主方向、方差和得分。
4. 在四个点上运行 Go 包中的函数`PCA`，并进行比较。
:::

::: exercise exr:pca-standardized {level=2}
两个特征的方差分别为100和1，协方差为6。

1. 求相关系数，以及标准化数据的协方差矩阵。
2. 分别求原始数据和标准化数据的第一主方向，以及该主方向所占的比例。
3. 如果第一个特征是质量（单位：克），第二个特征是长度（单位：米），你会报告哪个答案？如果两个特征都是长度（单位：厘米）呢？
:::

::: exercise exr:pca-scores-svd {level=2}
设$X_c = U\Sigma W^{\mathsf T}$为中心化数据的薄奇异值分解。

1. 证明得分向量$\mathbf{z}_1, \dots, \mathbf{z}_d$两两正交，即$\lVert \mathbf{z}_k \rVert = \sigma_k$；并证明每个$\mathbf{z}_k$的各个分量之和为 0。
2. 对@exr:pca-covariance-small中的三个点，求$\sigma_1$、$\sigma_2$、$\mathbf{u}_1$和$\mathbf{u}_2$。
:::

::: exercise exr:pca-two-points {level=2}
设数据为$\mathbb{R}^d$中的两个点$\mathbf{p} \ne \mathbf{q}$。

1. 求$X_c$，并证明$S = \frac12(\mathbf{p} - \mathbf{q})(\mathbf{p} - \mathbf{q})^{\mathsf T}$。
2. 求方差为正的那个主方向，以及这个方差。
3. @thm:best-subspace和@prop:pca-through-mean的最佳直线是什么？
:::

::: exercise exr:pca-best-line-small {level=2}
取四个点$(0, 0)$、$(1, 2)$、$(2, 1)$、$(3, 3)$。

1. 求PCA的最优直线及到该直线的平方距离之和。
2. 求$y$关于$x$的回归直线及垂直偏差平方和。
3. 求到主成分直线的垂直距离平方和，以及到回归直线的垂直距离平方和。
:::

::: exercise exr:pca-reconstruct {level=2}
对@ex:pca-five-points的五个点，只保留一个方向。

1. 将每个中心点替换为$z_{i1}\mathbf{w}_1$，加上平均值，列出五个新点。
2. 求旧点与新点之间平方距离之和，并与@eq:pca-best-sum比较。
3. 哪些旧点不会移动？为什么？
:::

::: exercise exr:pca-covariance-psd {level=3 lean=true}
设$X$为一个$N \times d$数据矩阵，其协方差矩阵为$S$。

1. 证明$S$是对称且半正定的。
2. 证明$S$可逆当且仅当$\operatorname{rank} X_c = d$，且$S$在$N \le d$时是奇异的。
3. 证明：$S\mathbf{w} = \mathbf{0}$当且仅当所有点位于仿射超平面$\{\mathbf{x} : \mathbf{w} \cdot (\mathbf{x} - \mathbf{m}) = 0\}$中，对于$\mathbf{w} \ne \mathbf{0}$。
:::

::: exercise exr:pca-trace {level=3 lean=true}
1. 证明总方差满足 $\operatorname{tr} S = \lVert X_c \rVert_F^2/(N - 1) = \lambda_1 + \dots + \lambda_d$。
2. 设$Q$为一个$d \times d$的正交矩阵。数据$XQ$的各行为$Q^{\mathsf T}\mathbf{x}_i$：即同样的点，换到新的正交坐标轴下表示。证明它的协方差矩阵为$Q^{\mathsf T}SQ$，总方差为$\operatorname{tr} S$。
:::

::: exercise exr:pca-regression-slopes {level=3}
设两个特征的协方差矩阵为$S = \begin{bmatrix} a & b \\ b & c \end{bmatrix}$，其为$b > 0$。

1. 证明主成分分析中最佳直线的斜率$\mu$满足$b\mu^2 + (a - c)\mu - b = 0$。
2. 证明$b/a \le \mu \le c/b$：该斜率介于$y$对$x$的回归直线的斜率，与同一平面内$x$对$y$的回归直线的斜率之间。
3. 什么时候这三条直线的斜率相等？
:::

::: exercise exr:pca-uncorrelated {level=3}
设$Q = [\mathbf{q}_1 \cdots \mathbf{q}_d]$为正交矩阵，且新特征$X_c\mathbf{q}_1, \dots, X_c\mathbf{q}_d$互不相关。

1. 证明每一个$\mathbf{q}_j$都是$S$的特征向量。
2. 若$S$的特征值互不相同，则$\mathbf{q}_j$（至多相差符号和次序）就是主方向。
3. 举一个例子：特征值相等，但不相关的特征所对应的坐标轴，与程序返回的坐标轴不同。
:::

::: exercise exr:pca-eigenfaces {level=4 compute=true source=turk1991}
Turk 和 Pentland 把主成分分析（PCA）用在人脸图片上。每张图片是一行$X$，每个像素对应一个特征，因此$d$比$N$大得多。

1. 设$\mathbf{u}$是$N \times N$矩阵$X_cX_c^{\mathsf T}$的单位特征向量，对应的特征值为$\mu > 0$。证明$\mathbf{w} = X_c^{\mathsf T}\mathbf{u}/\sqrt{\mu}$是$X_c^{\mathsf T}X_c$的单位特征向量，且特征值相同。当$d \gg N$时，为什么这条计算路线更省力？
2. 在 Go 中生成$N = 40$幅$32 \times 32$像素的图片：第$i$幅图片为$a_iF + b_iG + E_i$，其中$F$是一个明亮的圆盘，$G$是一条水平条带，$a_i$和$b_i$是随机数，$E_i$是少量随机噪声。运行`PCA`。有多少个方差特别突出？把$\mathbf{w}_1$和$\mathbf{w}_2$画成图片。
3. 阅读 Turk 和 Pentland 如何根据前几个方向上的得分来识别人脸，并用一段话描述这种方法。
:::

::: exercise exr:pca-history {level=4 source=pearson1901}
阅读 Pearson 的论文 [@pearson1901] 和 Hotelling 的论文 [@hotelling1933] 的前几节。

1. Pearson 利用椭球体的轴，在$\mathbb{R}^3$中找到了最佳直线和最佳平面。本章的哪个矩阵给出了这个椭球体？用@thm:best-subspace证明最佳平面垂直于$\mathbf{w}_3$。
2. Hotelling 寻找方差最大的变量组合。用@eq:pca-distance说明为什么这两个问题有相同的答案。
3. Hotelling 处理的是相关系数，Pearson 处理的是坐标本身。用@sec:iris说明这种区别在什么时候重要。
:::

## 讨论

- 借助这五个点和一幅图，向同伴解释：为什么方差最大的方向和离这些点最近的直线是同一个。然后让你的同伴解释：为什么回归直线是另一条直线。
- 取一个你知道的数据集，例如班级在几门学科中的成绩。在计算之前，猜测第一个主方向是什么。它的得分意味着什么？
- 讨论什么时候应该在做主成分分析之前先标准化，什么时候不应该。找一个例子，说明标准化会掩盖某些重要的信息。
- 一个小项目：收集十个人的身高和臂展，用 Go 运行`PCA`，并将所得的最佳直线与回归直线进行比较。你将使用哪条直线来根据身高预测臂展？
