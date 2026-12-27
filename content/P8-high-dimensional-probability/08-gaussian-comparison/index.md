---
title: 高斯比较：Slepian、Sudakov-Fernique 与 Gordon
---

一个有限点集 $T$ 在 $\mathbb{R}^n$ 中，以及一个高斯向量 $g$，给出随机变量 $\langle g, t \rangle$、$t \in T$。它们中的最大值在平均意义下有多大？对于大多数点集，这个数值没有公式。但我们能比较两个点集。

@fig:gcp-opening显示了两组三个点，它们具有相同的向量$g$。

::: figure fig:gcp-opening {fig=p8-gcp-opening width=0.95 panels=2}
两个边长相等的三角形和一个高斯向量$g$，箭头从三角形的中心$0$出发。数字$\langle g, t_i \rangle$等于$\lvert g \rvert$乘以$t_i$在$g$所在的直线上的垂足的位置。在（a）图中，最大数的均值为$0.48$；在（b）图中为$1.20$。
:::

若点彼此分开，则最大变量的均值增大。证明用一列高斯向量把这两族变量连接起来，并确定导数的符号。该结果以常数$1$给出随机矩阵的界。它还引出一个集合的尺寸，即高斯宽度，并表明：维数小的随机子空间以高概率避开宽度小的集合。

## 目标

学完本章后，你可以：

- 将有限高斯族表示为一组点及其标准度量；
- 通过插值和分部积分比较不同的高斯向量；
- 使用Slepian、Sudakov与Fernique以及Gordon的不等式；
- 以常数$1$界定高斯矩阵的极值奇异值；
- 用覆盖数从下方界限定上确界；
- 用高斯宽度证明一个随机子空间遗漏一个集合；
- 估计有限集合的宽度，并给出误差范围。

## 先决条件

第1章：@prop:sgv-maximum，@prop:sgv-gaussian-maximum。第2章：@eq:rvd-mean-length。第5章：@thm:lsi-herbst，@thm:lsi-poincare。第6章：@eq:rmn-extreme，@def:rmn-covering，@prop:rmn-packing，@prop:rmn-volume。P3：@def:lind-gaussian-vector，@prop:lind-gaussian-linear，@def:brown-gaussian-process。A1和A2：@lem:weyl-singular，@thm:spec-square-root。N1：@thm:mean-value。N6：@thm:mct-dominated，@thm:mct-monotone，@thm:mct-parameter-derivative，@thm:fub-fubini，@prop:fub-layer-cake，@thm:lsp-riesz-fischer。N7：@thm:hahn-norming。

本章中$T$是一个集合，$t$是该集合中的一个点。路径的参数是$u$，$\tau$是随机变量的一个水平。向量$g$和$h$是标准高斯向量，且$\lVert X \rVert_{L^2} = (\mathbb{E} X^2)^{1/2}$。我们用$a_k$表示标准高斯向量在$\mathbb{R}^k$中的平均长度。字母$C$和$c$是正的通用常数。

程序位于`examples/P8/comparison/`。
