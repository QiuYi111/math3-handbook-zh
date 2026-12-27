---
title: 随机投影与 Johnson-Lindenstrauss 引理
---

@fig:jll-opening把第一章的 1797 个手写数字看作 32 × 32 像素的位图，即$\mathbb{R}^{1024}$中的点[@alpaydin1998]。用一个随机正态数矩阵把它们映射到$\mathbb{R}^k$，其中$k$远小于 1024。

::: figure fig:jll-opening {fig=c5-jll-opening width=0.95}
1797张位图作为$\mathbb{R}^{1024}$中的点，经由$x \mapsto Gx/\sqrt{k}$以矩阵$G$（包含独立的标准正态数，种子为10）映射至$\mathbb{R}^k$。每幅图显示2000对随机位图之间映射后平方距离与映射前平方距离之比的直方图（种子为12）。从左到右分别为$k = 10$、$40$和$160$。这些比值的标准差分别为0.399、0.218和0.119，接近于$\sqrt{2/k} = 0.447$、$0.224$和$0.112$。
:::

这个映射不查看数据，但比值聚集在 1 附近，并且$k$越大聚集得越紧。当$k = 160$时，2000 个比值都介于 0.673 和 1.515 之间。

本章借助 Johnson-Lindenstrauss 引理说明原因：随机映射到$O(\varepsilon^{-2} \log n)$维后，无论原维数$d$是多少，$n$个点的平方距离都能保持在因子$1 \pm \varepsilon$的范围内。相同的论证也解释了在草图（sketch）上求解最小二乘，以及 C3 中的随机化 SVD。

程序位于`examples/C5/sketch/`。

## 目标

学完本章后，你可以：

- 以高斯矩阵和符号矩阵对数据进行投影，并测量所有成对距离的失真程度；
- 定义次高斯随机变量，并证明它们的尾界和加权和的界；
- 证明卡方均值的尾界和 Johnson-Lindenstrauss 引理，并计算它所需行数；
- 在球面上构造一个网，并证明$O(d/\varepsilon^2)$个随机行能嵌入一个$d$维子空间；
- 在草图（sketch）上求解最小二乘，并界定其残差；
- 将 C3 的随机奇异值分解视为一种随机投影，并将随机投影与主成分在最近邻问题中的表现进行比较。

## 先决条件

从P1你需要矩生成函数（@def:mgf、@prop:mgf-normal、@thm:mgf-sum-independent）、马尔可夫不等式和切尔诺夫界（@thm:markov-inequality、@thm:chernoff-bound）、并集界（@thm:union-bound），以及霍夫丁引理和霍夫丁不等式（@lem:lln-hoeffding-lemma、@thm:hoeffding）。你还需要标准正态分布及其仿射变换（@thm:normal-affine）。从P2你需要卡方分布及其矩生成函数（@prop:sdist-chi-squared-mgf）。从N3你需要网（@def:cpt-epsilon-net）。从A1你需要最小二乘法（@thm:normal-equations、@thm:least-squares-qr）、奇异值、瑞利定理（@thm:rayleigh）和条件数（@def:condition-number）。从C1你需要预条件子（@def:itm-preconditioner），从C3你需要随机化SVD（@alg:svdc-randomized、@prop:svdc-randomized）。从本卷第1章你需要平方距离和格拉姆矩阵（@def:dmx-gram、@thm:dmx-gram-distance），从第3章你需要主得分和最佳低秩逼近（@def:eym-scores、@thm:eym-mirsky-approximation）。
