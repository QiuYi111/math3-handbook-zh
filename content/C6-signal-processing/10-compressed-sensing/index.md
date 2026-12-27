---
title: 压缩感知
---

在磁共振扫描仪中，机器并不拍摄人体。它一行一行地测量图像傅里叶变换的数值，每一行都穿过频率平面。每一行都要花时间，而病人不能动。所以我们希望少测几行。

@fig:cpsr-scan展示了可能发生的情况。图像是@sec:imgp-radon的体模，取值$128 \times 128$。我们保留它在$16$条过原点的线上的离散傅里叶变换，即八分之一的系数。如果把缺失的系数置为$0$再反变换回来，相对误差为$38$%，图像满是条纹。最后一张图用的也是这些数据。在这些数据下的所有图像中，它的总变分最小，相对误差为$1.8$%。用$17$条线时，同样的方法能把体模恢复到舍入误差以内。

::: figure fig:cpsr-scan {fig=c6-cpsr-scan width=1}
从左到右：体模；$16$条测得的频率线，原点在中间；由这些数据得到的两张图像。第一张把缺失系数置为$0$，第二张的总变分最小。
:::

相机记录数以百万计的数，然后扔掉其中大部分，因为图像在合适的基下是稀疏的。第9章解释了为什么少数系数就够了。本章要问：能不能一开始就只测少数几个数？

难处在于我们不知道哪些系数会是大系数。从长度为$N > m$的向量中做$m$个线性测量会丢失信息，有无穷多个向量给出同样的数据。但其中大多数并不稀疏。我们将看到，一个约$k \log \frac Nk$行的随机矩阵能让所有$k$-稀疏向量互不混淆，而一个线性规划能找到对的那个。

本卷的标志性成果是@thm:cpsr-exact-recovery。它指出：如果矩阵近似保持所有$2k$-稀疏向量的长度，那么基追踪能恢复每一个$k$-稀疏向量。

## 目标

学完本章后，你可以：

- 从矩阵的零空间判断基追踪是否能恢复所有$k$-稀疏向量；
- 计算小矩阵的等距常数，并用相关性得到其上界；
- 证明等距常数很小时可以精确恢复，并且从带噪声的数据可以稳定恢复；
- 证明随机矩阵有足够多行时，其等距常数很小；
- 说说基追踪至少需要多少个测量。
- 运行 Prony 方法，并解释数据有误差时它为什么失效；
- 用分裂法和迭代硬阈值法编写基追踪的程序。

## 预备知识

需要第9章的内容：稀疏向量（@def:sprs-sparse）、相关性（@def:sprs-coherence）、基追踪（@def:sprs-basis-pursuit）以及@thm:sprs-basis-pursuit的证明。P1 中需要 Chernoff 界（@thm:chernoff-bound）、并集界（@thm:union-bound）和矩母函数（@def:mgf）。N3 中需要网（@def:cpt-epsilon-net），A1 中需要谱定理（@thm:spectral-real）。@sec:cpsr-lower用到@sec:ztrf-difference的差分方程和范德蒙德矩阵（@def:itp-vandermonde）。@sec:cpsr-stable提到套索（@def:prox-lasso）。@sec:cpsr-algorithms用到 ADMM（@def:prox-admm）和总变分（@def:imgp-total-variation）。一道习题用到 Hoeffding 不等式（@thm:hoeffding）。

符号与第9章相同。$\mathbb{K}$是$\mathbb{R}$或$\mathbb{C}$，内积$\langle u, v \rangle = \sum_i \overline{u_i} v_i$关于$u$共轭线性，$\lVert x \rVert$是欧几里得范数。$A$是$m \times N$矩阵。对指标集$S$，这里$h_S$指的是长度为$N$的向量：它在$S$上与$h$相同，在其他位置为$0$；$S^c$则是其余指标的集合。
