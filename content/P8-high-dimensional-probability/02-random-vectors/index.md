---
title: 高维中的随机向量
---

抽取$1{,}000$个独立的标准正态数，把它们写成一个向量$g$。它的长度是$1{,}000$个随机数的平方和的平方根，却几乎恒定。它以大于$0.99999$的概率落在$28$与$36$之间，标准差为$0.71$。以同样方式抽取的第二个向量几乎与第一个正交。@fig:rvd-opening比较了维度的三种取值下的长度。

::: figure fig:rvd-opening {fig=p8-rvd-opening width=1.0 panels=2}
每个维度 $n = 2$、$20$ 和 $1{,}000$ 中 $150$ 个标准高斯向量的长度 $\lvert g \rvert$。(a) 各长度，短线标出均值 $1.25$、$4.42$ 和 $31.6$。(b) 相同的长度和均值，除以 $\sqrt n$。对于 $n = 1{,}000$，它们都接近 $1$。
:::

在平面上，高斯云的大多数点离原点都不远。在维度$1{,}000$中，样本中没有点靠近原点，这些点分布在一个薄壳中。本章对多种分布测量这个薄壳，并找出在一切方向上行为都与高斯分布相同的分布。

## 目标

学完本章，你可以：

- 对独立坐标，用与$n$无关的常数，给出$\lvert X \rvert$与$\sqrt n$距离的界；
- 判断一个随机向量是否各向同性，并通过线性变换使其各向同性；
- 对球面、立方体、高斯分布以及随机基向量，计算或估计随机向量的亚高斯范数；
- 推导球面上随机点的若干坐标的分布，并证明它趋近于高斯分布；
- 证明$\mathbb{R}^n$具有指数级多的几乎正交方向；
- 证明格罗滕迪克不等式，并把单位向量取整为符号。

## 预备知识

从第1章，你需要范数 $\lVert \cdot \rVert_{\psi_2}$ 和 $\lVert \cdot \rVert_{\psi_1}$、和的范数（@prop:sgv-sum）以及伯恩斯坦不等式（@thm:sgv-bernstein）。从 N6，你需要变量替换（@thm:cvar-change-of-variables）与极坐标变换（@thm:cvar-polar）、Jensen 不等式（@prop:lsp-jensen），以及 Tonelli 定理（@thm:fub-tonelli）、单调收敛定理（@thm:mct-monotone）和控制收敛定理（@thm:mct-dominated）。从 P1，你需要 Hoeffding 不等式（@thm:hoeffding）和并集界（@thm:union-bound）。从 P3，你需要高斯向量（@def:lind-gaussian-vector, @prop:lind-gaussian-linear）。有一个解法用到特征函数（@prop:chf-vector-uniqueness）和 Prokhorov 定理（@thm:wconv-prokhorov）。从 A1 和 A2，你需要对称矩阵（@thm:spectral-real, @thm:spec-square-root）；其中一个证明用到张量（@def:tp-tensor-product）。

本章中$\lvert x \rvert$表示欧几里得长度，$g$是一个标准高斯向量：它的$n$个坐标相互独立，都服从分布$N(0, 1)$。字母$C$和$c$是正的通用常数。它们不依赖于$n$或分布，且在不同陈述中可以变化。

程序位于`examples/P8/vectors/`。
