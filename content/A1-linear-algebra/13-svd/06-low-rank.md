---
title: 最佳低秩近似
---

@sec:reading-the-svd的部分和$A_k$保留了$A$中最大的$k$块（奇异值）。本节的定理说明，没有秩为$k$的其他矩阵比它更接近$A$。这就是 SVD 用于压缩数据的原因：它给出给定大小的最佳概括。

::: theorem thm:eckart-young (埃克特与杨)
设$A$具有简化奇异值分解@eq:svd-reduced，对于$k < r$，令$A_k = \sigma_1\mathbf{u}_1\mathbf{v}_1^{\mathsf T} + \dots + \sigma_k\mathbf{u}_k\mathbf{v}_k^{\mathsf T}$。对任意同尺寸矩阵$B$，满足$\operatorname{rank} B \le k$，
$$ \lVert A - B \rVert \ge \lVert A - A_k \rVert = \sigma_{k+1} \qquad\text{and}\qquad \lVert A - B \rVert_F \ge \lVert A - A_k \rVert_F = \sqrt{\sigma_{k+1}^2 + \dots + \sigma_r^2} . $$ {#eq:eckart-young}
:::

::: lean thm:eckart-young
:::

两个等式先出现。差值$A - A_k = \sigma_{k+1}\mathbf{u}_{k+1}\mathbf{v}_{k+1}^{\mathsf T} + \dots + \sigma_r\mathbf{u}_r\mathbf{v}_r^{\mathsf T}$本身具有简化后的SVD形式，其奇异值为$\sigma_{k+1}, \dots, \sigma_r$。因此@thm:norm-sigma给出了两种范数。主要工作在于两个不等式之中。

::: proof
谱范数。设$B$的秩至多为$k$。由@thm:rank-nullity知其零空间维数至少为$n - k$。向量组$\mathbf{v}_1, \dots, \mathbf{v}_{k+1}$的张成空间$S$的维数为$k + 1$。这两个维数之和大于$n$，因此$N(B)$与$S$存在一个公共单位向量$\mathbf{x}$。将$\mathbf{x} = c_1\mathbf{v}_1 + \dots + c_{k+1}\mathbf{v}_{k+1}$表示为$c_1^2 + \dots + c_{k+1}^2 = 1$。则$B\mathbf{x} = \mathbf{0}$，且向量$\sigma_i c_i \mathbf{u}_i$互相正交，所以
$$ \lVert (A - B)\mathbf{x} \rVert^2 = \lVert A\mathbf{x} \rVert^2 = \sigma_1^2c_1^2 + \dots + \sigma_{k+1}^2c_{k+1}^2 \ge \sigma_{k+1}^2(c_1^2 + \dots + c_{k+1}^2) = \sigma_{k+1}^2 . $$
所以 $\lVert A - B \rVert \ge \sigma_{k+1}$。如果我们将 $\sigma_i = 0$ 代入 $i > r$，该论证对每一个 $k$ 都成立。

*弗罗贝尼乌斯范数。* 我们下面使用以下引理，结合$X = A - B$、$Y = B$和$j = k + 1$。由于$\operatorname{rank} B \le k$、$\sigma_{k+1}(B) = 0$，以及引理可得$\sigma_{i+k}(A) \le \sigma_i(A - B)$对每个$i$成立。将平方相加，
$$ \lVert A - B \rVert_F^2 = \sum_{i \ge 1} \sigma_i(A - B)^2 \ge \sum_{i \ge 1} \sigma_{i+k}(A)^2 = \sigma_{k+1}^2 + \dots + \sigma_r^2 . $$
:::

这个引理归功于韦伊。这里 $\sigma_i(X)$ 是 $X$ 的奇异值个数 $i$，且当 $i$ 大于奇异值的个数时 $\sigma_i(X) = 0$。

::: lemma lem:weyl-singular (韦伊不等式)
对于大小相同的矩阵$X$和$Y$以及所有$i, j \ge 1$，
$$ \sigma_{i+j-1}(X + Y) \le \sigma_i(X) + \sigma_j(Y) . $$
:::

::: proof
设$X_{i-1}$和$Y_{j-1}$分别是$X$和$Y$的 SVD 部分和，分别取$i - 1$和$j - 1$项。它们的秩至多为$i + j - 2$。对$X + Y$取$k = i + j - 2$，应用@thm:eckart-young的谱部分，再利用三角不等式，可得
$$ \sigma_{i+j-1}(X + Y) \le \lVert (X + Y) - (X_{i-1} + Y_{j-1}) \rVert \le \lVert X - X_{i-1} \rVert + \lVert Y - Y_{j-1} \rVert = \sigma_i(X) + \sigma_j(Y) . $$
:::

以运行示例和$k = 1$为例，误差矩阵是@sec:reading-the-svd的第二部分$\begin{bmatrix} 1.5 & -1.5 \\ -0.5 & 0.5 \end{bmatrix}$。它秩为一，因此其两个范数均为$\sigma_2 = \sqrt5$。在任一范数下，没有秩为一的矩阵比$\sqrt5$更接近$A$。

相对误差$\sigma_{k+1}/\sigma_1$和$\lVert A - A_k \rVert_F/\lVert A \rVert_F$说明近似漏掉了$A$的多少。@fig:eckart-young-error画出了下节$128 \times 128$图像的这两个误差。误差先降得快，后降得慢。两条曲线都在$k = 66$处降到零，也就是图像的秩。

::: figure fig:eckart-young-error {fig=a1-eckart-young-error width=0.7}
兰兰对@sec:image-compression的$128 \times 128$幅图的最佳秩-$k$近似，在谱范数（$\sigma_{k+1}/\sigma_1$）和弗罗贝尼乌斯范数下，相对于$k$的相对误差。标记点位于$k = 1, 5, 20, 50$，即@fig:compression-ranks的秩。
:::

::: pitfall pit:low-rank-entries
秩为$k$的最佳近似在两种范数下都最优。它不一定符合数据的取值范围。下一节的图像灰度从35到250，但它的近似$A_{20}$中有元素达到282.5，超过了图像文件能存的最大值255。把$A_k$写成图像的程序必须把元素截到0到255之间。
:::

该定理由施密特于1907年在一篇关于积分方程的论文中[@schmidt1907]对弗罗贝尼乌斯范数进行了证明，并于1936年被埃克特和杨在心理测验分析中重新发现[@eckart1936]。米尔斯于1960年将其推广到所有在正交矩阵作用下不变的范数；斯图尔特讲述了这一故事[@stewart1993]。

::: check chk:svd-low-rank
1. 一个矩阵的奇异值为 10、3、1、0.5。其最佳秩-2近似在两种范数下的误差是多少？
2. 为何秩为1的矩阵不可能在谱范数下比$\operatorname{diag}(5, 5)$更接近$5$？最优解是否唯一？
3. 如果保留$\mathbf{u}_i$、$\sigma_i$和$\mathbf{v}_i$，秩为$k$的$m \times n$矩阵的近似要存储多少个数？
:::
