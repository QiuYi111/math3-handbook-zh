---
title: 主成分与Eckart-Young-Mirsky定理
---

@fig:eym-opening显示了1797幅手写数字图像。每幅图像是一个由64个灰度级组成的向量，并在平面上画成点。每幅图像用两个数表示：它们把零放在底部，把四放在右侧，把一和七放在顶部。

::: figure fig:eym-opening {fig=c5-eym-opening width=0.9}
@sec:eym-opening的1797个数字，按它们的前两个主成分得分$z_1$和$z_2$画出。每个数字对应一种颜色和标记，数字本身标在其得分的均值处。这两个成分分别解释了14.89%和13.62%的方差，合计为28.51%。零的均值得分是$(2.0, -21.1)$，四的均值得分是$(22.3, 0.6)$。在这两个得分上，61.77%的图像在距离上最接近其自身类别的均值。在13个得分上，这一比例为89.26%，在全部64个得分上为90.48%。
:::

这两个数值是A1第14章的前两个主成分得分。本章把主成分从线性代数的工具变为数据分析的方法。它通过中心化数据的SVD来计算主成分，讨论应保留多少个成分，并证明它们在任何酉不变范数下都给出最佳的低秩近似。最后这一结论就是Eckart-Young-Mirsky定理，是本章的里程碑。

证明分三步。首先，酉不变范数是奇异值的对称规范函数。其次，规范函数随其各元素绝对值的增大而增大。最后，Weyl不等式把$A - B$的奇异值与$A$的奇异值作比较。本章随后讨论了样本方向能偏离真实方向多远。本章还讨论了仅知道距离表时如何给点定位，并以双标图（biplot）、概率模型以及存在一个异常值时主成分的失效作为结尾。

程序位于`examples/C5/pca/`。

## 目标

学完本章后，你可以：

- 通过中心化数据的薄奇异值分解（thin SVD），计算数据矩阵的得分和载荷，并说明为何程序不会形成样本协方差矩阵。
- 依方差贡献率、碎石图（scree plot）、凯泽准则（Kaiser's rule）及平行分析确定成分数量；
- 在每种酉不变范数下陈述并证明Eckart-Young-Mirsky定理，并证明弗罗贝尼乌斯范数下最佳近似的唯一性；
- 用特征值间隙给出样本主子空间与真实主子空间之间夹角的界；
- 判断一个距离矩阵是否来自点集，并通过经典尺度法定位这些点；
- 绘制并解读双标图（biplot），陈述主成分的概率模型，并展示一个异常值的影响。

## 预备知识

从A1你需要数据矩阵、中心化数据、样本协方差、主方向和主成分得分（@def:principal-direction、@def:principal-score）、解释的方差（@def:explained-variance），以及第14章的三条定理（@thm:pca-variance、@thm:pca-svd、@thm:best-subspace）。你还需要SVD、由奇异值得到的范数（@thm:norm-sigma）、Eckart-Young定理（@thm:eckart-young）和Weyl不等式（@lem:weyl-singular）。从A2你需要Courant-Fischer定理（@thm:man-courant-fischer）和对称矩阵的Weyl定理（@cor:man-weyl）。从C3你需要酉不变范数（@def:cond-unitarily-invariant）、Schatten范数和Ky Fan范数（@def:cond-schatten）、截断SVD（@eq:svdc-ak）、Mirsky定理（@thm:svdc-mirsky）以及Davis-Kahan定理（@thm:ept-davis-kahan）。从P2你需要多元正态分布、最大似然估计和自助法。本卷第1章给出了数据集、标准化数据以及中心化矩阵$J$。
